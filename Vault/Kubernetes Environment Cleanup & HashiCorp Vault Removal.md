# Kubernetes Environment Cleanup & HashiCorp Vault Removal Guide

## 1. Overview

This document explains how to safely remove the Kubernetes microservices environment and HashiCorp Vault integration.

The cleanup covers:

- Kubernetes microservices deployments
- Frontend, Auth, User and Item services
- Helm releases
- External PostgreSQL Helm configuration
- Kubernetes ConfigMaps
- Kubernetes Secrets
- Vault Secrets Operator
- Vault CustomResourceDefinitions (CRDs)
- Vault-related Kubernetes resources
- Kubernetes namespaces
- Optional HashiCorp Vault server removal from its VM

**Important:** This guide separates Kubernetes application cleanup, Vault Secrets Operator removal, and standalone HashiCorp Vault server removal.

Removing the operator does not automatically uninstall the Vault server running on a separate VM.

---

# PART 1: Kubernetes Environment Cleanup

## 2. Identify Existing Namespaces

Before starting cleanup, identify all project namespaces.

```bash
kubectl get namespaces
```

Expected project namespaces:

```text
micro-app
micro-app-dev
micro-app-test
micro-app-qa
vault-secrets-operator
```

## 3. Identify Helm Releases

List all Helm releases:

```bash
helm list -A
```

Check releases in the development namespace:

```bash
helm list -n micro-app-dev
```

Check releases in the test namespace:

```bash
helm list -n micro-app-test
```

Check releases in the QA namespace:

```bash
helm list -n micro-app-qa
```

## 4. Remove Microservices Using Helm

Remove the application releases using their actual Helm release names.

Example for development:

```bash
helm uninstall frontend -n micro-app-dev
helm uninstall auth-service -n micro-app-dev
helm uninstall user-service -n micro-app-dev
helm uninstall item-service -n micro-app-dev
```

Remove the external PostgreSQL configuration release:

```bash
helm uninstall external-postgres -n micro-app-dev
```

Repeat for test and QA only if the corresponding releases exist.

Example:

```bash
helm uninstall frontend -n micro-app-test
helm uninstall auth-service -n micro-app-test
helm uninstall user-service -n micro-app-test
helm uninstall item-service -n micro-app-test
helm uninstall external-postgres -n micro-app-test
```

For QA:

```bash
helm uninstall frontend -n micro-app-qa
helm uninstall auth-service -n micro-app-qa
helm uninstall user-service -n micro-app-qa
helm uninstall item-service -n micro-app-qa
helm uninstall external-postgres -n micro-app-qa
```

**Note:** Use the exact release names shown by `helm list -n <namespace>`. If a release does not exist, Helm will report that it cannot be found. Do not treat this as a problem.

## 5. Verify Helm Release Removal

```bash
helm list -A
```

No application Helm releases should remain in the namespaces being cleaned.

---

# PART 2: Kubernetes ConfigMap Removal

## 6. Identify ConfigMaps

List ConfigMaps in development:

```bash
kubectl get configmaps -n micro-app-dev
```

Test:

```bash
kubectl get configmaps -n micro-app-test
```

QA:

```bash
kubectl get configmaps -n micro-app-qa
```

Example ConfigMaps from the external PostgreSQL Helm chart:

```text
external-postgres-auth
external-postgres-user
external-postgres-item
```

These ConfigMaps contain application database connection configuration.

## 7. Remove Application ConfigMaps

If Helm uninstall has already completed and these ConfigMaps are no longer required:

Development:

```bash
kubectl delete configmap external-postgres-auth -n micro-app-dev
kubectl delete configmap external-postgres-user -n micro-app-dev
kubectl delete configmap external-postgres-item -n micro-app-dev
```

Test:

```bash
kubectl delete configmap external-postgres-auth -n micro-app-test
kubectl delete configmap external-postgres-user -n micro-app-test
kubectl delete configmap external-postgres-item -n micro-app-test
```

QA:

```bash
kubectl delete configmap external-postgres-auth -n micro-app-qa
kubectl delete configmap external-postgres-user -n micro-app-qa
kubectl delete configmap external-postgres-item -n micro-app-qa
```

Check remaining ConfigMaps:

```bash
kubectl get configmaps -A
```

