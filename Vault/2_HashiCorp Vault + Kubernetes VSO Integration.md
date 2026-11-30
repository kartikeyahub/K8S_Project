# HashiCorp Vault + Kubernetes VSO Integration — Dev Environment

**Purpose:** Rebuild the Dev integration from a clean Kubernetes-side state and synchronize the existing Dev database credentials from HashiCorp Vault into Kubernetes.

**Environment:** VirtualBox lab, Kubernetes `v1.36.6`, external Vault VM, and an existing Vault Secrets Operator (VSO) installation.

**Last reviewed:** 30 November 2026

> This runbook is deliberately staged. Run each phase in order and do not continue until its validation gate passes. It is written for the observed environment below; it is not a claim that an untested cluster configuration is guaranteed to work.

---

## 1. Target architecture

```text
Vault VM: 192.168.56.16
  KV v2 mount: kv/
  Dev secret:  kv/dev/db-credentials
       |
       | HTTPS :8200 + Kubernetes auth
       v
Kubernetes cluster
  API server: 192.168.56.10:6443
  VSO controller: namespace vault-secrets-operator (already installed)
       |
       | VaultStaticSecret reconciliation
       v
Namespace: micro-app-dev
  Kubernetes Secret: dev-db-secret
       |                 |                  |
       v                 v                  v
  auth-service      user-service       item-service
       |
       v
Dev PostgreSQL: 192.168.56.14:5432
```

VSO is installed **once per Kubernetes cluster**. The ServiceAccount, VaultConnection, VaultAuth, VaultStaticSecret, CA Secret and destination database Secret are Dev-specific resources in `micro-app-dev`.

The application Deployments remain managed by their existing manifests/Helm releases. This runbook does not convert application Deployments to Helm and does not install Vault inside Kubernetes.

## 2. Environment-specific names

| Item | Value |
|---|---|
| Kubernetes context | `kubernetes-admin@kubernetes` |
| Kubernetes version | `v1.36.6` |
| Master / API endpoint | `192.168.56.10:6443` |
| Worker nodes | `192.168.56.11`, `.12`, `.13` |
| Dev namespace | `micro-app-dev` |
| Dev PostgreSQL server | `192.168.56.14:5432` |
| Dev PostgreSQL user | `dev_app` |
| Vault VM | `192.168.56.16` |
| Vault API / UI | `https://192.168.56.16:8200` |
| Vault KV v2 mount | `kv` |
| Vault secret path | `kv/dev/db-credentials` |
| Vault Kubernetes auth mount | `kubernetes/` |
| Vault policy | `dev-db-policy` |
| Vault Kubernetes role | `dev-db-role` |
| Kubernetes ServiceAccount | `dev-vault-sa` |
| ClusterRoleBinding | `dev-vault-auth-delegator` |
| CA certificate Secret | `vault-ca` |
| VaultConnection | `dev-vault-connection` |
| VaultAuth | `dev-vault-auth` |
| VaultStaticSecret | `dev-db-from-vault` |
| Destination Kubernetes Secret | `dev-db-secret` |

### Expected keys in the shared Dev database Secret

The current Item Service configuration was observed reading `DB_USERNAME` and `DB_PASSWORD` from `dev-db-secret`, while its datasource URL comes from the service-specific `external-postgres-item` ConfigMap. This runbook therefore stores the shared username/password in Vault. Before applying the VaultStaticSecret, inspect Auth and User Deployments too. If any application requires additional Secret keys, add those keys to the Vault secret as well.

Because Auth, User and Item share the same PostgreSQL user but may connect to different databases, keep their service-specific JDBC URLs in the existing service ConfigMaps. Do not put one shared `DB_NAME` into the shared Secret unless all three services really use the same database.

## 3. Responsibilities: which machine runs which commands?

- **`ks@master` (`192.168.56.10`):** all `kubectl` commands, Kubernetes YAML, token tests, and Kubernetes API checks.
- **`ks@vault` (`192.168.56.16`):** all `vault` CLI commands, Vault policy/role/auth configuration, Vault secret storage, and Vault server certificate files.

Do not run `kubectl` on the Vault VM unless a kubeconfig has deliberately been configured there. Do not expect the Vault CLI to be installed on the Kubernetes master.

---

## 4. Preconditions and safety checks

### 4.1 Check Kubernetes and VSO

**Run on `ks@master`:**

```bash
kubectl config current-context
kubectl get nodes
kubectl get namespace micro-app-dev
kubectl get pods -n vault-secrets-operator
kubectl get crd | grep secrets.hashicorp.com
```

Expected:

