# Remove / Reset the Dev HashiCorp Vault–Kubernetes Integration

This runbook removes the **Dev-specific Kubernetes-to-Vault integration** so it can be rebuilt cleanly. It is intentionally separate from the main Vault installation README.

> **Scope:** Dev environment only (`micro-app-dev`). This procedure does not uninstall Vault, erase Vault Raft data, remove the KV v2 engine, delete the stored Dev database credentials, uninstall Vault Secrets Operator (VSO), or remove application workloads.

## 1. Environment and resource inventory

| Component | Dev value |
|---|---|
| Kubernetes master | `192.168.56.10` (`ks@master`) |
| Vault VM | `192.168.56.16` (`ks@vault`) |
| Kubernetes namespace | `micro-app-dev` |
| VSO namespace | `vault-secrets-operator` (cluster-wide operator installation) |
| Vault auth mount | `kubernetes/` |
| Vault KV v2 mount | `kv/` |
| Stored Dev credential path | `kv/dev/db-credentials` |
| Vault Kubernetes role | `dev-db-role` |
| Vault policy | `dev-db-policy` |
| Kubernetes ServiceAccount | `dev-vault-sa` |
| ClusterRoleBinding | `dev-vault-auth-delegator` |
| VaultConnection | `dev-vault-connection` |
| VaultAuth | `dev-vault-auth` |
| VaultStaticSecret | `dev-db-from-vault` |
| Destination Kubernetes Secret | `dev-db-secret` |
| Kubernetes CA Secret | `vault-ca` (in `micro-app-dev`) |

## 2. What will be removed and what will be preserved

### 2.1 Remove only these Dev integration resources

**Kubernetes (`ks@master`):**

- `VaultStaticSecret/dev-db-from-vault`
- `VaultAuth/dev-vault-auth`
- `VaultConnection/dev-vault-connection`
- `ClusterRoleBinding/dev-vault-auth-delegator`
- ServiceAccount `dev-vault-sa` in `micro-app-dev`
- Destination Secret `dev-db-secret` in `micro-app-dev`, if present
- CA Secret `vault-ca` in `micro-app-dev`, only if no other VaultConnection in that namespace uses it

**Vault (`ks@vault`):**

- Kubernetes auth role `dev-db-role`
- Policy `dev-db-policy`

### 2.2 Preserve these resources

- Vault package installation, systemd service, and `/etc/vault.d/vault.hcl`
- Vault TLS server certificate, CA certificate, and private key
- Vault Raft data at `/opt/vault/data`
- Vault audit device and audit log at `/var/log/vault/audit.log`
- KV v2 mount `kv/`
- Existing stored credential `kv/dev/db-credentials` and its version history
- Kubernetes auth mount `kubernetes/` and its shared configuration
- VSO controller, its Deployment/ServiceAccount/RBAC, and all `secrets.hashicorp.com` CRDs
- Kubernetes namespace `micro-app-dev`
- Auth, User, Item, Frontend, and External PostgreSQL application resources and their Helm releases
- PostgreSQL databases and database users on the Dev database VM

> **Do not delete the `micro-app-dev` namespace.** Do not delete Helm release Secrets named `sh.helm.release.v1.*`; they are application Helm release metadata, not Vault credentials.

## 3. Before cleanup: confirm the target and back up local manifests

### 3.1 Run on `ks@master`

Confirm the current cluster context and namespace:

```bash
kubectl config current-context
kubectl get namespace micro-app-dev
kubectl get pods -n micro-app-dev
```

Confirm the VSO controller is still present. It must remain installed during cleanup so its custom resources can complete normal deletion/finalization:

```bash
kubectl get pods -n vault-secrets-operator
kubectl get crd | grep secrets.hashicorp.com
```

If the local Dev manifest directory exists, back it up before deleting anything:

```bash
cd ~/Micro_App_Doc/kubernetes

if [ -d vault/dev ]; then
  mkdir -p "$HOME/vault-dev-integration-backup"
  cp -a vault/dev/. "$HOME/vault-dev-integration-backup/"
  echo "Dev Vault manifests backed up to $HOME/vault-dev-integration-backup"
else
  echo "vault/dev does not exist; no local manifest backup was needed"
fi
```

