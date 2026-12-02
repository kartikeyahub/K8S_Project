# Traefik Ingress Controller Removal and Cleanup — Kubernetes Dev Lab

## 1. Purpose

This runbook documents how to safely remove the Traefik Ingress Controller that was installed in this Kubernetes lab using Helm.

It covers two levels of cleanup:

1. **Remove Traefik from the cluster** — remove the Dev Ingress resources, the Traefik controller Helm release, its namespace, and optional Traefik CRDs after checking that nothing else uses them.
2. **Optional workstation and repository cleanup** — remove the development hostname entry, the locally trusted development CA, and local certificate/Helm files when they are no longer needed.

The commands are based on the observed lab configuration. Read the warnings and run the checks before deleting anything.

> **Destructive operation:** Once the Traefik release is removed, the Ingress endpoints `microapp.local:31080` and `microapp.local:31443` will stop working. Do not run this procedure on a shared or production cluster without checking every application that uses Traefik.

---

## 2. Lab environment and resource inventory

| Item | Observed value |
|---|---|
| Kubernetes version | `v1.36.6` |
| Helm version | `v4.3.0` |
| Traefik Helm release | `traefik` |
| Helm release namespace | `traefik` |
| Traefik chart version | `43.0.0` |
| Traefik application version | `v3.8.0` |
| Traefik IngressClass | `traefik` |
| Dev application namespace | `micro-app-dev` |
| HTTP NodePort | `31080` |
| HTTPS NodePort | `31443` |
| Frontend Service | `frontend-service:80` (currently NodePort `30080`) |
| Development hostname | `microapp.local` |
| Traefik Helm revision | `3` after the namespace and header-hardening upgrades |

### Traefik resources created for this implementation

| Resource | Name | Namespace |
|---|---|---|
| HTTP Ingress | `microapp-dev-ingress` | `micro-app-dev` |
| HTTPS Ingress | `microapp-dev-https-ingress` | `micro-app-dev` |
| Redirect Middleware | `https-redirect` | `micro-app-dev` |
| TLS Secret | `microapp-local-tls` | `micro-app-dev` |
| Helm release | `traefik` | `traefik` |
| IngressClass | `traefik` | Cluster-scoped |

The chart was upgraded with these additional values files:

```text
~/Micro_App_Doc/helm/traefik/values-ingress-status-fix.yaml
~/Micro_App_Doc/helm/traefik/values-header-hardening.yaml
```

The first added `traefik` to the Kubernetes Ingress provider's watched namespaces. The second set `global.aliasHeadersStrategy: delete`.

### What this runbook does NOT remove

The following resources are part of the application and must be preserved:

- Namespace `micro-app-dev`.
- `auth-service`, `user-service`, `item-service`, and `frontend-service` Deployments.
- Application Services, ConfigMaps, application Helm releases, and application images.
- The external PostgreSQL VMs and databases.
- HashiCorp Vault on `192.168.56.16`.
- Vault Secrets Operator, its CRDs, VaultConnection, VaultAuth, VaultStaticSecret, and `dev-db-secret`.
- Other Kubernetes namespaces such as `micro-app`, `micro-app-test`, and `micro-app-qa`.

**Do not delete the `micro-app-dev` namespace.** It contains the running application and Vault integration resources.

---

## 3. Understand the impact before removal

After the Traefik Ingress resources and controller are removed:

- `http://microapp.local:31080` will no longer be served by Traefik.
- `https://microapp.local:31443` will no longer be served by Traefik.
- The automatic HTTP-to-HTTPS redirect will no longer exist.
- The `microapp.local` browser hostname is no longer needed for this Traefik route.
- The application Deployments and backend ClusterIP Services remain running.

### Important: frontend NodePort `30080`

The existing `frontend-service` was observed as a NodePort Service exposing `80:30080/TCP`. This is independent of Traefik. Removing Traefik does **not** automatically remove or change this frontend NodePort.

If the frontend Service remains a NodePort, it may still be reachable directly at:

```text
http://192.168.56.12:30080/
```

The actual reachability depends on node/network firewall rules. This direct frontend access bypasses Traefik. Do not change the Service type in this removal runbook because the frontend is managed by its existing Helm release. If you also want to remove direct NodePort access, update the frontend Helm chart's Service configuration separately and validate it before upgrading that application release.