- Context is `kubernetes-admin@kubernetes`.
- All four nodes are `Ready`.
- Namespace `micro-app-dev` exists.
- VSO controller Pod in namespace `vault-secrets-operator` is `Running` and `2/2` Ready.
- CRDs include `vaultconnections.secrets.hashicorp.com`, `vaultauths.secrets.hashicorp.com`, and `vaultstaticsecrets.secrets.hashicorp.com`.

**Do not reinstall VSO** if these checks pass. The operator already exists in this cluster. Its namespace in this environment is `vault-secrets-operator` (not the default `vault-secrets-operator-system` used by some installations).



##  Stage " If VSO or its CRDs are actually missing then try below installation Otherwise skip this " — Install Vault Secrets Operator once per cluster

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


### 4.2 Check Vault

**Run on `ks@vault`:**

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"

vault status
vault token lookup >/dev/null && echo "Vault CLI authentication successful"
vault secrets list
vault auth list
```

Vault must be initialized and unsealed. If the VM was rebooted while using Shamir sealing, unseal it with the required three distinct unseal-key shares and authenticate with an authorized administrative token. Never paste tokens or unseal keys into this document, Git, screenshots, or chat.

Confirm that `kv/` is already mounted as KV v2 and that `kubernetes/` is already enabled. Do not enable duplicate mounts.

### 4.3 Confirm old Dev integration resources are absent

**Run on `ks@master`:**

```bash
kubectl get vaultstaticsecrets -n micro-app-dev
kubectl get vaultauths -n micro-app-dev
kubectl get vaultconnections -n micro-app-dev
kubectl get serviceaccount dev-vault-sa -n micro-app-dev
kubectl get clusterrolebinding dev-vault-auth-delegator
kubectl get secret vault-ca dev-db-secret -n micro-app-dev
```

After the prior cleanup, these Dev-specific resources should be absent. `NotFound` for the individual objects is expected. Do not delete the namespace, application Deployments, application Services, ConfigMaps, Helm release Secrets, PostgreSQL databases, VSO controller, or VSO CRDs.

---

## 5. Stage 1 — Confirm the Kubernetes API issuer and default audience

**Run on `ks@master`:**

```bash
kubectl get --raw /.well-known/openid-configuration
```

The observed issuer in this cluster is:

```text
https://kubernetes.default.svc.cluster.local
```

Check the API server manifest:

```bash
sudo grep -E -- '--service-account-issuer|--api-audiences' \
  /etc/kubernetes/manifests/kube-apiserver.yaml
```

The observed configuration has:

```text
--service-account-issuer=https://kubernetes.default.svc.cluster.local
```

There is no explicit `--api-audiences` flag in the observed manifest. Kubernetes defaults the API-server audience to the configured issuer when `--api-audiences` is omitted.

For the selected Vault setup, Vault uses the client JWT as the reviewer JWT because `token_reviewer_jwt_set` is `false`. Therefore, the JWT VSO obtains must work for both:

1. Vault authentication audience: `vault`.
2. Kubernetes API default audience: `https://kubernetes.default.svc.cluster.local`.

We will test this before creating the VSO custom resources.

---

## 6. Stage 2 — Prepare and transfer the Vault CA certificate

VSO must trust the TLS certificate presented by Vault. Only the **public CA certificate** is copied to Kubernetes. Never copy `vault-ca.key` or `vault-server.key` into Kubernetes.

### 6.1 Make the public CA certificate readable for transfer

**Run on `ks@vault`:**

```bash
sudo ls -ld /etc/vault.d /etc/vault.d/tls
sudo ls -l /etc/vault.d/tls/ca.crt
sudo openssl x509 -in /etc/vault.d/tls/ca.crt -noout -subject -issuer
```

If the CA certificate is valid but inaccessible to the `ks` account, use:

```bash
sudo chmod 755 /etc/vault.d
sudo chmod 755 /etc/vault.d/tls
sudo chmod 644 /etc/vault.d/tls/ca.crt
```

Do **not** loosen permissions on `vault.key`. Keep the Vault server private key restricted to the Vault service account (normally mode `0600`).

Create a readable copy in the `ks` home directory and transfer it:

```bash
sudo install -o ks -g ks -m 0644 \
  /etc/vault.d/tls/ca.crt /home/ks/vault-ca.crt

scp /home/ks/vault-ca.crt ks@192.168.56.10:/home/ks/vault-ca.crt
```

### 6.2 Create the namespaced CA Secret

**Run on `ks@master`:**

```bash
kubectl create secret generic vault-ca \
  --namespace micro-app-dev \
  --from-file=ca.crt=/home/ks/vault-ca.crt \
  --dry-run=client -o yaml | kubectl apply -f -
```

Verify the key name without displaying the certificate data:

```bash
kubectl get secret vault-ca -n micro-app-dev \
  -o go-template='{{range $k,$v := .data}}{{$k}}{{"\n"}}{{end}}'
```

Expected:

```text
ca.crt
```

### 6.3 Test Vault HTTPS from the master

```bash
curl --cacert /home/ks/vault-ca.crt \
  https://192.168.56.16:8200/v1/sys/health
```

Vault must be unsealed for normal operation. A successful TLS handshake confirms certificate trust and node-to-Vault connectivity. The VSO `VaultConnection` health check later validates connectivity from the operator's own network location as well.

---

## 7. Stage 3 — Create the Dev ServiceAccount and TokenReview RBAC

This design uses the incoming Dev ServiceAccount JWT as the reviewer JWT. It avoids storing a separate long-lived reviewer token on the Vault VM. The trade-off is that each ServiceAccount allowed to authenticate to Vault must have permission to create TokenReview objects.

**Run on `ks@master`:**

### 7.1 Create the ServiceAccount

```bash
kubectl create serviceaccount dev-vault-sa \
  --namespace micro-app-dev \
  --dry-run=client -o yaml | kubectl apply -f -
```

This ServiceAccount is used by VSO to request a short-lived token for Vault authentication. It is **not** necessary to set `serviceAccountName: dev-vault-sa` on the Auth, User, or Item application Pods. VSO uses this identity when reconciling the secret.

### 7.2 Grant TokenReview permission

```bash
kubectl create clusterrolebinding dev-vault-auth-delegator \
  --clusterrole=system:auth-delegator \
  --serviceaccount=micro-app-dev:dev-vault-sa \
  --dry-run=client -o yaml | kubectl apply -f -
```

This grants only the permissions in the built-in `system:auth-delegator` ClusterRole; it does not grant cluster-admin.

### 7.3 Verify the ServiceAccount and RBAC

```bash
kubectl get serviceaccount dev-vault-sa -n micro-app-dev
kubectl get clusterrolebinding dev-vault-auth-delegator

kubectl auth can-i create tokenreviews.authentication.k8s.io \
  --as=system:serviceaccount:micro-app-dev:dev-vault-sa
```

Expected final output from the permission test:

```text
yes
```

Kubernetes may print a warning that TokenReview is cluster-scoped. That warning is informational and expected.

---

## 8. Stage 4 — Configure the Kubernetes auth method on Vault

Vault must reach the Kubernetes API server at `192.168.56.10:6443` and trust the Kubernetes API server CA.

### 8.1 Copy the Kubernetes API CA to the Vault VM

**Run on `ks@master`:**

```bash
sudo install -o ks -g ks -m 0644 \
  /etc/kubernetes/pki/ca.crt /home/ks/k8s-ca.crt

scp /home/ks/k8s-ca.crt ks@192.168.56.16:/home/ks/k8s-ca.crt
```

This copies only the public Kubernetes CA certificate, not the Kubernetes CA private key.

### 8.2 Verify the existing Vault auth mount and configuration

**Run on `ks@vault`:**

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"

vault auth list
vault read auth/kubernetes/config
```

The expected configuration for this selected design is:

- `kubernetes_host`: `https://192.168.56.10:6443`
- `token_reviewer_jwt_set`: `false`
- `disable_iss_validation`: `true`

If `kubernetes/` is already enabled, reuse it. If it is absent, enable it once:

```bash
vault auth enable kubernetes
```

If the existing configuration needs to be set or corrected, use:

```bash
vault write auth/kubernetes/config \
  kubernetes_host="https://192.168.56.10:6443" \
  kubernetes_ca_cert=@/home/ks/k8s-ca.crt \
  disable_iss_validation=true
```

Do **not** set `token_reviewer_jwt` in this client-JWT-as-reviewer design. After configuration, verify:

```bash
vault read -field=kubernetes_host auth/kubernetes/config
vault read -field=token_reviewer_jwt_set auth/kubernetes/config
vault read -field=disable_iss_validation auth/kubernetes/config
```

Expected:

```text
https://192.168.56.10:6443
false
true
```

`issuer` can be blank when issuer validation is disabled. Do not treat a blank issuer field by itself as an error in this design.

---

## 9. Stage 5 — Verify the Dev secret exists in Vault

The source secret is `kv/dev/db-credentials`. It must contain at least:

- `DB_USERNAME` = `dev_app`
- `DB_PASSWORD` = the existing Dev PostgreSQL password

The applications use service-specific datasource URLs from their existing ConfigMaps, so the shared credential secret does not need a shared `DB_NAME`.

**Run on `ks@vault`:**

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"

