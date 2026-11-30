# Integrating HashiCorp Vault with Kubernetes – Dev Environment

## 1. Objective

This guide explains how to connect the existing Kubernetes Dev environment (`micro-app-dev`) to the HashiCorp Vault server running on a dedicated Ubuntu VM. Vault will be the source of truth for Dev database credentials, and the Vault Secrets Operator (VSO) will synchronize those values into the existing Kubernetes Secret named `dev-db-secret`.

The Auth, User and Item microservices will continue to use Kubernetes Secrets. They do not need a Vault root token or direct Vault API integration.

## 2. Dev environment details

| Component | Dev value |
|---|---|
| Kubernetes namespace | `micro-app-dev` |
| PostgreSQL username | `dev_app` |
| PostgreSQL server | `192.168.56.14` |
| Vault VM | `192.168.56.16` |
| Vault HTTPS port | `8200` |
| Vault KV v2 mount | `kv` |
| Vault secret path | `kv/dev/db-credentials` |
| Vault policy | `dev-db-policy` |
| Vault Kubernetes auth role | `dev-db-role` |
| Kubernetes ServiceAccount | `dev-vault-sa` |
| VaultConnection | `dev-vault-connection` |
| VaultAuth | `dev-vault-auth` |
| VaultStaticSecret | `dev-db-from-vault` |
| Kubernetes Secret | `dev-db-secret` |

The Kubernetes control-plane address used by this lab is `192.168.56.10:6443`.

## 3. Architecture and secret flow

```text
HashiCorp Vault VM (192.168.56.16)
  KV v2: kv/dev/db-credentials
             |
             | HTTPS + Kubernetes authentication
             v
Kubernetes cluster
  Vault Secrets Operator (installed once per cluster)
             |
             v
Namespace: micro-app-dev
  Kubernetes Secret: dev-db-secret
       |            |             |
       v            v             v
  Auth Service  User Service  Item Service
             |
             v
  PostgreSQL Dev server: 192.168.56.14
```

The process is:

1. VSO watches the `VaultStaticSecret` resource in `micro-app-dev`.
2. VSO requests a short-lived ServiceAccount token for `dev-vault-sa`.
3. VSO authenticates to Vault over HTTPS using the Kubernetes auth method.
4. Vault validates the ServiceAccount JWT with the Kubernetes TokenReview API.
5. Vault checks that the token belongs to `dev-vault-sa` in `micro-app-dev` and applies `dev-db-policy`.
6. VSO reads `kv/dev/db-credentials` and synchronizes the returned fields into `micro-app-dev/dev-db-secret`.
7. The three Dev Deployments consume `dev-db-secret` as they do today.

### Important distinction

VSO is a cluster-level operator and is installed once. The Dev `VaultConnection`, `VaultAuth`, `VaultStaticSecret`, ServiceAccount and destination Secret are namespaced resources created in `micro-app-dev`. We will not convert the Auth, User or Item application Deployments to Helm.

## 4. Prerequisites

Before proceeding, confirm:

- Vault is running and unsealed at `https://192.168.56.16:8200`.
- The Vault CLI can authenticate with an authorized administrator token. Never paste the token into chat, YAML or Git.
- KV v2 is already enabled at the `kv/` mount.
- The Vault server certificate is signed by your private CA, and the CA certificate is available at `/etc/vault.d/tls/ca.crt` on `ks@vault`.
- The Kubernetes namespace `micro-app-dev` exists.
- The existing Kubernetes Secret `dev-db-secret` exists, or you have confirmed that it is safe for VSO to create it.
- The Vault VM can reach the Kubernetes API server at `192.168.56.10:6443`.
- Kubernetes workloads can reach the Vault API at `192.168.56.16:8200`.

Commands are marked with the machine on which they must run.

## 5. Stage 1 — Inspect the existing Dev Kubernetes configuration

**Run on `ks@master`.**

Check the namespace:

```bash
kubectl get namespace micro-app-dev
```

Check whether the existing Secret is present:

```bash
kubectl get secret dev-db-secret -n micro-app-dev
```

List only its key names; this does not decode the secret values:

```bash
kubectl get secret dev-db-secret \
  -n micro-app-dev \
  -o go-template='{{range $k,$v := .data}}{{$k}}{{"\\n"}}{{end}}'
```

Check the Dev Deployments:

```bash
kubectl get deployments -n micro-app-dev
```

The expected application Deployment names for the rollout targets in this guide are:

```text
auth-service
user-service
item-service
```

