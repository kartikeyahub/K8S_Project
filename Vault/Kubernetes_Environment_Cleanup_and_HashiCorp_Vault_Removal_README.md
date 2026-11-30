# Kubernetes Environment Cleanup & HashiCorp Vault Removal

## 1. Purpose

This runbook describes two different cleanup procedures for the Kubernetes microservices project and its HashiCorp Vault integration.

Choose the procedure that matches your goal:

| Option | Purpose | What remains |
|---|---|---|
| **Option A – Dev Vault integration reset** | Remove only the Dev Kubernetes-to-Vault integration so it can be rebuilt | Vault server, Vault Secrets Operator (VSO), VSO CRDs, application workloads, Helm releases, PostgreSQL and stored Vault credentials |
| **Option B – Complete Kubernetes and Vault integration cleanup** | Remove application workloads and the Vault Secrets Operator integration from Kubernetes | External PostgreSQL VMs and, unless separately removed, the standalone Vault server |
| **Option C – Optional standalone Vault server removal** | Retire the Vault server VM itself | Nothing on that VM should be assumed preserved; perform only after backups and explicit confirmation |

> **Important:** Option A and Option B are different procedures. Do not run Option B after Option A unless you also intend to remove the operator and application environment. Option C is optional and separate from Kubernetes cleanup.

---

## 2. Project environment reference

The following values are based on the project setup documented in the supplied runbooks.

| Component | Value |
|---|---|
| Kubernetes master | `192.168.56.10` (`ks@master`) |
| Vault VM | `192.168.56.16` (`ks@vault`) |
| Application namespaces | `micro-app`, `micro-app-dev`, `micro-app-test`, `micro-app-qa` |
| VSO namespace | `vault-secrets-operator` |
| Dev Vault auth mount | `kubernetes/` |
| Vault KV v2 mount | `kv/` |
| Dev credential path | `kv/dev/db-credentials` |
| Dev Vault Kubernetes role | `dev-db-role` |
| Dev Vault policy | `dev-db-policy` |
| Dev ServiceAccount | `dev-vault-sa` |
| Dev ClusterRoleBinding | `dev-vault-auth-delegator` |
| Dev VaultConnection | `dev-vault-connection` |
| Dev VaultAuth | `dev-vault-auth` |
| Dev VaultStaticSecret | `dev-db-from-vault` |
| Dev destination Kubernetes Secret | `dev-db-secret` |
| Dev CA Kubernetes Secret | `vault-ca` |

Confirm names and current state in the cluster before deleting anything. Do not assume that every resource listed here still exists.

---

# OPTION A – Reset only the Dev Vault–Kubernetes integration

## 3. Scope of the Dev-only reset

Use this procedure when you want to remove and rebuild the Dev integration without uninstalling Vault or VSO.

### 3.1 Resources to remove

**Kubernetes (`ks@master`):**

- `VaultStaticSecret/dev-db-from-vault` in `micro-app-dev`
- `VaultAuth/dev-vault-auth` in `micro-app-dev`
- `VaultConnection/dev-vault-connection` in `micro-app-dev`
- `ClusterRoleBinding/dev-vault-auth-delegator`
- ServiceAccount `dev-vault-sa` in `micro-app-dev`
- Destination Secret `dev-db-secret` in `micro-app-dev`, if present
- CA Secret `vault-ca` in `micro-app-dev`, only if no other Dev VaultConnection uses it

**Vault (`ks@vault`):**

- Kubernetes auth role `dev-db-role`
- Policy `dev-db-policy`

### 3.2 Resources to preserve

- Vault package installation, systemd service and `/etc/vault.d/vault.hcl`
- Vault TLS server certificate, CA certificate and private key
- Vault Raft data at `/opt/vault/data`
- Vault audit device and audit log at `/var/log/vault/audit.log`
- KV v2 mount `kv/`
- Stored Dev credential `kv/dev/db-credentials` and its version history
- Kubernetes auth mount `kubernetes/` and its shared configuration
- VSO controller, its Deployment, ServiceAccount, RBAC and all `secrets.hashicorp.com` CRDs
- Kubernetes namespace `micro-app-dev`
- Auth, User, Item, Frontend and External PostgreSQL application resources and their Helm releases
- PostgreSQL databases and database users on the Dev database VM