vault kv metadata get -mount=kv dev/db-credentials
```

List only the keys; do not print the password:

```bash
vault kv get -format=json -mount=kv dev/db-credentials | \
python3 -c 'import sys,json; d=json.load(sys.stdin)["data"]["data"]; print("\n".join(sorted(d.keys())))'
```

Expected minimum keys:

```text
DB_PASSWORD
DB_USERNAME
```

Verify the username only:

```bash
vault kv get -field=DB_USERNAME -mount=kv dev/db-credentials
```

Expected:

```text
dev_app
```

Do not use `vault kv get` without `-field` when copying terminal output into documentation or chat; it displays all secret values.

### If the secret needs to be created or updated

Use the existing Dev database password. Do not use a Production password or a placeholder.

For an existing KV v2 secret, `vault kv patch` updates the specified fields without replacing unrelated fields:

```bash
read -rsp "Dev PostgreSQL password: " DEV_DB_PASSWORD
echo

printf '%s' "$DEV_DB_PASSWORD" | vault kv patch -mount=kv dev/db-credentials \
  DB_USERNAME=dev_app \
  DB_PASSWORD=-

unset DEV_DB_PASSWORD
```

If the path does not exist yet, use `vault kv put` instead of `vault kv patch` to create it:

```bash
read -rsp "Dev PostgreSQL password: " DEV_DB_PASSWORD
echo

printf '%s' "$DEV_DB_PASSWORD" | vault kv put -mount=kv dev/db-credentials \
  DB_USERNAME=dev_app \
  DB_PASSWORD=-

unset DEV_DB_PASSWORD
```

`-` tells the Vault CLI to read that field value from standard input. The password is not written literally into the command line. The `put` operation replaces the entire data document at that path; use it only when creating the secret or when intentionally supplying the complete set of keys. See the official CLI documentation linked at the end.

---

## 10. Stage 6 — Create the Dev policy and Kubernetes auth role

**Run on `ks@vault`:**

### 10.1 Create the least-privilege policy

```bash
vault policy write dev-db-policy - <<'POLICY'
path "kv/data/dev/db-credentials" {
  capabilities = ["read"]
}
POLICY
```

The `data/` segment is required in the policy path for KV v2, even though it is omitted from the CLI `-mount=kv` path.

Verify:

```bash
vault policy read dev-db-policy
```

Expected policy:

```hcl
path "kv/data/dev/db-credentials" {
  capabilities = ["read"]
}
```

### 10.2 Create the Kubernetes auth role

```bash
vault write auth/kubernetes/role/dev-db-role \
  bound_service_account_names=dev-vault-sa \
  bound_service_account_namespaces=micro-app-dev \
  policies=dev-db-policy \
  audience=vault \
  ttl=1h
```

Verify:

```bash
vault read auth/kubernetes/role/dev-db-role
```

Confirm these values:

- `bound_service_account_names`: `[dev-vault-sa]`
- `bound_service_account_namespaces`: `[micro-app-dev]`
- `policies`: includes `dev-db-policy`
- `audience`: `vault`

Do not grant this role access to Test, QA, or Production paths.

---

## 11. Stage 7 — Generate and inspect a valid multi-audience JWT

This is a required diagnostic gate. Earlier testing returned `system:anonymous` because the ServiceAccount had already been deleted and the token variable was empty. That earlier result did not prove that a valid ServiceAccount JWT was rejected.

**Run on `ks@master`:**

### 11.1 Generate a fresh token only after the ServiceAccount exists

```bash
TOKEN=$(kubectl create token dev-vault-sa \
  -n micro-app-dev \
  --audience=vault \
  --audience=https://kubernetes.default.svc.cluster.local \
  --duration=10m)

if [ -z "$TOKEN" ]; then
  echo "ERROR: ServiceAccount token generation failed"
  exit 1
else
  echo "SUCCESS: Dev ServiceAccount token generated"
fi
```

Kubernetes supports repeating `--audience` to request a token valid for multiple audiences.

### 11.2 Inspect only the JWT claims

```bash
TOKEN="$TOKEN" python3 - <<'PY'
import os
import json
import base64

token = os.environ.get("TOKEN", "")
parts = token.split(".")
if len(parts) != 3:
    raise SystemExit("ERROR: empty or invalid JWT")

payload = parts[1]
payload += "=" * (-len(payload) % 4)
claims = json.loads(base64.urlsafe_b64decode(payload))