If your actual Deployment names differ, use the names returned by `kubectl get deployments` in the `rolloutRestartTargets` section later in this guide.

### Important: preserve the existing Secret's complete key set

The sample below stores `DB_USERNAME` and `DB_PASSWORD`. Before using `overwrite: true`, compare the key names in the existing `dev-db-secret` with the fields stored at `kv/dev/db-credentials`.

If the existing Secret also contains keys such as `DB_HOST`, `DB_PORT` or `DB_NAME`, those keys must also be stored in the Vault path and included in the synchronized Secret. Do not overwrite the existing Secret with only two fields if the applications still need the other fields. VSO synchronizes the destination Secret from the Vault data; it should not be treated as a merge with the previous Secret contents.

## 6. Stage 2 — Install Vault Secrets Operator once per cluster

VSO is the controller that watches Vault custom resources and synchronizes secrets. It is not installed separately for Dev, Test, QA and Production. Install it once, then create separate namespaced configuration for each environment.

HashiCorp's installation guide recommends the Helm chart and documents Helm 3.7+. Your master previously reported Helm 4.3.0, which is not explicitly listed in that prerequisite. This guide therefore uses HashiCorp's documented Kustomize installation route with the Kustomize support already included in `kubectl`. If VSO is already installed and its CRDs exist, skip this installation stage.

**Run on `ks@master`.**

Check whether VSO is already installed:

```bash
kubectl get pods -A | grep -i vault
kubectl get crd | grep secrets.hashicorp.com
```

If VSO is not installed, download the official VSO `v1.6.0` release and apply its default Kustomize configuration:

```bash
cd /tmp
curl -LO https://github.com/hashicorp/vault-secrets-operator/archive/refs/tags/v1.6.0.tar.gz
tar -xzf v1.6.0.tar.gz
cd vault-secrets-operator-1.6.0
kubectl apply -k config/default
```

Verify the operator and CRDs:

```bash
kubectl get pods -n vault-secrets-operator-system
kubectl get deployments -n vault-secrets-operator-system
kubectl get crd | grep secrets.hashicorp.com
```

The operator Pod should be Ready. The CRDs should include at least:

```text
vaultconnections.secrets.hashicorp.com
vaultauths.secrets.hashicorp.com
vaultstaticsecrets.secrets.hashicorp.com
```

Do not reinstall VSO for Dev if it is already running in the cluster. Installing the operator is a cluster-wide setup; the Dev resources created below are environment-specific.

## 7. Stage 3 — Create the Dev ServiceAccount and TokenReview permission

This design uses the Dev ServiceAccount JWT as the reviewer JWT when Vault calls Kubernetes TokenReview. Therefore, we do not create a separate long-lived `vault-reviewer` token for this method.

**Run on `ks@master`.**

Create the Dev ServiceAccount:

```bash
kubectl create serviceaccount dev-vault-sa \
  --namespace micro-app-dev \
  --dry-run=client -o yaml | kubectl apply -f -
```

Grant this ServiceAccount the Kubernetes `system:auth-delegator` ClusterRole:

```bash
kubectl create clusterrolebinding dev-vault-auth-delegator \
  --clusterrole=system:auth-delegator \
  --serviceaccount=micro-app-dev:dev-vault-sa \
  --dry-run=client -o yaml | kubectl apply -f -
```

This permission allows the ServiceAccount to call the TokenReview API. It does not grant cluster-admin permissions.

Verify:

```bash
kubectl get serviceaccount dev-vault-sa -n micro-app-dev
kubectl get clusterrolebinding dev-vault-auth-delegator
```

## 8. Stage 4 — Copy the Vault CA certificate into the Dev namespace

VSO must trust the private CA that signed the Vault server certificate.

**Run on `ks@vault`.**

Copy the public CA certificate to the Kubernetes master:

```bash
scp /etc/vault.d/tls/ca.crt \
  ks@192.168.56.10:/home/ks/vault-ca.crt
```

**Run on `ks@master`.**

Create a namespaced Secret containing the CA certificate:

```bash
kubectl create secret generic vault-ca \
  --namespace micro-app-dev \
  --from-file=ca.crt=/home/ks/vault-ca.crt \
  --dry-run=client -o yaml | kubectl apply -f -
```

Verify:

```bash
kubectl get secret vault-ca -n micro-app-dev
```

This Secret contains the public CA certificate only. Never copy the CA private key (`vault-ca.key`) into Kubernetes.

### Check connectivity

From the master, test Vault HTTPS and certificate validation:

```bash
curl --cacert /home/ks/vault-ca.crt \
  https://192.168.56.16:8200/v1/sys/health
```

Also verify that the VSO Pod network can reach `192.168.56.16:8200`. A successful `curl` from the master proves node connectivity, but does not by itself prove Pod-network connectivity. If Pod traffic is blocked, review UFW rules and the Calico Pod CIDR before continuing. Do not disable TLS verification to work around connectivity or certificate errors.

## 9. Stage 5 — Configure Kubernetes authentication in Vault

Vault must be able to contact the Kubernetes API server to validate ServiceAccount JWTs.

First copy the Kubernetes cluster CA certificate from the master to the Vault VM.

**Run on `ks@master`:**

```bash
scp /etc/kubernetes/pki/ca.crt \
  ks@192.168.56.16:/home/ks/k8s-ca.crt
```

**Run on `ks@vault`:**

Set the Vault CLI connection variables:

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"
```

Verify Vault is initialized, unsealed and that the CLI is authenticated:

```bash
vault status
vault token lookup >/dev/null && echo "Vault authentication successful"
```

Check whether Kubernetes authentication is already enabled:

```bash
vault auth list
```

If the `kubernetes/` auth method is not listed, enable it:

```bash
vault auth enable kubernetes
```

Configure the Kubernetes API endpoint and CA certificate:

```bash
vault write auth/kubernetes/config \
  kubernetes_host="https://192.168.56.10:6443" \
  kubernetes_ca_cert=@/home/ks/k8s-ca.crt
```

For this client-JWT-as-reviewer design, omit `token_reviewer_jwt`. Vault uses the JWT presented by the client to call Kubernetes TokenReview. Each client ServiceAccount that authenticates to Vault must therefore have `system:auth-delegator`; the Dev binding was created in Stage 3.

## 10. Stage 6 — Store Dev database credentials in Vault

The Dev secret path is:

```text
kv/dev/db-credentials
```

The database username is `dev_app`. Use the existing Dev PostgreSQL password; do not use a Production password.

**Run on `ks@vault`.**

If the existing Kubernetes Secret contains only `DB_USERNAME` and `DB_PASSWORD`, store those two keys:

```bash
read -rsp "Dev PostgreSQL password: " DEV_DB_PASSWORD
echo

printf '%s' "$DEV_DB_PASSWORD" | vault kv put kv/dev/db-credentials \
  DB_USERNAME=dev_app \
  DB_PASSWORD=-

unset DEV_DB_PASSWORD
```

If the existing `dev-db-secret` contains additional fields (for example `DB_HOST`, `DB_PORT` or `DB_NAME`), include those exact fields in the same `vault kv put` command. Use the values already configured for Dev. The Vault data must contain every key that the applications require from `dev-db-secret`.

Verify the path without displaying secret values:

```bash
vault kv list kv/dev/
vault kv metadata get kv/dev/db-credentials
```

Do not share output from `vault kv get`, because it displays the secret values.

## 11. Stage 7 — Create the Dev Vault policy and Kubernetes role

### 11.1 Create the least-privilege policy

**Run on `ks@vault`.**

```bash
vault policy write dev-db-policy - <<'POLICY'
path "kv/data/dev/db-credentials" {
  capabilities = ["read"]
}
POLICY
```

This policy grants read access only to the Dev database credential path in KV v2.

Verify:

```bash
vault policy list
vault policy read dev-db-policy
```

### 11.2 Create the Kubernetes authentication role

```bash
vault write auth/kubernetes/role/dev-db-role \
  bound_service_account_names=dev-vault-sa \
  bound_service_account_namespaces=micro-app-dev \
  policies=dev-db-policy \
  audience=vault \
  ttl=1h
```

The Vault role binds the exact Kubernetes ServiceAccount and namespace to the Dev policy. The `audience=vault` setting must match the audience requested in the VSO `VaultAuth` resource.

## 12. Stage 8 — Create the VaultConnection resource

Create a project directory and YAML file.

**Run on `ks@master`:**

```bash
cd ~/Micro_App_Doc/kubernetes
mkdir -p vault/dev
nano vault/dev/01-vault-connection.yaml
```

Add:

```yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultConnection
metadata:
  name: dev-vault-connection
  namespace: micro-app-dev
spec:
  address: "https://192.168.56.16:8200"
  caCertSecretRef: vault-ca
  skipTLSVerify: false