**Important:** Do not blindly delete system ConfigMaps such as `kube-root-ca.crt`.

---

# PART 3: Kubernetes Secret Removal

## 8. Identify Existing Secrets

List Secrets in each namespace:

```bash
kubectl get secrets -n micro-app-dev
kubectl get secrets -n micro-app-test
kubectl get secrets -n micro-app-qa
kubectl get secrets -n micro-app
```

Example database Secrets created for the application:

```text
dev-db-secret
test-db-secret
qa-db-secret
```

Other possible Secrets include:

- Vault authentication tokens
- Vault-related Kubernetes authentication Secrets
- Application credentials
- TLS certificates
- Docker registry credentials

## 9. Remove Application Database Secrets

Development:

```bash
kubectl delete secret dev-db-secret -n micro-app-dev
```

Test:

```bash
kubectl delete secret test-db-secret -n micro-app-test
```

QA:

```bash
kubectl delete secret qa-db-secret -n micro-app-qa
```

Check remaining Secrets:

```bash
kubectl get secrets -A
```

**Security note:** Do not delete Secrets indiscriminately. Preserve system-managed Secrets, required TLS certificates, and credentials that are still in use.

Deleting a Kubernetes Secret does not change the password of its corresponding PostgreSQL database user.

---

# PART 4: HashiCorp Vault Secrets Operator Removal

## 10. Identify Vault Secrets Operator

Check the operator pod:

```bash
kubectl get pods -A | grep vault
```

Check Helm releases:

```bash
helm list -A | grep vault
```

Our installation:

```text
NAME                    NAMESPACE               CHART
vault-secrets-operator  vault-secrets-operator  vault-secrets-operator-1.6.0
```

Operator pod:

```text
vault-secrets-operator-controller-manager
```

## 11. Uninstall Vault Secrets Operator Using Helm

Execute:

```bash
helm uninstall vault-secrets-operator -n vault-secrets-operator
```

Verify:

```bash
helm list -A | grep vault
```

Check operator pods:

```bash
kubectl get pods -n vault-secrets-operator
```

The controller-manager pod should no longer exist.

## 12. Remove Vault Operator ConfigMaps and Secrets

First, inspect the operator namespace:

```bash
kubectl get configmaps -n vault-secrets-operator
kubectl get secrets -n vault-secrets-operator
```

Inspect Vault-related resources across all namespaces:

```bash
kubectl get configmaps -A | grep -i vault
kubectl get secrets -A | grep -i vault
```

If any operator-specific ConfigMaps or Secrets remain, identify their ownership and remove only those that belong to this installation.

Example:

```bash
kubectl delete configmap <CONFIGMAP_NAME> -n vault-secrets-operator
```

```bash
kubectl delete secret <SECRET_NAME> -n vault-secrets-operator
```

Do not delete unrelated application credentials, TLS certificates, or Secrets needed by another workload.

## 13. Remove Vault Secrets Operator Namespace

After checking that no required resources remain:

```bash
kubectl delete namespace vault-secrets-operator
```

Verify:

```bash
kubectl get namespaces
```

---

# PART 5: Remove Vault CustomResourceDefinitions

## 14. Identify Vault CRDs

Vault Secrets Operator installs custom resource definitions into the Kubernetes API.

Check:

```bash
kubectl get crds | grep vault
```

Our installation contained these six CRDs:

```text
vaultauthglobals.secrets.hashicorp.com
vaultauths.secrets.hashicorp.com
vaultconnections.secrets.hashicorp.com
vaultdynamicsecrets.secrets.hashicorp.com
vaultpkisecrets.secrets.hashicorp.com
vaultstaticsecrets.secrets.hashicorp.com
```

## 15. Check Existing Vault Custom Resources

Before removing CRDs, check whether any custom resources still exist:

```bash
kubectl get vaultauthglobals -A
kubectl get vaultauths -A
kubectl get vaultconnections -A
kubectl get vaultdynamicsecrets -A
kubectl get vaultpkisecrets -A
kubectl get vaultstaticsecrets -A
```

Back up any configurations you may need later.

## 16. Delete Vault CRDs

**Warning:** Deleting a CRD removes its associated custom resources from Kubernetes. Do this only if you intend to completely remove the Vault Secrets Operator integration.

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

Expected result: no Vault-related CRDs should remain.