Do not place credentials, Vault tokens, unseal keys, or private keys in the backup. The YAML files should contain references and resource configuration only.

### 3.2 Inventory current Dev integration resources

```bash
kubectl get vaultstaticsecrets -n micro-app-dev
kubectl get vaultauths -n micro-app-dev
kubectl get vaultconnections -n micro-app-dev
kubectl get serviceaccount dev-vault-sa -n micro-app-dev
kubectl get clusterrolebinding dev-vault-auth-delegator
kubectl get secret vault-ca dev-db-secret -n micro-app-dev
```

`NotFound` or `No resources found` is acceptable for a resource that has already been removed. Continue only after confirming the commands are targeting `micro-app-dev` and the intended Dev resource names.

## 4. Remove Dev custom resources from Kubernetes

**Run on `ks@master`.** Delete dependent VSO resources first, while the VSO controller is still running.

### 4.1 Delete VaultStaticSecret first

```bash
kubectl delete vaultstaticsecret dev-db-from-vault \
  -n micro-app-dev --ignore-not-found --wait=true --timeout=120s
```

Verify it is gone:

```bash
kubectl get vaultstaticsecret dev-db-from-vault -n micro-app-dev
```

If it remains in `Terminating`, do **not** remove its finalizer manually and do not uninstall VSO. Inspect the resource and controller logs:

```bash
kubectl describe vaultstaticsecret dev-db-from-vault -n micro-app-dev
kubectl logs deployment/vault-secrets-operator-controller-manager \
  -n vault-secrets-operator --all-containers=true --since=15m
```

Resolve the controller/finalizer issue before continuing. Removing VSO first can prevent normal cleanup.

### 4.2 Delete VaultAuth

```bash
kubectl delete vaultauth dev-vault-auth \
  -n micro-app-dev --ignore-not-found --wait=true --timeout=120s
```

Verify:

```bash
kubectl get vaultauth dev-vault-auth -n micro-app-dev
```

### 4.3 Delete VaultConnection

```bash
kubectl delete vaultconnection dev-vault-connection \
  -n micro-app-dev --ignore-not-found --wait=true --timeout=120s
```

Verify:

```bash
kubectl get vaultconnection dev-vault-connection -n micro-app-dev
```

## 5. Remove the destination Secret and CA Secret

### 5.1 Remove the Dev destination Secret

A VSO resource being deleted should not be assumed to have removed its destination Secret. Check and explicitly remove the Dev copy after the `VaultStaticSecret` is gone:

```bash
kubectl get secret dev-db-secret -n micro-app-dev
```

If it exists and you intend to remove the Kubernetes copy:

```bash
kubectl delete secret dev-db-secret \
  -n micro-app-dev --ignore-not-found
```

This does **not** delete `kv/dev/db-credentials` from Vault or delete any PostgreSQL database/user.

### 5.2 Remove the CA Secret only if it is no longer referenced

Check for remaining VaultConnection resources in Dev:

```bash
kubectl get vaultconnections -n micro-app-dev
```

If no remaining Dev VaultConnection references `vault-ca`, remove the Kubernetes copy:

```bash
kubectl delete secret vault-ca \
  -n micro-app-dev --ignore-not-found
```

If another resource in `micro-app-dev` still uses this CA Secret, keep it. A Secret in one namespace is separate from a Secret with the same name in another namespace.

Do not delete the original CA certificate or Vault TLS files from the Vault VM.

## 6. Remove the Dev ServiceAccount and ClusterRoleBinding

After `VaultStaticSecret`, `VaultAuth`, and `VaultConnection` have been removed, delete the Dev-specific RBAC resources.

```bash
kubectl delete clusterrolebinding dev-vault-auth-delegator \
  --ignore-not-found

kubectl delete serviceaccount dev-vault-sa \
  -n micro-app-dev --ignore-not-found
```

Verify both are absent:

```bash
kubectl get clusterrolebinding dev-vault-auth-delegator
kubectl get serviceaccount dev-vault-sa -n micro-app-dev
```

The ClusterRole `system:auth-delegator` is a Kubernetes built-in role and must not be deleted. Only the Dev-specific ClusterRoleBinding is removed.

## 7. Remove the Dev-specific role and policy from Vault