print(json.dumps({
    "issuer": claims.get("iss"),
    "audience": claims.get("aud"),
    "subject": claims.get("sub")
}, indent=2))
PY
```

Expected claims:

```json
{
  "issuer": "https://kubernetes.default.svc.cluster.local",
  "audience": [
    "vault",
    "https://kubernetes.default.svc.cluster.local"
  ],
  "subject": "system:serviceaccount:micro-app-dev:dev-vault-sa"
}
```

The audience order may differ. Do not print or share the JWT itself.

---

## 12. Stage 8 — Test Kubernetes TokenReview directly

This test sends the same JWT as the HTTP Bearer token and in `TokenReview.spec.token`. It explicitly requests the `vault` audience for the reviewed token. Because the JWT also includes the Kubernetes API's default audience, it can authenticate the HTTP request to the API server.

**Run on `ks@master`:**

```bash
TOKEN="$TOKEN" python3 - <<'PY'
import os
import json
import ssl
import urllib.request
import urllib.error

api = "https://192.168.56.10:6443/apis/authentication.k8s.io/v1/tokenreviews"
token = os.environ.get("TOKEN", "")
if len(token.split(".")) != 3:
    raise SystemExit("ERROR: JWT is empty or invalid")

payload = {
    "apiVersion": "authentication.k8s.io/v1",
    "kind": "TokenReview",
    "spec": {
        "token": token,
        "audiences": ["vault"]
    }
}

request = urllib.request.Request(
    api,
    data=json.dumps(payload).encode(),
    headers={
        "Authorization": "Bearer " + token,
        "Content-Type": "application/json"
    },
    method="POST"
)
context = ssl.create_default_context(cafile="/etc/kubernetes/pki/ca.crt")

try:
    with urllib.request.urlopen(request, context=context, timeout=15) as response:
        result = json.loads(response.read())
    status = result.get("status", {})
    print("HTTP request: SUCCESS")
    print("Authenticated:", status.get("authenticated"))
    print("Username:", status.get("user", {}).get("username"))
    print("Audiences:", status.get("audiences"))
    print("Error:", status.get("error"))
    if status.get("authenticated") is not True:
        raise SystemExit("STOP: TokenReview did not authenticate the token")
except urllib.error.HTTPError as error:
    print("HTTP request failed:", error.code)
    print(error.read().decode())
    raise SystemExit(1)
PY
```

Expected:

```text
HTTP request: SUCCESS
Authenticated: True
Username: system:serviceaccount:micro-app-dev:dev-vault-sa
Audiences: ['vault']
Error: None
```

If this test returns HTTP 403, stop. Do not create the VaultConnection or VaultStaticSecret yet. Recheck that the ServiceAccount exists, the ClusterRoleBinding subject points to `micro-app-dev:dev-vault-sa`, and `kubectl auth can-i create tokenreviews.authentication.k8s.io --as=system:serviceaccount:micro-app-dev:dev-vault-sa` returns `yes`.

If the response is HTTP 200 but `Authenticated: False`, inspect the response `error`, issuer and audience claims before continuing.

---

## 13. Stage 9 — Test direct Vault Kubernetes login

This test proves that Vault accepts the Dev JWT and role before VSO reconciliation is attempted. It also prevents confusing a `VaultAuth Ready=True` condition (resource validation) with a successful runtime login.

Ensure the Vault CA certificate exists on the master at `/home/ks/vault-ca.crt` from Stage 2.

**Run on `ks@master` while the temporary `$TOKEN` from Stage 7 is still set:**

```bash
TOKEN="$TOKEN" python3 - <<'PY'
import os
import json
import ssl
import urllib.request
import urllib.error

base = "https://192.168.56.16:8200"
token = os.environ.get("TOKEN", "")
if len(token.split(".")) != 3:
    raise SystemExit("ERROR: JWT is empty or invalid")

context = ssl.create_default_context(cafile="/home/ks/vault-ca.crt")
payload = json.dumps({"role": "dev-db-role", "jwt": token}).encode()
request = urllib.request.Request(
    base + "/v1/auth/kubernetes/login",
    data=payload,
    headers={"Content-Type": "application/json"},
    method="PUT"
)

try:
    with urllib.request.urlopen(request, context=context, timeout=15) as response:
        result = json.loads(response.read())
except urllib.error.HTTPError as error:
    print("Vault login failed: HTTP", error.code)
    try:
        body = json.loads(error.read())
        print("Errors:", body.get("errors"))
    except Exception:
        print("Vault returned an error response")
    raise SystemExit(1)

auth = result.get("auth") or {}
client_token = auth.get("client_token")
if not client_token:
    raise SystemExit("Vault response did not contain an authentication token")

print("Vault Kubernetes login: SUCCESS")
print("Granted policies:", auth.get("policies"))
print("Token TTL (seconds):", auth.get("lease_duration"))