> **Do not delete the `micro-app-dev` namespace.** Do not delete Helm release Secrets named `sh.helm.release.v1.*`; they are Helm release metadata, not Vault credentials.

## 4. Before Dev cleanup: confirm target and back up local manifests

Run on `ks@master`.

Confirm the current context and Dev namespace:

```bash
kubectl config current-context
kubectl get namespace micro-app-dev
kubectl get pods -n micro-app-dev
```

Confirm VSO is running. It must remain installed while its custom resources are being deleted so that the controller can complete normal finalization.

```bash
kubectl get pods -n vault-secrets-operator
kubectl get crd | grep secrets.hashicorp.com
```

Back up local Dev manifests if the directory exists:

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

Do not put Vault tokens, unseal keys, credentials or private keys in this backup. Keep configuration manifests free of secret values.

## 5. Inventory Dev integration resources

Run on `ks@master`:

```bash
kubectl get vaultstaticsecrets -n micro-app-dev
kubectl get vaultauths -n micro-app-dev
kubectl get vaultconnections -n micro-app-dev

kubectl get serviceaccount dev-vault-sa -n micro-app-dev
kubectl get clusterrolebinding dev-vault-auth-delegator

kubectl get secret vault-ca dev-db-secret -n micro-app-dev
```

`NotFound` or `No resources found` is acceptable for resources already removed. Confirm that the context and namespace are correct before continuing.

## 6. Delete Dev custom resources in dependency order

**Keep VSO running during this section.** Delete the `VaultStaticSecret` first, then `VaultAuth`, then `VaultConnection`.

### 6.1 Delete VaultStaticSecret

```bash
kubectl delete vaultstaticsecret dev-db-from-vault \
  -n micro-app-dev --ignore-not-found --wait=true --timeout=120s
```

Verify:

```bash
kubectl get vaultstaticsecret dev-db-from-vault -n micro-app-dev
```

If it remains in `Terminating`, do not remove its finalizer manually and do not uninstall VSO. Inspect the resource and controller logs:

```bash
kubectl describe vaultstaticsecret dev-db-from-vault -n micro-app-dev

kubectl logs deployment/vault-secrets-operator-controller-manager \
  -n vault-secrets-operator --all-containers=true --since=15m
```

Resolve the controller/finalizer issue before continuing. Removing VSO first can prevent normal cleanup.

### 6.2 Delete VaultAuth

```bash
kubectl delete vaultauth dev-vault-auth \
  -n micro-app-dev --ignore-not-found --wait=true --timeout=120s
```

Verify:

```bash
kubectl get vaultauth dev-vault-auth -n micro-app-dev
```

### 6.3 Delete VaultConnection

```bash
kubectl delete vaultconnection dev-vault-connection \
  -n micro-app-dev --ignore-not-found --wait=true --timeout=120s
```

Verify:

```bash
kubectl get vaultconnection dev-vault-connection -n micro-app-dev
```

## 7. Remove Dev destination Secret and CA Secret

### 7.1 Remove destination Secret

After the `VaultStaticSecret` is gone, check the destination Secret:

```bash
kubectl get secret dev-db-secret -n micro-app-dev
```

If it exists and you intend to remove the Kubernetes copy:

```bash
kubectl delete secret dev-db-secret \
  -n micro-app-dev --ignore-not-found
```

This does **not** delete `kv/dev/db-credentials` from Vault and does not delete a PostgreSQL database or user.

### 7.2 Remove CA Secret only if it is no longer referenced

Check for remaining Dev VaultConnection resources:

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

## 8. Remove Dev ServiceAccount and ClusterRoleBinding

After the Dev Vault custom resources have been removed:

```bash
kubectl delete clusterrolebinding dev-vault-auth-delegator \
  --ignore-not-found

kubectl delete serviceaccount dev-vault-sa \
  -n micro-app-dev --ignore-not-found
```

Verify:

```bash
kubectl get clusterrolebinding dev-vault-auth-delegator
kubectl get serviceaccount dev-vault-sa -n micro-app-dev
```