---

## 4. Pre-removal checks

Run all Kubernetes and Helm commands on **`ks@master` (`192.168.56.10`)**.

### 4.1 Confirm the current context

```bash
kubectl config current-context
kubectl get nodes -o wide
helm version
```

Make sure the current context is the intended lab cluster and all nodes are healthy enough for the maintenance operation.

### 4.2 Confirm the Traefik release

```bash
helm list -n traefik
helm status traefik -n traefik
helm get values traefik -n traefik --all -o yaml
```

Expected release details include:

```text
NAME     NAMESPACE  REVISION  STATUS   CHART
traefik  traefik    3         deployed traefik-43.0.0
```

The revision number can differ if the release has been upgraded again.

### 4.3 List all Ingress resources in the cluster

```bash
kubectl get ingress -A -o wide
kubectl get ingressclass
```

Check whether any Ingress other than these two uses `ingressClassName: traefik`:

- `micro-app-dev/microapp-dev-ingress`
- `micro-app-dev/microapp-dev-https-ingress`

If other applications use this IngressClass, they will also lose Traefik routing when the controller is removed. Stop and plan their migration or removal first.

### 4.4 List Middleware resources

```bash
kubectl get middleware.traefik.io -A
```

The known Middleware from this implementation is:

```text
micro-app-dev / https-redirect
```

If the command reports other Middleware resources, inspect them. Do not delete resources belonging to another application or another Traefik installation.

### 4.5 Check other Traefik custom resources and CRDs

```bash
kubectl get crd | grep 'traefik.io'
kubectl api-resources --api-group=traefik.io
```

The chart enables the Kubernetes CRD provider. Your known application configuration uses the `Middleware` custom resource. If other Traefik custom resources exist (for example, IngressRoute, TLSOption, TLSStore, or ServersTransport), inspect them before removing any CRD.

### 4.6 Check the TLS Secret

```bash
kubectl get secret microapp-local-tls -n micro-app-dev
```

This is the website TLS Secret created for Traefik. It is separate from the Vault CA Secret and the Dev database Secret.

---

## 5. Back up the Traefik Helm configuration

A backup makes it easier to reinstall Traefik later with the same settings.

```bash
BACKUP_DIR="$HOME/traefik-removal-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"

helm get values traefik -n traefik --all -o yaml \
  > "$BACKUP_DIR/traefik-values.yaml"

helm get manifest traefik -n traefik \
  > "$BACKUP_DIR/traefik-manifest.yaml"

kubectl get ingress -n micro-app-dev -o yaml \
  > "$BACKUP_DIR/micro-app-dev-ingresses.yaml"

kubectl get ingressclass traefik -o yaml \
  > "$BACKUP_DIR/traefik-ingressclass.yaml" 2>/dev/null || true

printf 'Backup saved to: %s\n' "$BACKUP_DIR"
```

Keep this backup in a secure location. Do not add private keys, database passwords, Vault tokens, or unseal keys to the backup or Git.

The local Helm override files are also useful for reinstalling:

```text
~/Micro_App_Doc/helm/traefik/values-ingress-status-fix.yaml
~/Micro_App_Doc/helm/traefik/values-header-hardening.yaml
```

---

## 6. Remove the Dev Ingress resources first

Remove the two Ingress objects before uninstalling the controller. This stops new requests from being routed through Traefik and avoids leaving Ingress objects pointing to a controller that no longer exists.

Run on `ks@master`:

```bash
kubectl delete ingress microapp-dev-ingress \
  -n micro-app-dev --ignore-not-found=true

kubectl delete ingress microapp-dev-https-ingress \
  -n micro-app-dev --ignore-not-found=true
```

Verify:

```bash
kubectl get ingress -n micro-app-dev
```

If there are no other Ingress resources in that namespace, the output should report that no resources were found.

### Remove the redirect Middleware

```bash
kubectl delete middleware.traefik.io https-redirect \
  -n micro-app-dev --ignore-not-found=true
```

Verify:

```bash
kubectl get middleware.traefik.io -n micro-app-dev
```

### Remove the website TLS Secret