# Revoke the short-lived test token immediately; never print it.
revoke = urllib.request.Request(
    base + "/v1/auth/token/revoke-self",
    data=b"{}",
    headers={
        "X-Vault-Token": client_token,
        "Content-Type": "application/json"
    },
    method="POST"
)
try:
    with urllib.request.urlopen(revoke, context=context, timeout=15):
        print("Temporary test Vault token: revoked")
except Exception:
    print("WARNING: Could not revoke the temporary test token; it will expire according to its Vault role TTL")
PY
```

Expected:

```text
Vault Kubernetes login: SUCCESS
Granted policies: [..., 'dev-db-policy']
Temporary test Vault token: revoked
```

If Vault login returns HTTP 403, stop and inspect:

1. The `dev-db-role` ServiceAccount name and namespace bindings.
2. The role audience (`vault`) and the token's `aud` claim.
3. `token_reviewer_jwt_set` (`false` for this design).
4. The ServiceAccount TokenReview ClusterRoleBinding.
5. Vault server logs and Kubernetes API server authentication logs.

Do not change application Deployments or create the destination Secret to work around an authentication error.

After both Stage 12 and Stage 13 pass, clear the temporary JWT:

```bash
unset TOKEN
```

---

## 14. Stage 10 — Create the VaultConnection resource

**Run on `ks@master`:**

```bash
cd ~/Micro_App_Doc/kubernetes
mkdir -p vault/dev
nano vault/dev/01-vault-connection.yaml
```

Use:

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

Validate and apply:

```bash
kubectl apply --dry-run=server -f vault/dev/01-vault-connection.yaml
kubectl apply -f vault/dev/01-vault-connection.yaml
```

Verify:

```bash
kubectl get vaultconnection dev-vault-connection -n micro-app-dev
kubectl describe vaultconnection dev-vault-connection -n micro-app-dev
```

Expected conditions include `Healthy=True` and `Ready=True`. This proves VSO can validate the Vault connection and TLS settings. It does **not** prove that a Kubernetes login has succeeded; Stage 13 is the direct login test.

---

## 15. Stage 11 — Create the VaultAuth resource

**Run on `ks@master`:**

```bash
nano vault/dev/02-vault-auth.yaml
```

Use the two audiences validated in Stages 11–13:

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
      - https://kubernetes.default.svc.cluster.local
    tokenExpirationSeconds: 600
```

Validate and apply:

```bash
kubectl apply --dry-run=server -f vault/dev/02-vault-auth.yaml
kubectl apply -f vault/dev/02-vault-auth.yaml
```

Check:

```bash
kubectl get vaultauth dev-vault-auth -n micro-app-dev
kubectl describe vaultauth dev-vault-auth -n micro-app-dev
```

A Ready condition confirms the resource is valid and accepted by VSO. Runtime login was separately proven in Stage 13.

---

## 16. Stage 12 — Create the VaultStaticSecret resource

Before applying this resource, confirm:

- `kv/dev/db-credentials` exists in Vault.
- It contains `DB_USERNAME` and `DB_PASSWORD`.
- The Dev role and policy are correct.
- The direct Vault login test succeeded.
- `dev-db-secret` does not already exist, or you have explicitly checked its keys and decided how to migrate it.
- The three Deployment names are exactly `auth-service`, `user-service`, and `item-service`.

**Run on `ks@master`:**

```bash
nano vault/dev/03-dev-db-secret.yaml
```

Use:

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
    name: dev-db-secret
  rolloutRestartTargets:
    - kind: Deployment
      name: auth-service
    - kind: Deployment
      name: user-service
    - kind: Deployment
      name: item-service
```

`overwrite: true` is intentionally omitted because the old `dev-db-secret` was deleted during cleanup. If a destination Secret exists during a future migration, inspect it first and only use `overwrite: true` when you intend VSO to take ownership of that Secret.

Validate and apply:

```bash
kubectl apply --dry-run=server -f vault/dev/03-dev-db-secret.yaml
kubectl apply -f vault/dev/03-dev-db-secret.yaml
```

---

## 17. Stage 13 — Validate synchronization

**Run on `ks@master`:**

Check the resources:

```bash
kubectl get vaultconnections -n micro-app-dev
kubectl get vaultauths -n micro-app-dev
kubectl get vaultstaticsecrets -n micro-app-dev
```

Watch the static secret:

```bash
kubectl get vaultstaticsecret dev-db-from-vault -n micro-app-dev -w
```

The expected status is:

| Column | Expected |
|---|---|
| `SYNCED` | `True` |
| `HEALTHY` | `True` |
| `READY` | `True` |

Describe the resource for Conditions and Events:

```bash
kubectl describe vaultstaticsecret dev-db-from-vault -n micro-app-dev
```

Check that VSO created the destination Secret:

```bash
kubectl get secret dev-db-secret -n micro-app-dev
```

List only the key names:

```bash
kubectl get secret dev-db-secret -n micro-app-dev \
  -o go-template='{{range $k,$v := .data}}{{$k}}{{"\n"}}{{end}}'