The ClusterRole `system:auth-delegator` is a Kubernetes built-in role. Do not delete it. Only remove the Dev-specific ClusterRoleBinding.

## 9. Remove Dev-specific role and policy from Vault

Switch to `ks@vault` (`192.168.56.16`). Do not run these Vault CLI commands on `ks@master`.

Set the Vault endpoint and CA file:

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"
```

Check Vault status and confirm the current administrator token works:

```bash
vault status
vault token lookup >/dev/null && echo "Vault authentication successful"
```

Inspect the exact Dev role and policy before deleting:

```bash
vault read auth/kubernetes/role/dev-db-role
vault policy read dev-db-policy
```

If these are the Dev-specific role and policy described in this runbook, remove them:

```bash
vault delete auth/kubernetes/role/dev-db-role
vault policy delete dev-db-policy
```

Verify:

```bash
vault list auth/kubernetes/role
vault policy list
```

If a role or policy is already absent, that is acceptable.

> **Do not run `vault auth disable kubernetes`.** The `kubernetes/` auth mount and its configuration are shared by environment-specific roles and may be used later by Test, QA or Production. This reset removes only `dev-db-role` and `dev-db-policy`.

> **Do not delete `kv/dev/db-credentials`.** The stored Dev database secret is intentionally preserved for the next integration attempt. This reset removes Kubernetes access to that secret, not the secret itself.

## 10. Verify Dev-only cleanup

Return to `ks@master`.

Check Dev custom resources:

```bash
kubectl get vaultstaticsecrets,vaultauths,vaultconnections -n micro-app-dev
```

Check the ServiceAccount, ClusterRoleBinding and Secrets:

```bash
kubectl get serviceaccount dev-vault-sa -n micro-app-dev
kubectl get clusterrolebinding dev-vault-auth-delegator
kubectl get secret vault-ca dev-db-secret -n micro-app-dev
```

The Dev integration resources should be absent. `NotFound` responses are expected.

Verify the components that must remain:

```bash
kubectl get namespace micro-app-dev
kubectl get pods -n vault-secrets-operator
kubectl get crd | grep secrets.hashicorp.com
kubectl get deployments -n micro-app-dev
kubectl get services -n micro-app-dev
```

The namespace, application workloads, VSO controller and VSO CRDs should still exist.

## 11. Optional: reset local Dev YAML directory

The local manifest directory does not control live Kubernetes resources. Removing it alone does not clean up the cluster.

Only after Kubernetes and Vault cleanup has been verified and the backup exists, you may recreate the directory:

```bash
cd ~/Micro_App_Doc/kubernetes

# Optional: remove only the local Dev integration YAML directory.
# This does not remove Kubernetes resources or Vault data.
rm -rf vault/dev
mkdir -p vault/dev
```

Keep `$HOME/vault-dev-integration-backup` until the new Dev integration has been tested successfully.

### Dev-only reset checklist

- [ ] Confirmed Kubernetes context and `micro-app-dev` namespace
- [ ] Backed up local Dev integration YAML files, if present
- [ ] Deleted `VaultStaticSecret/dev-db-from-vault` and confirmed it is gone
- [ ] Deleted `VaultAuth/dev-vault-auth`
- [ ] Deleted `VaultConnection/dev-vault-connection`
- [ ] Deleted `dev-db-secret` from `micro-app-dev`, if present
- [ ] Deleted `vault-ca` only if no remaining Dev resource uses it
- [ ] Deleted ServiceAccount `dev-vault-sa`
- [ ] Deleted ClusterRoleBinding `dev-vault-auth-delegator`
- [ ] Deleted Vault role `dev-db-role`
- [ ] Deleted Vault policy `dev-db-policy`
- [ ] Preserved the Vault Kubernetes auth mount and its shared configuration
- [ ] Preserved Vault KV v2 mount and `kv/dev/db-credentials`
- [ ] Preserved Vault Raft data, TLS files, audit logging and Vault installation
- [ ] Preserved VSO controller and CRDs
- [ ] Preserved `micro-app-dev`, application workloads, Helm releases and PostgreSQL databases/users

When all applicable checks pass, the Dev Vault–Kubernetes integration is clean and ready to be rebuilt.

---

# OPTION B – Complete Kubernetes application and Vault Secrets Operator cleanup

## 12. Scope and warnings

Use this procedure when you intend to remove the Kubernetes application environment and completely remove Vault Secrets Operator from the cluster.

This procedure can remove:

- Application Helm releases and workloads
- Application ConfigMaps and Kubernetes Secrets
- Dev, Test, QA and shared application namespaces, if selected
- Vault Secrets Operator Helm release and namespace
- Vault Secrets Operator custom resources and CRDs

This procedure does **not** automatically uninstall the standalone Vault server on `192.168.56.16`, remove its stored secrets, or remove external PostgreSQL VMs.

> **Important ordering:** If Vault custom resources such as `VaultStaticSecret`, `VaultAuth` or `VaultConnection` exist, delete them while VSO is still running. Do not uninstall the operator before its custom resources have completed deletion/finalization.

## 13. Inventory namespaces, Helm releases and workloads

Run on `ks@master`:

```bash
kubectl get namespaces
helm list -A