```

Apply and verify:

```bash
kubectl apply -f vault/dev/01-vault-connection.yaml
kubectl get vaultconnections -n micro-app-dev
```

Field explanations:

| Field | Purpose |
|---|---|
| `kind` | Creates a VSO VaultConnection resource |
| `metadata.name` | Name referenced by VaultAuth |
| `metadata.namespace` | Places the resource in the Dev namespace |
| `address` | HTTPS address of the external Vault VM |
| `caCertSecretRef` | Names the Kubernetes Secret containing `ca.crt` |
| `skipTLSVerify: false` | Keeps TLS certificate verification enabled |

## 13. Stage 9 — Create the VaultAuth resource

Create:

```bash
nano vault/dev/02-vault-auth.yaml
```

Add:

```yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultAuth
metadata:
  name: dev-vault-auth
  namespace: micro-app-dev
spec:
  vaultConnectionRef: dev-vault-connection
  method: kubernetes
  mount: kubernetes
  kubernetes:
    role: dev-db-role
    serviceAccount: dev-vault-sa
    audiences:
      - vault
    tokenExpirationSeconds: 600
```

Apply and verify:

```bash
kubectl apply -f vault/dev/02-vault-auth.yaml
kubectl get vaultauths -n micro-app-dev
```

Field explanations:

| Field | Purpose |
|---|---|
| `vaultConnectionRef` | Uses the Dev VaultConnection |
| `method` | Selects Kubernetes authentication |
| `mount` | Uses Vault's `kubernetes/` auth mount |
| `role` | Uses `dev-db-role` configured on Vault |
| `serviceAccount` | Uses `dev-vault-sa` from `micro-app-dev` |
| `audiences` | Requests a token with audience `vault` |
| `tokenExpirationSeconds` | Requests a short-lived token; minimum supported value is 600 seconds |

## 14. Stage 10 — Create the VaultStaticSecret resource

This resource tells VSO which Vault path to read and which Kubernetes Secret to create or synchronize.

Create:

```bash
nano vault/dev/03-dev-db-secret.yaml
```

Add:

```yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultStaticSecret
metadata:
  name: dev-db-from-vault
  namespace: micro-app-dev
spec:
  vaultAuthRef: dev-vault-auth
  mount: kv
  type: kv-v2
  path: dev/db-credentials
  refreshAfter: 60s
  hmacSecretData: true
  destination:
    create: true
    overwrite: true
    name: dev-db-secret
  rolloutRestartTargets:
    - kind: Deployment
      name: auth-service
    - kind: Deployment
      name: user-service
    - kind: Deployment
      name: item-service
```

Before applying, confirm the three Deployment names and confirm that the Vault path contains every key the existing Dev applications require. `create: true` and `overwrite: true` allow VSO to take over an existing destination Secret as part of a migration. Do not use this on an existing Secret until its complete required key set has been stored in Vault.

Apply:

```bash
kubectl apply -f vault/dev/03-dev-db-secret.yaml
```

Verify:

```bash
kubectl get vaultstaticsecrets -n micro-app-dev
kubectl describe vaultstaticsecret dev-db-from-vault -n micro-app-dev
```

Field explanations:

| Field | Purpose |
|---|---|
| `vaultAuthRef` | Uses the Dev VaultAuth resource |
| `mount` | KV engine mount name (`kv`) |
| `type` | Specifies KV version 2 |
| `path` | Reads `kv/dev/db-credentials` (the mount name is not repeated in this field) |
| `refreshAfter` | Periodically checks the static secret for updates |
| `hmacSecretData` | Enables HMAC-based change/drift detection |
| `destination.name` | Target Kubernetes Secret name `dev-db-secret` |
| `destination.create` | Allows VSO to create the destination Secret |
| `destination.overwrite` | Allows VSO to overwrite an existing destination Secret during migration |
| `rolloutRestartTargets` | Restarts the listed Deployments when the synchronized data changes |

## 15. Stage 11 — Verify the synchronized Dev Secret

**Run on `ks@master`.**

Check VSO resources:

```bash
kubectl get vaultconnections -n micro-app-dev
kubectl get vaultauths -n micro-app-dev
kubectl get vaultstaticsecrets -n micro-app-dev
```

Describe the synchronization resource and review its Conditions and Events:

```bash
kubectl describe vaultstaticsecret dev-db-from-vault -n micro-app-dev
```

Check that the destination Secret exists:

```bash
kubectl get secret dev-db-secret -n micro-app-dev
```

List its keys without displaying values:

```bash
kubectl get secret dev-db-secret \
  -n micro-app-dev \
  -o go-template='{{range $k,$v := .data}}{{$k}}{{"\\n"}}{{end}}'