```

Expected minimum keys:

```text
DB_PASSWORD
DB_USERNAME
```

Never use `kubectl get secret ... -o yaml` or `-o json` when sharing terminal output, because Secret values are base64-encoded in those formats and can be decoded.

### Check VSO logs if synchronization fails

The observed VSO controller namespace is `vault-secrets-operator`:

```bash
kubectl logs deployment/vault-secrets-operator-controller-manager \
  -n vault-secrets-operator \
  --all-containers=true \
  --since=15m
```

Also inspect the exact resource:

```bash
kubectl describe vaultstaticsecret dev-db-from-vault -n micro-app-dev
```

Troubleshooting guide:

| Error | What to check |
|---|---|
| `ServiceAccount ... not found` | `dev-vault-sa` exists in `micro-app-dev`; VaultAuth references exactly that name and namespace. |
| Vault login HTTP `403 permission denied` | Re-run the valid JWT TokenReview test and direct Vault login test. Check role bindings, both JWT audiences, `system:auth-delegator`, and Vault's reviewer-JWT setting. |
| Vault login `permission denied` after TokenReview succeeds | Check `dev-db-role`, exact ServiceAccount/namespace binding, role audience `vault`, and Vault auth mount. |
| KV read HTTP `403` | Check `dev-db-policy` path is `kv/data/dev/db-credentials` and role has that policy. |
| KV read `404` / secret not found | Check KV v2 mount `kv`, path `dev/db-credentials`, and secret version/metadata. |
| TLS / `x509` error | Check Vault server certificate SAN contains IP `192.168.56.16`, `vault-ca` contains key `ca.crt`, and VaultConnection references `vault-ca`. |
| VaultConnection unhealthy | Check VSO Pod network to `192.168.56.16:8200`, UFW rules, listener address and CA trust. |
| Secret created but Pod still fails | Compare Secret key names with the `secretKeyRef` keys in each Deployment. |

Do not repeatedly delete and recreate ServiceAccounts or VSO resources without reading the newest `Status.Conditions` and Events. Historical events can show an old error after the original issue has been corrected; use the latest transition time and current status message.

---

## 18. Stage 14 — Verify the application Deployments

The application Pods must consume the Kubernetes Secret. They do not authenticate directly to Vault.

First inspect the existing Deployments and their environment references:

```bash
kubectl get deployment auth-service user-service item-service \
  -n micro-app-dev -o yaml
```

The relevant environment variables should reference `dev-db-secret`. For example:

```yaml
env:
  - name: SPRING_DATASOURCE_USERNAME
    valueFrom:
      secretKeyRef:
        name: dev-db-secret
        key: DB_USERNAME
  - name: SPRING_DATASOURCE_PASSWORD
    valueFrom:
      secretKeyRef:
        name: dev-db-secret
        key: DB_PASSWORD
```

Or, if the application expects the raw names `DB_USERNAME` and `DB_PASSWORD`:

```yaml
envFrom:
  - secretRef:
      name: dev-db-secret