kubectl get pods -A
kubectl get deployments -A
kubectl get statefulsets -A
kubectl get services -A
```

The project namespaces may include:

```text
micro-app
micro-app-dev
micro-app-test
micro-app-qa
vault-secrets-operator
```

Confirm actual names and releases before proceeding.

## 14. Back up resources and configuration that may be needed

Before deleting resources, save any application manifests, Helm values files, Vault integration YAML and database backup files needed for rebuilding.

For example, back up local project files:

```bash
cd ~/Micro_App_Doc

mkdir -p "$HOME/micro-app-cleanup-backup"
cp -a kubernetes "$HOME/micro-app-cleanup-backup/"
cp -a helm "$HOME/micro-app-cleanup-backup/" 2>/dev/null || true
```

Review the backup and ensure it does not contain plaintext passwords, Vault tokens, unseal keys or private keys.

For important database data, take a database-native backup before removing any database workload or storage.

## 15. Remove Vault custom resources first

List VSO custom resources across the namespaces being cleaned:

```bash
kubectl get vaultstaticsecrets -A
kubectl get vaultdynamicsecrets -A
kubectl get vaultpkisecrets -A
kubectl get vaultauths -A
kubectl get vaultauthglobals -A
kubectl get vaultconnections -A
```

Delete the resources that belong to the integration being retired. For the Dev integration described in Option A, use the named-resource commands in Sections 6–8.

For other environments, inspect the actual resource names and delete their dependent resources while the VSO controller is still running. Do not guess resource names.

If a resource remains in `Terminating`, inspect it and the VSO controller logs before proceeding:

```bash
kubectl describe <RESOURCE_KIND> <RESOURCE_NAME> -n <NAMESPACE>

kubectl logs deployment/vault-secrets-operator-controller-manager \
  -n vault-secrets-operator --all-containers=true --since=15m