---

# PART 6: Remove Kubernetes Application Namespaces

## 17. Option A: Selective Resource Removal

If you want to retain your namespaces, selectively remove the application resources, ConfigMaps, Secrets, and other resources that you no longer need.

For example:

```bash
kubectl get all -n micro-app-dev
kubectl get configmaps,secrets -n micro-app-dev
```

Repeat for test and QA.

## 18. Option B: Complete Namespace Removal

If you want a completely clean environment, deleting the project namespaces is simpler.

**Warning:** Namespace deletion removes all namespaced resources, including Deployments, Services, Pods, ConfigMaps, Secrets, PVCs and custom resources in those namespaces.

First verify that no database or persistent application data needs to be retained.

Then:

```bash
kubectl delete namespace micro-app-dev
kubectl delete namespace micro-app-test
kubectl delete namespace micro-app-qa
```

If you also want to remove the main application namespace:

```bash
kubectl delete namespace micro-app
```

Verify:

```bash
kubectl get namespaces
```

**Important:** Namespace deletion does not guarantee removal of PersistentVolumes, because PVs are cluster-scoped. Inspect them separately.

---

# PART 7: Optional PostgreSQL Kubernetes Cleanup

## 19. Check PostgreSQL StatefulSet

Our project previously used a PostgreSQL StatefulSet in the `micro-app` namespace.

Check:

```bash
kubectl get statefulsets -A
```

Check PostgreSQL pods:

```bash
kubectl get pods -A | grep postgres
```

Check PersistentVolumeClaims:

```bash
kubectl get pvc -A
```

Check PersistentVolumes:

```bash
kubectl get pv
```

If you intend to remove the Kubernetes PostgreSQL deployment, first back up the database.

Then remove its Helm release if it was installed through Helm:

```bash
helm list -n micro-app
```

```bash
helm uninstall <POSTGRES_RELEASE_NAME> -n micro-app
```

If it was created using raw Kubernetes manifests, remove it using the corresponding manifests or resources.

**Important:** Deleting a PVC or PV can result in permanent database data loss depending on the storage configuration and reclaim policy.

Our previously configured `postgres-pv` used the `Retain` reclaim policy. Verify the PV state and data directory before removing anything.

---

# PART 8: Optional HashiCorp Vault Server Removal

## 20. Understand Vault Server vs Vault Operator

Our architecture separates Vault into two components:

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
    +--------------------------+
                               |
                               v
                     HashiCorp Vault VM
                               |
                               |-- Vault Service
                               |-- Vault Configuration
                               |-- Storage Backend
                               |-- Policies
                               |-- Secret Engines
                               +-- Stored Secrets