```

Expected at minimum for the sample in this guide:

```text
DB_PASSWORD
DB_USERNAME
```

If the original Dev Secret had additional required keys, confirm they are present as well.

## 16. Stage 12 — Confirm application Deployments consume the Secret

Check the existing Deployments before editing them:

```bash
kubectl get deployment auth-service user-service item-service -n micro-app-dev -o yaml
```

If they already reference `dev-db-secret` with the correct key names, no application Deployment change is needed.

If a Deployment does not yet reference the Secret, add this under the relevant application container's `spec.template.spec.containers[]` section:

```yaml
envFrom:
  - secretRef:
      name: dev-db-secret
```

Use `envFrom` only if the application expects environment variables matching the Secret's key names. Alternatively, use individual `secretKeyRef` entries if you need to map Secret keys to different environment variable names.

Do not replace images, ports, probes, resource limits, Services, ConfigMaps or other existing configuration as part of this Vault integration. Only add or adjust the Secret reference where necessary.

Check rollout status:

```bash
kubectl rollout status deployment/auth-service -n micro-app-dev
kubectl rollout status deployment/user-service -n micro-app-dev
kubectl rollout status deployment/item-service -n micro-app-dev
```

Check Pods and application logs:

```bash
kubectl get pods -n micro-app-dev
kubectl logs deployment/auth-service -n micro-app-dev --tail=100
kubectl logs deployment/user-service -n micro-app-dev --tail=100
kubectl logs deployment/item-service -n micro-app-dev --tail=100
```

Finally, test the Auth, User and Item APIs and confirm that each service can connect to its intended Dev database.

## 17. What changes and what stays the same?

| Component | Change |
|---|---|
| Vault VM | Stores Dev credentials at `kv/dev/db-credentials` and enforces `dev-db-policy` |
| VSO | Installed once at cluster level; watches Vault resources |
| `micro-app-dev` namespace | Adds Dev ServiceAccount, CA Secret and VSO custom resources |
| `dev-db-secret` | Becomes synchronized from Vault |
| Auth/User/Item Deployments | Continue consuming `dev-db-secret`; change only if their current references are missing or incorrect |
| PostgreSQL Dev server | No database recreation is required |
| Application source code | No Vault SDK or root token is required |
| Other environments | Test, QA and Production are not changed by this Dev implementation |

## 18. Security notes

- Never put Vault root tokens, unseal keys, passwords or private CA keys in Git, Kubernetes manifests or chat.
- Use a narrowly scoped Vault policy. The Dev role must not be able to read Test, QA or Production paths.
- The VSO approach synchronizes a copy of the secret into Kubernetes. The credentials therefore also exist in a Kubernetes Secret and etcd. Enable Kubernetes encryption at rest, restrict Secret access with RBAC, and limit who can create Pods in `micro-app-dev`.
- Keep the Vault CA private key offline. Kubernetes needs only the public CA certificate.
- The single-node Vault lab must be manually unsealed after a reboot when using Shamir sealing. Ensure that recovery and backup procedures are documented.
- Do not delete the existing `dev-db-secret` until the VSO-generated replacement has been verified and all applications are healthy.

## 19. Dev execution checklist

1. Inspect `micro-app-dev`, `dev-db-secret`, its key names and the three Deployments.
2. Install VSO once if it is not already installed; verify its controller and CRDs.
3. Create `dev-vault-sa` and its `system:auth-delegator` ClusterRoleBinding.
4. Copy the Vault CA certificate and create `vault-ca` in `micro-app-dev`.
5. Configure Vault Kubernetes authentication against `https://192.168.56.10:6443`.
6. Store the complete required Dev Secret data at `kv/dev/db-credentials`.
7. Create `dev-db-policy` and `dev-db-role` on Vault.
8. Apply `VaultConnection`, `VaultAuth` and `VaultStaticSecret` YAML in `micro-app-dev`.
9. Confirm VSO synchronized `dev-db-secret` with every required key.
10. Validate Auth, User and Item Pods, database connectivity and APIs.

## 20. Official references

- HashiCorp VSO installation: https://developer.hashicorp.com/vault/docs/deploy/kubernetes/vso/installation
- HashiCorp VSO API reference: https://developer.hashicorp.com/vault/docs/deploy/kubernetes/vso/api-reference
- HashiCorp Kubernetes authentication: https://developer.hashicorp.com/vault/docs/auth/kubernetes
- HashiCorp Vault Kubernetes auth API: https://developer.hashicorp.com/vault/api-docs/auth/kubernetes