```

Do not remove finalizers manually as a routine cleanup step. Resolve the controller or connectivity issue first.

## 16. Remove application Helm releases

First identify the actual release names:

```bash
helm list -n micro-app-dev
helm list -n micro-app-test
helm list -n micro-app-qa
helm list -n micro-app
```

Example development releases:

```bash
helm uninstall frontend -n micro-app-dev
helm uninstall auth-service -n micro-app-dev
helm uninstall user-service -n micro-app-dev
helm uninstall item-service -n micro-app-dev
helm uninstall external-postgres -n micro-app-dev
```

Example test releases, only if they exist:

```bash
helm uninstall frontend -n micro-app-test
helm uninstall auth-service -n micro-app-test
helm uninstall user-service -n micro-app-test
helm uninstall item-service -n micro-app-test
helm uninstall external-postgres -n micro-app-test
```

Example QA releases, only if they exist:

```bash
helm uninstall frontend -n micro-app-qa
helm uninstall auth-service -n micro-app-qa
helm uninstall user-service -n micro-app-qa
helm uninstall item-service -n micro-app-qa
helm uninstall external-postgres -n micro-app-qa
```

If PostgreSQL in `micro-app` was installed through Helm, identify its actual release:

```bash
helm list -n micro-app
```

Then uninstall only the confirmed release if you intend to remove that database workload:

```bash
helm uninstall <POSTGRES_RELEASE_NAME> -n micro-app
```

> Use exact Helm release names from `helm list`. A Deployment name and Helm release name are not necessarily the same.

Verify:

```bash
helm list -A
```

## 17. Inspect and remove remaining application ConfigMaps

List ConfigMaps:

```bash
kubectl get configmaps -n micro-app-dev
kubectl get configmaps -n micro-app-test
kubectl get configmaps -n micro-app-qa
kubectl get configmaps -n micro-app
```

The external PostgreSQL chart previously created these example ConfigMaps:

```text
external-postgres-auth
external-postgres-user
external-postgres-item
```

If they remain after Helm uninstall and are no longer required, remove them.

Development:

```bash
kubectl delete configmap external-postgres-auth -n micro-app-dev --ignore-not-found
kubectl delete configmap external-postgres-user -n micro-app-dev --ignore-not-found
kubectl delete configmap external-postgres-item -n micro-app-dev --ignore-not-found
```

Test:

```bash
kubectl delete configmap external-postgres-auth -n micro-app-test --ignore-not-found
kubectl delete configmap external-postgres-user -n micro-app-test --ignore-not-found
kubectl delete configmap external-postgres-item -n micro-app-test --ignore-not-found
```

QA:

```bash
kubectl delete configmap external-postgres-auth -n micro-app-qa --ignore-not-found
kubectl delete configmap external-postgres-user -n micro-app-qa --ignore-not-found
kubectl delete configmap external-postgres-item -n micro-app-qa --ignore-not-found
```

Check remaining ConfigMaps:

```bash
kubectl get configmaps -A
```

Do not blindly delete system ConfigMaps such as `kube-root-ca.crt`.

## 18. Inspect and remove application Kubernetes Secrets

List Secrets:

```bash
kubectl get secrets -n micro-app-dev
kubectl get secrets -n micro-app-test
kubectl get secrets -n micro-app-qa
kubectl get secrets -n micro-app
```

The project previously used these database Secrets:

```text
dev-db-secret
test-db-secret
qa-db-secret
```

If these are no longer needed, remove them:

```bash
kubectl delete secret dev-db-secret -n micro-app-dev --ignore-not-found
kubectl delete secret test-db-secret -n micro-app-test --ignore-not-found
kubectl delete secret qa-db-secret -n micro-app-qa --ignore-not-found
```

Inspect Vault-related Kubernetes Secrets separately:

```bash
kubectl get secrets -A | grep -i vault
```

Remove only Secrets confirmed to be obsolete and owned by the integration being retired.

Do not indiscriminately delete Kubernetes system Secrets, TLS certificates, registry credentials or credentials used by other workloads.

Deleting a Kubernetes Secret does not change the corresponding PostgreSQL password or remove a secret stored in Vault.

## 19. Uninstall Vault Secrets Operator

Only proceed after the VSO custom resources have been removed and their deletion/finalization has completed.

Confirm the release and namespace:

```bash
helm list -A | grep vault
kubectl get pods -n vault-secrets-operator
```

The project installation was:

```text
Release:   vault-secrets-operator
Namespace: vault-secrets-operator
Chart:     vault-secrets-operator-1.6.0
```

Uninstall:

```bash
helm uninstall vault-secrets-operator -n vault-secrets-operator
```

Verify:

```bash
helm list -A | grep vault
kubectl get pods -n vault-secrets-operator
```

## 20. Inspect remaining VSO ConfigMaps and Secrets

After Helm uninstall, inspect the operator namespace:

```bash
kubectl get configmaps -n vault-secrets-operator
kubectl get secrets -n vault-secrets-operator
```

Search for Vault-related ConfigMaps and Secrets across namespaces:

```bash
kubectl get configmaps -A | grep -i vault
kubectl get secrets -A | grep -i vault
```

If operator-specific resources remain, identify their owner and purpose before deleting them:

```bash
kubectl delete configmap <CONFIGMAP_NAME> -n vault-secrets-operator
kubectl delete secret <SECRET_NAME> -n vault-secrets-operator
```

Do not delete resources needed by another application or integration.

## 21. Remove the VSO namespace

After checking for remaining required resources:

```bash
kubectl delete namespace vault-secrets-operator
```

Verify:

```bash
kubectl get namespace vault-secrets-operator
```

## 22. Inspect and remove Vault CRDs

The VSO installation previously had these six CRDs:

```text
vaultauthglobals.secrets.hashicorp.com
vaultauths.secrets.hashicorp.com
vaultconnections.secrets.hashicorp.com
vaultdynamicsecrets.secrets.hashicorp.com
vaultpkisecrets.secrets.hashicorp.com
vaultstaticsecrets.secrets.hashicorp.com
```

Check which CRDs exist:

```bash
kubectl get crds | grep vault
```

Before deleting CRDs, verify that no custom resources remain:

```bash
kubectl get vaultauthglobals -A
kubectl get vaultauths -A
kubectl get vaultconnections -A
kubectl get vaultdynamicsecrets -A
kubectl get vaultpkisecrets -A
kubectl get vaultstaticsecrets -A
```

Back up any custom resource configuration that may be needed later.

**Warning:** Deleting a CRD removes its associated custom resources from Kubernetes. Delete these CRDs only when you intend to completely remove the VSO API and no longer need those resources.

```bash
kubectl delete crd \
  vaultauthglobals.secrets.hashicorp.com \
  vaultauths.secrets.hashicorp.com \
  vaultconnections.secrets.hashicorp.com \
  vaultdynamicsecrets.secrets.hashicorp.com \
  vaultpkisecrets.secrets.hashicorp.com \
  vaultstaticsecrets.secrets.hashicorp.com