**Switch to `ks@vault` (`192.168.56.16`). Do not run these Vault CLI commands on `ks@master`.**

Set the Vault CLI endpoint and CA file:

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"
```

Check Vault is running, unsealed, and that the current administrator token is valid:

```bash
vault status
vault token lookup >/dev/null && echo "Vault authentication successful"
```

Before deleting, inspect the exact Dev role and policy:

```bash
vault read auth/kubernetes/role/dev-db-role
vault policy read dev-db-policy
```

If these are the Dev-specific role and policy described in this runbook, remove them:

```bash
vault delete auth/kubernetes/role/dev-db-role
vault policy delete dev-db-policy
```

Verify the role and policy are absent:

```bash
vault list auth/kubernetes/role
vault policy list
```

If a role or policy is already absent, that is acceptable.

> **Do not run `vault auth disable kubernetes`.** The `kubernetes/` auth mount and its configuration are shared by environment-specific roles and may be used later by Test, QA, or Production. This cleanup removes only `dev-db-role` and `dev-db-policy`.

> **Do not delete `kv/dev/db-credentials`.** The stored Dev database secret is intentionally preserved so it can be reused during the next integration attempt. This reset removes Kubernetes access to that secret, not the secret itself.

## 8. Verify the clean state on Kubernetes

**Return to `ks@master`.**

Check the Dev-specific VSO resources:

```bash
kubectl get vaultstaticsecrets,vaultauths,vaultconnections -n micro-app-dev
```

Check the ServiceAccount, ClusterRoleBinding, and Kubernetes Secrets:

```bash
kubectl get serviceaccount dev-vault-sa -n micro-app-dev
kubectl get clusterrolebinding dev-vault-auth-delegator
kubectl get secret vault-ca dev-db-secret -n micro-app-dev
```

The Dev integration resources should be absent. `NotFound` responses are expected.

Now verify the components that must remain:

```bash
kubectl get namespace micro-app-dev
kubectl get pods -n vault-secrets-operator
kubectl get crd | grep secrets.hashicorp.com
kubectl get deployments -n micro-app-dev
kubectl get services -n micro-app-dev
```

The namespace, application workloads, VSO controller, and VSO CRDs should still exist.

## 9. Optional: remove the local Dev YAML directory

The local manifest directory does not control live Kubernetes resources. Removing it alone does not clean up the cluster. Only after the Kubernetes and Vault cleanup has been verified and the backup exists, you may create a fresh directory:

```bash
cd ~/Micro_App_Doc/kubernetes

# Optional: remove only the local Dev integration YAML directory.
# This does not remove Kubernetes resources or Vault data.
rm -rf vault/dev
mkdir -p vault/dev
```

Keep `$HOME/vault-dev-integration-backup` until the new Dev integration has been tested successfully.

## 10. Final cleanup checklist

- [ ] Confirmed the Kubernetes context and `micro-app-dev` namespace.
- [ ] Backed up local Dev integration YAML files, if present.
- [ ] Deleted `VaultStaticSecret/dev-db-from-vault` and confirmed it is gone.
- [ ] Deleted `VaultAuth/dev-vault-auth`.
- [ ] Deleted `VaultConnection/dev-vault-connection`.
- [ ] Deleted `dev-db-secret` from `micro-app-dev`, if present.
- [ ] Deleted `vault-ca` from `micro-app-dev` only if no remaining Dev resource uses it.
- [ ] Deleted ServiceAccount `dev-vault-sa`.
- [ ] Deleted ClusterRoleBinding `dev-vault-auth-delegator`.
- [ ] Deleted Vault role `dev-db-role`.
- [ ] Deleted Vault policy `dev-db-policy`.
- [ ] Preserved the Vault Kubernetes auth mount and its shared configuration.
- [ ] Preserved Vault KV v2 mount and `kv/dev/db-credentials`.
- [ ] Preserved Vault Raft data, TLS files, audit logging, and Vault installation.
- [ ] Preserved VSO controller and CRDs.
- [ ] Preserved `micro-app-dev`, application workloads, Helm releases, and PostgreSQL databases/users.

When all applicable checks pass, the Dev Vault–Kubernetes integration is clean and ready to be rebuilt from the first ServiceAccount and authentication test.