After the HTTPS Ingress has been deleted, remove the Secret created specifically for this Traefik website:

```bash
kubectl delete secret microapp-local-tls \
  -n micro-app-dev --ignore-not-found=true
```

Verify:

```bash
kubectl get secret microapp-local-tls -n micro-app-dev
```

Expected: `NotFound`.

**Do not delete these secrets:** `vault-ca`, `dev-db-secret`, or any other Vault/application secret. They are unrelated to Traefik website TLS.

---

## 7. Uninstall the Traefik Helm release

First, perform a Helm dry run to review the uninstall operation:

```bash
helm uninstall traefik -n traefik --dry-run
```

If the release and namespace are correct, uninstall it:

```bash
helm uninstall traefik \
  --namespace traefik \
  --wait \
  --timeout 5m
```

Expected message:

```text
release "traefik" uninstalled
```

Helm removes the resources associated with the release and its release history by default. This includes the chart-managed Traefik controller resources. Helm does not normally delete CRDs from a chart's `crds/` directory; those require a separate, deliberate cleanup decision. See the Helm CRD guidance in the references below.

### Verify the Helm release is gone

```bash
helm list -n traefik --all
helm status traefik -n traefik
```

Expected: the release is no longer listed; `helm status` reports that the release is not found.

### Verify the controller and Service are gone

```bash
kubectl get deployments -n traefik
kubectl get pods -n traefik
kubectl get svc -n traefik
```

Expected: no Traefik Deployment, Pod, or Service remains in the namespace.

If resources remain, inspect their labels and ownership before deleting them. Do not blindly delete every resource in the namespace if it contains anything unrelated to Traefik.

---

## 8. Remove the Traefik IngressClass if it remains

The chart created the `traefik` IngressClass. It is a cluster-scoped resource. Check whether it remains after Helm uninstall:

```bash
kubectl get ingressclass traefik
```

If it returns `NotFound`, no action is required.

If it still exists, first confirm that no Ingress in any namespace references it:

```bash
kubectl get ingress -A -o yaml | grep -n -B4 -A4 'ingressClassName: traefik'
```

If the search returns no remaining Ingress using this class, and no other controller/application depends on it, delete it:

```bash
kubectl delete ingressclass traefik
```

If another application still uses this IngressClass, do **not** delete it until that application has been migrated or its Ingress has been removed.

---

## 9. Remove the dedicated Traefik namespace

The namespace was created separately with:

```bash
kubectl create namespace traefik
```

`helm uninstall` removes the release resources, but the namespace itself can remain because it was created separately.

Inspect the namespace before deleting it:

```bash
kubectl get all -n traefik
kubectl get configmaps,secrets,serviceaccounts,pvc -n traefik
kubectl get role,rolebinding -n traefik
```

Also inspect cluster-scoped resources associated with the release if any remain:

```bash
kubectl get clusterrole,clusterrolebinding | grep -i traefik
```

If the namespace contains no unrelated resources and you intend to remove the dedicated Traefik namespace completely:

```bash
kubectl delete namespace traefik
```

Verify:

```bash
kubectl get namespace traefik
```

Expected: `NotFound`.

Do not delete any cluster-wide Role or ClusterRoleBinding unless its ownership and use have been checked. Helm should remove chart-managed RBAC resources during uninstall.

---

## 10. Optional: Remove Traefik CRDs

### Important warning

CustomResourceDefinitions (CRDs) are cluster-scoped API definitions. Helm deliberately does not delete CRDs from a chart's `crds/` directory during uninstall because deleting a CRD also deletes **all custom resources of that type across every namespace**. This can affect other applications or another Traefik installation.

Therefore, CRD deletion is optional and should only be performed when:

- Traefik is completely removed from this cluster.
- No other controller or application uses Traefik CRDs.
- All Traefik custom resources have been inspected and removed or backed up.
- You understand that deleting a CRD deletes its custom resources cluster-wide.

### 10.1 List Traefik CRDs

```bash
kubectl get crd | grep 'traefik.io'
```

### 10.2 List the API resource types provided by those CRDs

```bash
kubectl api-resources --api-group=traefik.io -o name
```

### 10.3 Inspect custom resource instances

The following command lists namespaced Traefik custom resources for every resource type that supports listing:

```bash
while IFS= read -r resource; do
  [ -z "$resource" ] && continue
  echo "===== $resource ====="
  kubectl get "$resource" -A --ignore-not-found 2>&1 || true
done < <(kubectl api-resources --api-group=traefik.io --verbs=list -o name)
```

If any custom resource is still needed, do not delete its CRD.

### 10.4 Delete CRDs only after explicit review

First copy the exact CRD names from:

```bash
kubectl get crd | grep 'traefik.io'
```

Then delete only the reviewed Traefik CRDs by their exact names. For example, if the listed CRDs exist and there are no remaining users:

```bash
kubectl delete crd \
  middlewares.traefik.io \
  ingressroutes.traefik.io \
  ingressroutetcps.traefik.io \
  ingressrouteudps.traefik.io \
  tlsoptions.traefik.io \
  tlsstores.traefik.io \
  serverstransports.traefik.io \
  serverstransporttcps.traefik.io
```

**Do not run the example blindly.** Some CRDs may not exist in your cluster, and a different installation may have additional CRDs. Use the names returned by your own cluster and delete only those confirmed to belong exclusively to the removed Traefik installation.

Verify afterward:

```bash
kubectl get crd | grep 'traefik.io'
```

If no Traefik CRDs remain, the command returns no matching rows.

### Gateway API CRDs

Do not delete `gateway.networking.k8s.io` CRDs as part of this Traefik cleanup unless you separately confirm that Gateway API is not used by any other component. Gateway API CRDs are shared cluster APIs and are not the same as Traefik's `traefik.io` CRDs.

---

## 11. Optional: Clean up the Windows hostname and CA trust

Only do this if you no longer use `microapp.local` or the development CA for another local service.

### 11.1 Remove the Windows hosts-file entry

Open this file as Administrator:

```text
C:\Windows\System32\drivers\etc\hosts
```

Remove only the line added for this lab:

```text
192.168.56.12    microapp.local
```

Then run in Windows Command Prompt:

```cmd
ipconfig /flushdns
```

### 11.2 Remove the development CA from the Windows Current User trust store

The certificate imported for Chrome was the public certificate `MicroApp-Dev-Root-CA`.

Open Windows PowerShell and locate its thumbprint:

```powershell
Get-ChildItem Cert:\CurrentUser\Root |
  Where-Object { $_.Subject -eq "CN=MicroApp-Dev-Root-CA" } |
  Format-Table Subject, Thumbprint
```

Review the result carefully. Remove only the certificate whose subject and thumbprint match the CA created for this lab:

```powershell
Remove-Item "Cert:\CurrentUser\Root\<PASTE-EXACT-THUMBPRINT-HERE>"
```

Do not remove other root certificates.

If the CA was imported separately into Firefox's certificate manager, remove that same development CA from Firefox Settings → Privacy & Security → Certificates → View Certificates → Authorities.

### 11.3 Remove local certificate files (optional)

The certificate files are stored on the Kubernetes master under:

```text
~/tls-work/microapp-dev/
```

Contents include:

```text
microapp-dev-ca.crt
microapp-dev-ca.key
microapp.local.crt
microapp.local.csr
microapp.local.ext
microapp.local.key
```

The file `microapp-dev-ca.key` is the private CA key. If you may recreate this HTTPS lab, keep the CA key securely offline with restricted permissions. If you are permanently retiring the CA, follow your organization's secure key-destruction procedure. A normal `rm` removes the file from the directory but does not guarantee forensic erasure from SSDs, snapshots, or backups.

If you have decided that the files are no longer needed, remove the working directory:

```bash
rm -rf ~/tls-work/microapp-dev
```

Do not remove `~/vault-ca.crt`, `~/k8s-ca.crt`, or any Vault TLS files. They belong to other parts of your lab.

---

## 12. Optional: Remove local Traefik Helm files and repository entry

The following project files are local configuration files. They are not Kubernetes resources and are not automatically deleted by `helm uninstall`:

```text
~/Micro_App_Doc/helm/traefik/values-install.yaml
~/Micro_App_Doc/helm/traefik/values-ingress-status-fix.yaml
~/Micro_App_Doc/helm/traefik/values-header-hardening.yaml
```