```

Verify:

```bash
kubectl get crds | grep vault
```

No output means no CRDs matching `vault` remain.

## 23. Remove application namespaces (optional)

There are two approaches.

### 23.1 Selective cleanup – retain namespaces

If you want to retain the namespaces, inspect the remaining resources:

```bash
kubectl get all -n micro-app-dev
kubectl get configmaps,secrets -n micro-app-dev
```

Repeat for Test and QA. Remove only resources that are no longer required.

### 23.2 Complete namespace removal

> **Destructive:** Namespace deletion removes all namespaced resources in that namespace, including Deployments, Services, Pods, ConfigMaps, Secrets, PVCs and custom resources. Confirm that no database or application data must be retained.

If you intend to remove the complete application namespaces:

```bash
kubectl delete namespace micro-app-dev
kubectl delete namespace micro-app-test
kubectl delete namespace micro-app-qa
```

If the main `micro-app` namespace is also being retired:

```bash
kubectl delete namespace micro-app
```

Verify:

```bash
kubectl get namespaces
```

Do not delete namespaces as part of the Dev-only reset in Option A.

## 24. PostgreSQL StatefulSet and persistent storage checks

The project previously used a PostgreSQL StatefulSet and a `postgres-pv` PersistentVolume with a `Retain` reclaim policy.

Inspect before removing storage:

```bash
kubectl get statefulsets -A
kubectl get pods -A | grep postgres
kubectl get pvc -A
kubectl get pv
```

Back up any required database data before removing a PostgreSQL workload.

If PostgreSQL was installed through Helm, identify its release:

```bash
helm list -n micro-app
```

Only uninstall the confirmed release if you intend to remove that workload:

```bash
helm uninstall <POSTGRES_RELEASE_NAME> -n micro-app
```

If it was created from raw manifests, remove it using the corresponding manifests or resources.

> **Persistent data warning:** Deleting a PVC or PV can cause permanent data loss depending on the storage configuration and reclaim policy. With `Retain`, a PV can remain after its PVC is removed. Inspect the PV and underlying data directory before taking further action.

External PostgreSQL VMs and their databases are not removed by Kubernetes namespace or Helm cleanup.

---

# OPTION C – Optional removal of the standalone HashiCorp Vault server

## 25. Understand the difference: VSO vs Vault server

The architecture has two separate components:

```text
Kubernetes Cluster
    |
    |-- Vault Secrets Operator
    |       |
    |       |-- VaultAuth
    |       |-- VaultConnection
    |       |-- VaultStaticSecret
    |       |
    |       +------> Kubernetes Secrets
    |
    +----------------------------+
                                 |
                                 v
                       HashiCorp Vault VM
                                 |
                                 |-- Vault systemd service
                                 |-- Vault configuration
                                 |-- Storage backend / Raft data
                                 |-- Policies
                                 |-- Secret engines
                                 +-- Stored secrets