```

Removing Vault Secrets Operator does not uninstall Vault from its separate VM.

Only perform the following steps if you want to remove the standalone Vault server too.

## 21. Check Vault Service

Log in to the Vault VM:

```bash
ssh ks@<VAULT_VM_IP>
```

Check service status:

```bash
sudo systemctl status vault
```

Check Vault version:

```bash
vault version
```

## 22. Stop and Disable Vault

```bash
sudo systemctl stop vault
sudo systemctl disable vault
```

Verify:

```bash
sudo systemctl status vault
```

## 23. Identify Vault Configuration and Data

Inspect the service configuration:

```bash
sudo systemctl cat vault
```

Check the Vault configuration directory:

```bash
sudo ls -la /etc/vault.d/
```

Inspect the storage configuration before removing anything:

```bash
sudo grep -nE 'storage|path|file_path' /etc/vault.d/*.hcl
```

Check possible Vault data directories:

```bash
sudo ls -la /opt/vault/
```

The actual data directory depends on your configured storage backend.

**Important:** Do not delete Vault data directories unless you have confirmed that you no longer need the secrets, encryption keys, policies, or other Vault data.

## 24. Optional: Uninstall Vault Package

Only after taking the necessary backups and confirming that Vault is no longer required:

```bash
sudo apt remove vault
```

To remove the package and its package-managed configuration:

```bash
sudo apt purge vault
```

The purge operation does not necessarily remove custom Vault data directories or manually created configuration files.

Inspect and remove those separately only when appropriate.

## 25. Optional: Remove Vault Firewall Rules

If the Vault VM is permanently retired, inspect its firewall rules:

```bash
sudo ufw status numbered
```

Our previous configuration included access to TCP port 8200 from these Kubernetes nodes:

```text
192.168.56.10
192.168.56.11
192.168.56.12
192.168.56.13
```

If these rules are no longer needed, remove the corresponding rules using their current numbered entries:

```bash
sudo ufw delete <RULE_NUMBER>
```

Verify:

```bash
sudo ufw status
```

---

# PART 9: Final Environment Verification

## 26. Verify Kubernetes Resources

Check namespaces:

```bash
kubectl get namespaces
```

Check all workloads:

```bash
kubectl get pods -A
kubectl get deployments -A
kubectl get statefulsets -A
kubectl get services -A
```

Check ConfigMaps and Secrets:

```bash
kubectl get configmaps -A
kubectl get secrets -A
```

Check Helm releases:

```bash
helm list -A
```

Check Vault CRDs:

```bash
kubectl get crds | grep vault
```

Check persistent storage:

```bash
kubectl get pv
kubectl get pvc -A
```

## 27. Final Cleanup Checklist

### Kubernetes application environment

- [ ] Frontend Helm release removed
- [ ] Auth Service Helm release removed
- [ ] User Service Helm release removed
- [ ] Item Service Helm release removed
- [ ] External PostgreSQL Helm release removed
- [ ] Application ConfigMaps removed if no longer needed
- [ ] Application Secrets removed if no longer needed
- [ ] Development namespace removed if intended
- [ ] Test namespace removed if intended
- [ ] QA namespace removed if intended
- [ ] Main micro-app namespace removed if intended

### HashiCorp Vault integration

- [ ] Vault Secrets Operator Helm release removed
- [ ] Vault controller-manager pod removed
- [ ] Operator ConfigMaps inspected and cleaned
- [ ] Operator-specific Kubernetes Secrets inspected and cleaned
- [ ] Vault-related custom resources inspected
- [ ] Six Vault CRDs removed if no longer required
- [ ] Vault operator namespace removed
- [ ] Vault-related Kubernetes resources verified

### Standalone Vault server (optional)

- [ ] Vault server configuration backed up if needed
- [ ] Vault data backed up if needed
- [ ] Vault systemd service stopped
- [ ] Vault systemd service disabled
- [ ] Vault package removed if required
- [ ] Vault firewall rules removed if required
- [ ] Vault data directories removed only after backup and confirmation

---

# PART 10: Important Notes

## 28. What Is Not Automatically Deleted?

| Resource | Effect of operator/Helm removal |
|---|---|
| Existing Kubernetes Secrets | Not necessarily deleted |
| Existing application ConfigMaps | Not necessarily deleted |
| Vault CRDs | May remain after Helm uninstall |
| Vault custom resources | May remain until explicitly removed or CRDs are deleted |
| PostgreSQL databases on external VM | Not affected |
| PostgreSQL users and passwords | Not affected |
| Standalone Vault server | Not affected |
| Vault stored secrets | Not affected |
| PersistentVolumes | May remain after namespace deletion |

## 29. Recommended Cleanup Order

Follow this sequence when performing a complete environment reset:

```text
1. Identify Helm releases
          |
          v
2. Uninstall application Helm releases
          |
          v
3. Remove remaining application ConfigMaps
          |
          v
4. Remove remaining application Secrets
          |
          v
5. Uninstall Vault Secrets Operator
          |
          v
6. Inspect remaining Vault ConfigMaps and Secrets
          |
          v
7. Inspect Vault custom resources
          |
          v
8. Remove Vault CRDs if no longer required
          |
          v
9. Remove project namespaces if intended
          |
          v
10. Inspect PVs and PVCs
          |
          v
11. Verify all Kubernetes resources
          |
          v
12. Optionally uninstall standalone Vault server
```

**Final recommendation:** Keep the external PostgreSQL VMs and standalone Vault server separate from Kubernetes cleanup. This allows you to rebuild your Kubernetes application environment without unnecessarily losing database data or Vault secrets.

---

**Document purpose:** Kubernetes Microservices Environment Reset and HashiCorp Vault Removal

**Platform:** Kubernetes, Helm, HashiCorp Vault, Vault Secrets Operator

**Scope:** Development, Test, QA and shared application namespaces