Keep them if you may reinstall Traefik. If you are permanently removing the project configuration, archive or delete the directory only after saving any required documentation:

```bash
# Optional: archive the Traefik Helm values
cd ~/Micro_App_Doc/helm
 tar -czf traefik-helm-values-backup.tar.gz traefik/
```

To remove the local Helm repository registration (this does not uninstall Kubernetes resources):

```bash
helm repo remove traefik
helm repo list
```

Keep the repository if you plan to reinstall Traefik later.

---

## 13. Final verification checklist

Run on `ks@master`:

```bash
# Helm release should no longer be installed
helm list -A | grep -i traefik

# Traefik namespace should be absent if namespace cleanup was selected
kubectl get namespace traefik

# Traefik IngressClass should be absent if it was safe to remove
kubectl get ingressclass traefik

# Dev Ingress and Middleware should be absent
kubectl get ingress -n micro-app-dev
kubectl get middleware.traefik.io -n micro-app-dev

# Website TLS Secret should be absent
kubectl get secret microapp-local-tls -n micro-app-dev

# Traefik Service should be absent
kubectl get svc -A | grep -i traefik
```

`NotFound` or no matching rows are expected for resources that were selected for removal. If you intentionally retained CRDs, they may still appear in `kubectl get crd`.

### Confirm that the application is still running

```bash
kubectl get pods -n micro-app-dev -o wide
kubectl get deployments -n micro-app-dev
kubectl get svc -n micro-app-dev -o wide
```

The Auth, User, Item and frontend Deployments should remain available. Vault and VSO resources should also remain untouched:

```bash
kubectl get vaultconnection,vaultauth,vaultstaticsecret -n micro-app-dev
kubectl get pods -n vault-secrets-operator
```

If the frontend Service is still configured as NodePort, direct access through port `30080` may continue to work even after Traefik is removed. The hostname-based HTTP and HTTPS routes through ports `31080` and `31443` should no longer work.

---

## 14. What to do if Traefik must be installed again

Keep the following files if you want to recreate the same lab:

- Helm installation values.
- `values-ingress-status-fix.yaml`.
- `values-header-hardening.yaml`.
- Ingress and Middleware manifests.
- The website certificate and CA files, stored securely.

For a fresh installation, add both namespaces (`micro-app-dev` and `traefik`) to the Kubernetes Ingress provider watched namespace list from the beginning. This avoids repeating the `namespace is not within watched namespaces` issue found during the original implementation.

Do not reuse an old TLS private key or CA without first checking its validity and trust requirements. Recreate certificates if the previous CA was retired or compromised.

---

## 15. Summary

This runbook removes Traefik in a controlled order:

1. Confirm all Ingresses and Traefik custom resources that depend on the controller.
2. Back up the Helm values and rendered manifest.
3. Delete the Dev HTTP and HTTPS Ingress resources.
4. Delete the redirect Middleware and the website TLS Secret.
5. Uninstall the `traefik` Helm release.
6. Verify and remove the Traefik IngressClass if it remains and is unused.
7. Remove the dedicated `traefik` namespace if it is empty and dedicated to this controller.
8. Optionally remove Traefik CRDs after confirming that no custom resources or other controllers depend on them.
9. Optionally clean up the Windows hostname, CA trust, local certificate files and Helm repository entry.
10. Verify that the application, Vault and VSO remain intact.

**The key safety rule is to remove only Traefik-related resources. Do not delete the `micro-app-dev` namespace, application Helm releases, PostgreSQL resources, Vault, or Vault Secrets Operator as part of this procedure.**

---

## 16. Official references

- Traefik Helm chart: https://github.com/traefik/traefik-helm-chart
- Traefik Helm chart release `43.0.0`: https://github.com/traefik/traefik-helm-chart/releases/tag/v43.0.0
- Traefik Kubernetes CRD provider: https://doc.traefik.io/traefik/providers/kubernetes-crd/
- Helm uninstall command: https://helm.sh/docs/helm/helm_uninstall/
- Helm CRD lifecycle and limitations: https://helm.sh/docs/topics/charts/#custom-resource-definitions-crds

**End of Traefik Ingress Controller removal and cleanup runbook.**