```

Uninstalling VSO does not uninstall Vault from its separate VM. Option C is only for retiring the standalone Vault server itself.

## 26. Check Vault service

Log in to the Vault VM:

```bash
ssh ks@192.168.56.16
```

Check service status and version:

```bash
sudo systemctl status vault
vault version
```

## 27. Stop and disable Vault

Only if you have decided to retire the Vault server:

```bash
sudo systemctl stop vault
sudo systemctl disable vault
```

Verify:

```bash
sudo systemctl status vault
```

## 28. Identify Vault configuration and data

Inspect the systemd service configuration:

```bash
sudo systemctl cat vault
```

Inspect the configuration directory:

```bash
sudo ls -la /etc/vault.d/
```

Inspect storage configuration:

```bash
sudo grep -nE 'storage|path|file_path' /etc/vault.d/*.hcl
```

Check the previously used data directory:

```bash
sudo ls -la /opt/vault/
```

The actual storage location depends on the configured storage backend.

> **Critical:** Do not delete Vault Raft data, TLS certificates, CA private keys, audit logs, policies or stored secrets until required backups have been made and the retention decision is confirmed.

## 29. Optional: uninstall Vault package

Only after backup and confirmation that Vault is no longer required:

```bash
sudo apt remove vault
```

To purge the package and package-managed configuration:

```bash
sudo apt purge vault
```

Package removal or purge does not necessarily remove custom data directories or manually created files. Inspect them separately; do not assume they were deleted.

## 30. Optional: remove Vault firewall rules

If the Vault VM is permanently retired, inspect its UFW rules:

```bash
sudo ufw status numbered
```

The previous configuration allowed TCP port `8200` from these Kubernetes nodes:

```text
192.168.56.10
192.168.56.11
192.168.56.12
192.168.56.13
```

If these rules are no longer needed, delete the matching current rule numbers:

```bash
sudo ufw delete <RULE_NUMBER>
```

Verify:

```bash
sudo ufw status
```

Do not remove rules that are still needed by another service.

---

# 31. Final verification

## 31.1 Kubernetes inventory

```bash
kubectl get namespaces
kubectl get pods -A
kubectl get deployments -A
kubectl get statefulsets -A
kubectl get services -A
```

## 31.2 ConfigMaps and Secrets

```bash
kubectl get configmaps -A
kubectl get secrets -A
```

Review Vault-related entries:

```bash
kubectl get configmaps -A | grep -i vault
kubectl get secrets -A | grep -i vault
```

## 31.3 Helm releases

```bash
helm list -A
```

## 31.4 Vault CRDs and custom resources

```bash
kubectl get crds | grep vault
```

If VSO remains installed (Option A), inspect the relevant custom resources:

```bash
kubectl get vaultstaticsecrets,vaultauths,vaultconnections -A
```

If VSO has been completely removed (Option B), its CRDs should also be absent if you chose to delete them.

## 31.5 Persistent storage

```bash
kubectl get pv
kubectl get pvc -A
```

Review remaining PVs and the underlying data before any manual storage cleanup.

---

# 32. Cleanup checklists

## Option A – Dev Vault integration reset

- [ ] Confirmed Kubernetes context and `micro-app-dev` namespace
- [ ] Backed up local Dev integration manifests
- [ ] Deleted Dev `VaultStaticSecret`
- [ ] Deleted Dev `VaultAuth`
- [ ] Deleted Dev `VaultConnection`
- [ ] Removed Dev destination Secret `dev-db-secret`, if present
- [ ] Removed Dev CA Secret `vault-ca` only if no longer referenced
- [ ] Removed ServiceAccount `dev-vault-sa`
- [ ] Removed ClusterRoleBinding `dev-vault-auth-delegator`
- [ ] Removed Vault role `dev-db-role`
- [ ] Removed Vault policy `dev-db-policy`
- [ ] Preserved shared Kubernetes auth mount and configuration
- [ ] Preserved KV v2 mount and `kv/dev/db-credentials`
- [ ] Preserved Vault server, Raft data, TLS files and audit logging
- [ ] Preserved VSO controller and CRDs
- [ ] Preserved Dev namespace, application workloads and Helm releases
- [ ] Preserved PostgreSQL databases and users

## Option B – Complete Kubernetes and VSO cleanup

- [ ] Backed up required application and integration manifests
- [ ] Backed up required database data
- [ ] Removed VSO custom resources while the controller was running
- [ ] Uninstalled application Helm releases
- [ ] Inspected and removed obsolete application ConfigMaps
- [ ] Inspected and removed obsolete application Secrets
- [ ] Uninstalled Vault Secrets Operator
- [ ] Inspected remaining operator ConfigMaps and Secrets
- [ ] Removed VSO namespace if no longer needed
- [ ] Confirmed no required custom resources remained
- [ ] Removed six Vault CRDs if no longer required
- [ ] Removed application namespaces only if intended
- [ ] Inspected PVs and PVCs
- [ ] Verified remaining Kubernetes resources
- [ ] Kept external PostgreSQL VMs unless separately retired
- [ ] Kept standalone Vault server unless Option C is also performed

## Option C – Standalone Vault server removal

- [ ] Confirmed Vault server is being permanently retired
- [ ] Backed up required Vault data and configuration
- [ ] Preserved required TLS and audit information in backup
- [ ] Stopped Vault service
- [ ] Disabled Vault service
- [ ] Removed Vault package only if intended
- [ ] Reviewed remaining configuration and data directories
- [ ] Removed obsolete firewall rules
- [ ] Verified the VM no longer runs Vault

---

# 33. Important behavior and data-retention notes

| Resource | Dev-only reset (A) | Complete Kubernetes/VSO cleanup (B) | Vault server removal (C) |
|---|---|---|---|
| Dev Vault custom resources | Remove | Remove as part of integration cleanup | Not a substitute for Kubernetes cleanup |
| Dev destination Secret | Remove if present | Remove if obsolete | Not automatically affected |
| VSO controller | Preserve | Uninstall | Independent |
| VSO CRDs | Preserve | Remove if no longer required | Independent |
| Application Helm releases | Preserve | Remove if in scope | Independent |
| Application ConfigMaps/Secrets | Preserve unless specifically targeted | Remove if obsolete or namespace is deleted | Independent |
| `micro-app-dev` namespace | Preserve | Optional removal | Independent |
| Vault Kubernetes auth mount | Preserve | Not automatically removed | May be removed only as part of a deliberate Vault data/configuration retirement |
| Vault KV v2 mount and stored credentials | Preserve | Not automatically removed | May be lost if Vault storage is destroyed |
| Vault Raft data | Preserve | Preserve | Back up before any retirement or deletion |
| External PostgreSQL databases | Preserve | Not affected by Kubernetes cleanup | Not affected |
| Kubernetes PVs | Preserve | Inspect separately | Not affected |

---

## 34. Recommended execution path

For a Dev integration rebuild, use **Option A only**.

For a complete Kubernetes application and VSO reset, use **Option B**. If Dev VSO resources exist, remove them before uninstalling VSO.

Use **Option C only** when the separate Vault server VM itself is being retired.

**Final recommendation:** Keep the external PostgreSQL VMs and standalone Vault server independent of Kubernetes application cleanup unless there is a separate, explicit decision to retire them. This allows the Kubernetes environment to be rebuilt without unnecessarily losing database data, Vault secrets, TLS material or audit history.

---

**Document:** Kubernetes Environment Cleanup & HashiCorp Vault Removal  
**Platform:** Kubernetes, Helm, HashiCorp Vault, Vault Secrets Operator  
**Environment scope:** Development, Test, QA and shared application namespaces  
**Primary execution hosts:** `ks@master` and `ks@vault`