```

Use the form that matches your existing application configuration. Do not add both forms unnecessarily. Do not change images, ports, probes, resource limits, Services or ConfigMaps as part of the Vault integration.

Your observed Item Service Deployment used:

- `SPRING_DATASOURCE_URL` from ConfigMap `external-postgres-item`.
- `SPRING_DATASOURCE_USERNAME` from key `DB_USERNAME` in Secret `dev-db-secret`.
- `SPRING_DATASOURCE_PASSWORD` from key `DB_PASSWORD` in Secret `dev-db-secret`.

Confirm Auth and User have equivalent references before assuming they consume the same Secret keys.

Check Pods:

```bash
kubectl get pods -n micro-app-dev -o wide
```

Check rollout status:

```bash
kubectl rollout status deployment/auth-service -n micro-app-dev
kubectl rollout status deployment/user-service -n micro-app-dev
kubectl rollout status deployment/item-service -n micro-app-dev
```

Check logs:

```bash
kubectl logs deployment/auth-service -n micro-app-dev --tail=100
kubectl logs deployment/user-service -n micro-app-dev --tail=100
kubectl logs deployment/item-service -n micro-app-dev --tail=100
```

Test the Auth, User and Item APIs and verify that each service connects to its intended Dev database.

---

## 19. What happens when the Dev password changes?

1. Update `DB_PASSWORD` at `kv/dev/db-credentials` in Vault.
2. VSO checks the static secret on its configured refresh interval (`60s` in this guide).
3. VSO updates `micro-app-dev/dev-db-secret` when it detects changed data.
4. Because HMAC secret data detection is enabled and rollout restart targets are configured, VSO restarts the specified Deployments when the synchronized secret data changes.
5. The restarted Spring Boot containers read the new environment variables at startup.

Do not update only the Vault password while leaving PostgreSQL unchanged, or vice versa. Coordinate the database password rotation and application rollout so the credentials remain valid.

---

## 20. Security and operational notes

- Never store Vault root tokens, unseal keys, JWTs, database passwords, or private CA keys in Git or this README.
- The Dev Vault role must only access `kv/data/dev/db-credentials`; do not grant it Test, QA, or Production paths.
- VSO synchronization creates a copy of the secret in Kubernetes. The value therefore exists in a Kubernetes Secret and in etcd. Enable Kubernetes encryption at rest, restrict `get/list/watch` access to Secrets with RBAC, and restrict who can create Pods in `micro-app-dev`.
- `dev-vault-sa` is the identity VSO uses for Vault authentication. The application Pods do not need to run as this ServiceAccount unless there is a separate requirement.
- Vault's Shamir seal requires manual unsealing after a reboot unless an auto-unseal mechanism is configured. Preserve the unseal shares separately and securely.
- Take and test Raft snapshots. A single-node Vault VM is a lab/single-node design, not a highly available production Vault cluster.
- Keep the Vault audit log protected and monitor disk capacity.
- Do not open Vault port `8200` to the public internet. Permit only the intended Kubernetes node/Pod networks and authorized administrative clients. Verify the real source IP used by VSO before adding Pod-CIDR firewall rules.
- Port `8201` is for Vault cluster communication. It is not required for inter-node communication in the current single-node Vault deployment.

---

## 21. Dev implementation checklist

- [ ] Kubernetes context is `kubernetes-admin@kubernetes` and nodes are Ready.
- [ ] VSO controller is running in `vault-secrets-operator` and its CRDs are registered.
- [ ] Vault is unsealed, authenticated, and KV v2 `kv/` is mounted.
- [ ] Vault Kubernetes auth is configured for `https://192.168.56.10:6443`.
- [ ] `token_reviewer_jwt_set=false` and `disable_iss_validation=true` for the client-JWT-as-reviewer design.
- [ ] `vault-ca` exists in `micro-app-dev` with key `ca.crt`.
- [ ] `dev-vault-sa` exists in `micro-app-dev`.
- [ ] `dev-vault-auth-delegator` binds `dev-vault-sa` to `system:auth-delegator`.
- [ ] JWT claims show the Kubernetes issuer, audiences `vault` and the API-server default audience, and subject `system:serviceaccount:micro-app-dev:dev-vault-sa`.
- [ ] Direct Kubernetes TokenReview returns `authenticated: true`.
- [ ] Direct Vault Kubernetes login succeeds and grants `dev-db-policy`.
- [ ] Vault secret `kv/dev/db-credentials` contains all keys required by the applications.
- [ ] Vault policy `dev-db-policy` reads only `kv/data/dev/db-credentials`.
- [ ] Vault role `dev-db-role` binds only `dev-vault-sa` in `micro-app-dev` and audience `vault`.
- [ ] VaultConnection is Healthy and Ready.
- [ ] VaultAuth is accepted/Ready.
- [ ] VaultStaticSecret reports `SYNCED=True`, `HEALTHY=True`, `READY=True`.
- [ ] Kubernetes Secret `dev-db-secret` exists and contains the required keys.
- [ ] Auth, User and Item Pods are Ready and can connect to their intended Dev databases.

---

## 22. Official documentation

- [Vault Kubernetes auth method](https://developer.hashicorp.com/vault/docs/auth/kubernetes)
- [Vault Kubernetes auth API](https://developer.hashicorp.com/vault/api-docs/auth/kubernetes)
- [Vault Secrets Operator installation](https://developer.hashicorp.com/vault/docs/deploy/kubernetes/vso/installation)
- [Vault Secrets Operator authentication](https://developer.hashicorp.com/vault/docs/deploy/kubernetes/vso/sources/vault/auth)
- [Vault Secrets Operator API reference](https://developer.hashicorp.com/vault/docs/deploy/kubernetes/vso/api-reference)
- [Vault CLI `kv put`](https://developer.hashicorp.com/vault/docs/commands/kv/put)
- [Kubernetes `kubectl create token`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_token/)
- [Kubernetes TokenReview API](https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/token-review-v1/)

---

**End of Dev integration runbook.** Complete the validation gates in order. Do not proceed to Test, QA, or Production until the Dev `VaultStaticSecret` is synchronized and all three Dev applications have been tested.
