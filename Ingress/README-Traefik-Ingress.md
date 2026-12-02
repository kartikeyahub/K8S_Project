# Traefik Ingress Implementation for the Microservices Lab

## 1. Introduction

This document describes the Traefik Ingress implementation in the `Micro_App_Doc` Kubernetes lab. It is written for someone who is new to Traefik and wants to understand both **what each component does** and **how the working lab was configured**.

The implementation uses:

- Kubernetes `v1.36.6`.
- Helm `v4.3.0`.
- Traefik Helm chart `43.0.0`.
- Traefik Proxy `v3.8.0`.
- Kubernetes namespace `traefik` for the controller.
- Kubernetes namespace `micro-app-dev` for the application and Ingress resources.
- `microapp.local` as the development hostname.
- HTTP NodePort `31080` and HTTPS NodePort `31443`.
- A private development CA and a TLS certificate for `microapp.local`.

**Last validated in the lab:** 2 December 2026.

> This README records the working development-lab configuration. It is not a production deployment blueprint. The certificate is issued by a private development CA, the controller is a single-replica Deployment, and the NodePorts are intended for this VirtualBox lab.

---

## 2. What is Traefik?

Traefik is an **Ingress Controller and reverse proxy**. In Kubernetes, it receives incoming HTTP/HTTPS requests and forwards them to the correct Kubernetes Service based on routing rules.

Think of Traefik as the **front door** to the applications in the cluster.

Without an Ingress Controller, you may expose every application separately using NodePorts or LoadBalancers. With Traefik, you can expose one common entry point and route requests to the right application using a hostname and URL path.

### 2.1 Important Traefik terms

| Term | Simple explanation | Used in this lab |
|---|---|---|
| Ingress Controller | A controller that watches Kubernetes Ingress resources and implements their routing rules. | Traefik Deployment in namespace `traefik`. |
| Ingress | A Kubernetes object describing which host/path should reach which Service. | `microapp-dev-ingress` and `microapp-dev-https-ingress`. |
| IngressClass | Identifies which Ingress Controller should process an Ingress. | `traefik` (the default IngressClass). |
| EntryPoint | A port/listener on which Traefik accepts incoming traffic. | `web` for HTTP and `websecure` for HTTPS. |
| Router | The rule Traefik uses to match a request, such as hostname and path. | Host rule `microapp.local`. |
| Middleware | An operation applied to a request before it reaches the backend. | `https-redirect`, which redirects HTTP to HTTPS. |
| Service (Traefik concept) | The backend destination to which Traefik forwards a matched request. | Kubernetes Service `frontend-service:80`. |
| Kubernetes Service | A stable network endpoint for a group of Pods. | `frontend-service`, `auth-service`, `user-service`, `item-service`. |
| NodePort | A Kubernetes Service type that exposes a port on cluster nodes. | Traefik HTTP `31080`; HTTPS `31443`. |
| TLS termination | Traefik presents the HTTPS certificate to the browser and decrypts the client connection. | TLS ends at Traefik; Traefik forwards to frontend NGINX over HTTP. |

### 2.2 How a request is processed

1. The browser resolves `microapp.local` to the configured VirtualBox worker-node IP.
2. The request reaches the Traefik Kubernetes Service through NodePort `31080` (HTTP) or `31443` (HTTPS).
3. Traefik receives the request on its `web` or `websecure` EntryPoint.
4. Traefik evaluates the Ingress router rule. In this lab, the hostname is `microapp.local` and the path prefix is `/`.
5. For HTTP, the `https-redirect` Middleware returns a permanent redirect to the HTTPS URL.
6. For HTTPS, Traefik selects the TLS certificate stored in Kubernetes Secret `microapp-local-tls`.
7. Traefik forwards the request to `frontend-service` on Service port `80`.
8. NGINX serves the frontend HTML/CSS/JavaScript and reverse-proxies `/api/...` requests to the Auth, User, or Item microservice.

### 2.3 Traefik versus NGINX in this project

There are two different proxying layers in this lab:

- **Traefik** is the Kubernetes Ingress Controller. It accepts traffic from outside the cluster and forwards it to `frontend-service`.
- **NGINX inside the frontend Pod** serves the website and forwards API requests to the backend microservices.

They do different jobs. Do not confuse the frontend NGINX container with the Traefik Ingress Controller.

---

## 3. Lab architecture and network details

### 3.1 Relevant VirtualBox lab addresses

| Machine | Address | Purpose |
|---|---:|---|
| Kubernetes master | `192.168.56.10` | Runs `kubectl` and manages the cluster. |
| worker1 | `192.168.56.11` | Kubernetes worker. |
| worker2 | `192.168.56.12` | Worker IP used by the Windows hosts-file entry and the tested NodePort requests. |
| worker3 | `192.168.56.13` | Kubernetes worker. |

The Traefik Pod has moved between worker nodes during Helm rollouts. The NodePort Service is the stable access point; do not rely on a fixed Traefik Pod IP.

### 3.2 Kubernetes namespaces and software

| Item | Value |
|---|---|
| Kubernetes version | `v1.36.6` |
| Helm version | `v4.3.0` |
| Traefik namespace | `traefik` |
| Application namespace | `micro-app-dev` |
| Helm release | `traefik` |
| Helm chart | `traefik/traefik` version `43.0.0` |
| Traefik application version | `v3.8.0` |
| IngressClass | `traefik` (default) |
| Hostname | `microapp.local` |
| Traefik HTTP NodePort | `31080` |
| Traefik HTTPS NodePort | `31443` |
| Existing frontend NodePort | `30080` (kept from the existing application Service) |

### 3.3 Existing application Services

The Ingress routes to the frontend Service. The frontend NGINX then routes API traffic internally.

| Kubernetes Service | Namespace | Service port | Type observed |
|---|---|---:|---|
| `frontend-service` | `micro-app-dev` | `80` | NodePort (`30080`) |
| `auth-service` | `micro-app-dev` | `8080` | ClusterIP |
| `user-service` | `micro-app-dev` | `8081` | ClusterIP |
| `item-service` | `micro-app-dev` | `8082` | ClusterIP |

The Ingress backend uses `frontend-service:80`, not a Pod IP and not the frontend NodePort `30080`.

### 3.4 Request-flow diagram

```text
Windows browser
     |
     |  microapp.local resolves to 192.168.56.12
     |
     +---- HTTP :31080 ------------------------------+
     |                                               |
     +---- HTTPS :31443 -----------------------------+
                                                     v
                                      Traefik NodePort Service
                                      Namespace: traefik
                                      HTTP -> web EntryPoint
                                      HTTPS -> websecure EntryPoint
                                                     |
                                      IngressClass: traefik
                                      Host: microapp.local
                                      Path: /
                                                     |
                                +--------------------+------------------+
                                |                                       |
                          HTTP request                            HTTPS request
                                |                                       |
                       https-redirect Middleware              TLS Secret:
                       308 Permanent Redirect                 microapp-local-tls
                                |                                       |
                                +--------------------+------------------+
                                                     |
                                                     v
                                frontend-service (micro-app-dev:80)
                                                     |
                                                     v
                                          NGINX frontend Pod
                                           /             \
                                  static HTML/CSS/JS    /api/*
                                                           |
                             +-----------------------------+--------------------+
                             |                             |                    |
                       /api/auth/*                   /api/users            /api/items
                             |                             |                    |
                       auth-service                 user-service          item-service
                         :8080                         :8081                  :8082
                             |                             |                    |
                             +-----------------------------+--------------------+
                                                           |
                                                   Dev PostgreSQL
```

---

## 4. Why this lab does not need four separate Ingress rules

The frontend JavaScript uses these same-origin API URLs:

| Browser request | NGINX upstream request |
|---|---|
| `/api/auth/register` | `http://auth-service:8080/auth/register` |
| `/api/auth/login` | `http://auth-service:8080/auth/login` |
| `/api/users` | `http://user-service:8081/users` |
| `/api/items` | `http://item-service:8082/items` |

The existing NGINX configuration contains these proxy rules:

```nginx
location /api/auth/ {
    proxy_pass http://auth-service:8080/auth/;
}

location = /api/users {
    proxy_pass http://user-service:8081/users;
}

location /api/users/ {
    proxy_pass http://user-service:8081/users/;
}

location = /api/items {
    proxy_pass http://item-service:8082/items;
}

location /api/items/ {
    proxy_pass http://item-service:8082/items/;
}
```

Therefore, the correct Ingress design for the current application is:

```text
Traefik -> frontend-service:80 -> NGINX -> Auth/User/Item Services
```

Do **not** add separate Ingress paths for Auth, User and Item unless you deliberately change the frontend architecture and its API URLs. Keeping the current design also means the browser uses one hostname and one origin.

To inspect the NGINX configuration in the lab:

```bash
kubectl exec -n micro-app-dev deployment/frontend-service -- \
  nginx -T 2>&1 | grep -nE 'server {|location|proxy_pass|listen|root '
```

---

## 5. Directory layout used in the project

The relevant files are kept separate from the application Helm charts:

```text
~/Micro_App_Doc/
├── helm/
│   └── traefik/
│       ├── values-ingress-status-fix.yaml
│       └── values-header-hardening.yaml
│
├── kubernetes/
│   └── ingress/
│       └── dev/
│           ├── 01-frontend-ingress.yaml
│           ├── 02-frontend-https-ingress.yaml
│           └── 03-http-to-https-middleware.yaml
│
└── ... existing application directories ...

~/tls-work/microapp-dev/
├── microapp-dev-ca.crt
├── microapp-dev-ca.key
├── microapp.local.crt
├── microapp.local.key
├── microapp.local.csr
└── microapp.local.ext
```

The TLS working directory is outside the Git project. Keep it that way or ensure that all private keys are excluded from Git.

---

## 6. Stage 1 — Understand and install Traefik

> **Important for this existing lab:** Traefik is already installed. Do not reinstall it. This section explains the original installation and gives a reproducible minimal baseline for a separate clean lab. The current lab's actual corrective Helm upgrades are in Stage 2.

### 6.1 Add the official Helm repository

Run on `ks@master`:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm search repo traefik/traefik --versions | head
```

### 6.2 Understand the NodePort settings

The Traefik chart uses the `service.spec.type` value to select the Kubernetes Service type. The `ports.web.nodePort` and `ports.websecure.nodePort` values set the externally reachable NodePorts.

A minimal values file that reproduces the important network and provider settings in this lab is shown below. It is a **clean-install example**, not a replacement for the unknown original full values file used during the first installation.

Create it only when building a separate new lab:

```bash
mkdir -p ~/Micro_App_Doc/helm/traefik
cd ~/Micro_App_Doc/helm/traefik
nano values-lab-baseline.yaml
```

Example baseline:

```yaml
service:
  enabled: true
  spec:
    type: NodePort

ports:
  traefik:
    expose:
      default: false
  web:
    enabled: true
    expose:
      default: true
    exposedPort: 80
    nodePort: 31080
  websecure:
    enabled: true
    expose:
      default: true
    exposedPort: 443
    nodePort: 31443

ingressClass:
  enabled: true
  isDefaultClass: true
  name: traefik

providers:
  kubernetesIngress:
    enabled: true
    ingressClass: traefik
    namespaces:
      - micro-app-dev
      - traefik
    publishedService:
      enabled: true

global:
  aliasHeadersStrategy: delete
```

### 6.3 Clean-lab installation command

Only use this on a new lab where the `traefik` release does not already exist:

```bash
kubectl create namespace traefik --dry-run=client -o yaml | kubectl apply -f -

helm upgrade --install traefik traefik/traefik \
  --version 43.0.0 \
  --namespace traefik \
  --create-namespace \
  -f values-lab-baseline.yaml \
  --wait \
  --timeout 5m
```

### 6.4 What was actually installed in this lab

The observed installation is:

```text
Helm release:  traefik
Namespace:     traefik
Chart:         traefik-43.0.0
App version:   v3.8.0
Service type:  NodePort
HTTP:          80:31080/TCP
HTTPS:         443:31443/TCP
IngressClass:  traefik (default)
```

Check it:

```bash
helm list -n traefik
helm status traefik -n traefik
kubectl get pods -n traefik -o wide
kubectl get svc -n traefik -o wide
kubectl get ingressclass
```

Expected Service port mapping:

```text
traefik   NodePort   ...   80:31080/TCP,443:31443/TCP
```

---

## 7. Stage 2 — Correct the Ingress provider watched namespaces

### 7.1 Why this change was needed

The initial Helm values restricted the Kubernetes Ingress provider to:

```yaml
providers:
  kubernetesIngress:
    namespaces:
      - micro-app-dev
```

The chart also had `publishedService.enabled: true`. This makes Traefik read the Service in its own release namespace (`traefik/traefik`) to populate Ingress status. The provider was not watching the `traefik` namespace, so logs showed:

```text
cannot get service traefik/traefik:
namespace is not within watched namespaces
```

This error affected status publication. It did not stop the tested request from reaching the frontend, but it needed to be corrected.

### 7.2 Create the exact override file

Run on `ks@master`:

```bash
cd ~/Micro_App_Doc/helm/traefik
nano values-ingress-status-fix.yaml
```

Contents:

```yaml
providers:
  kubernetesIngress:
    namespaces:
      - micro-app-dev
      - traefik
```

### 7.3 Upgrade the existing release without discarding its other values

```bash
helm upgrade traefik traefik/traefik \
  --version 43.0.0 \
  --namespace traefik \
  --reuse-values \
  -f values-ingress-status-fix.yaml \
  --wait \
  --timeout 5m
```

This was the lab's **Helm revision 2**.

### 7.4 Validate

```bash
kubectl rollout status deployment/traefik -n traefik
kubectl get pods -n traefik -o wide
kubectl get ingress -n micro-app-dev

kubectl logs deployment/traefik -n traefik --since=5m \
  | grep -i "namespace is not within watched namespaces"
```

The last command should return no matching line after the fix has taken effect.

---

## 8. Stage 3 — Apply Traefik header-alias security hardening

### 8.1 Understand the warning

Traefik warned that `aliasHeadersStrategy` was not configured. Some backend technologies normalize different HTTP header names into the same variable. For example, a backend may treat `X-Auth-User`, `X_Auth_User`, and `X.Auth.User` as aliases. A client could exploit this if a proxy or middleware manages one form but the backend accepts another.

The Traefik v3.8 options are:

- `keep`: forward alias-style header names unchanged (default).
- `delete`: silently remove request headers whose names contain characters other than letters, digits, or hyphens.
- `reject`: return HTTP 400 if such a header is present.

This lab uses `delete`.

**Compatibility note:** `delete` applies to all request headers, not only spoofed headers. It also removes legitimate custom headers with underscores, dots, or other non-alphanumeric/non-hyphen characters. Do not use such custom header names in the application unless you intentionally change this policy.

### 8.2 Create the exact override file

```bash
cd ~/Micro_App_Doc/helm/traefik
nano values-header-hardening.yaml
```

Contents:

```yaml
global:
  aliasHeadersStrategy: delete
```

### 8.3 Upgrade the existing release

```bash
helm upgrade traefik traefik/traefik \
  --version 43.0.0 \
  --namespace traefik \
  --reuse-values \
  -f values-header-hardening.yaml \
  --wait \
  --timeout 5m
```

This was the lab's **Helm revision 3**. `--reuse-values` preserved the namespace correction from revision 2.

### 8.4 Validate the effective value and controller

```bash
helm get values traefik -n traefik --all -o yaml \
  | grep -n -A3 -B2 aliasHeadersStrategy

kubectl rollout status deployment/traefik -n traefik
kubectl get pods -n traefik -o wide

kubectl logs deployment/traefik -n traefik --since=5m \
  | grep -i aliasHeadersStrategy
```

The effective value should show:

```yaml
global:
  aliasHeadersStrategy: delete
```

The last command should not show an unconfigured `aliasHeadersStrategy` warning for the recent startup logs.

---

## 9. Stage 4 — Create the HTTP Ingress

The HTTP Ingress matches the hostname `microapp.local` and forwards `/` to `frontend-service` port `80`.

Create the directory and file:

```bash
cd ~/Micro_App_Doc/kubernetes
mkdir -p ingress/dev
nano ingress/dev/01-frontend-ingress.yaml
```

The final file, including the HTTP-to-HTTPS Middleware annotation added later, is:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: microapp-dev-ingress
  namespace: micro-app-dev
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
    traefik.ingress.kubernetes.io/router.middlewares: micro-app-dev-https-redirect@kubernetescrd
spec:
  ingressClassName: traefik
  rules:
    - host: microapp.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

Validate and apply:

```bash
kubectl apply --dry-run=server -f ingress/dev/01-frontend-ingress.yaml
kubectl apply -f ingress/dev/01-frontend-ingress.yaml
```

Check:

```bash
kubectl get ingress -n micro-app-dev
kubectl describe ingress microapp-dev-ingress -n micro-app-dev
```

### What each important field means

| Field | Meaning |
|---|---|
| `namespace: micro-app-dev` | The Ingress and backend Service are in this namespace. |
| `ingressClassName: traefik` | Traefik processes this Ingress. |
| `host: microapp.local` | The browser request must use this hostname. |
| `path: /` | Match every path beginning at the root. |
| `pathType: Prefix` | Match the path prefix. |
| `service.name: frontend-service` | Send traffic to the frontend Kubernetes Service. |
| `port.number: 80` | Use the Service port, not the Pod IP or NodePort. |
| `router.entrypoints: web` | Use Traefik's HTTP listener. |
| `router.middlewares` | Run the redirect Middleware for HTTP requests. |

---

## 10. Stage 5 — Generate a private development CA and website certificate

The browser must trust the CA that issued the `microapp.local` server certificate. This lab uses a private development CA. It is not a publicly trusted production certificate.

### 10.1 Create the TLS working directory

Run on `ks@master`:

```bash
umask 077
mkdir -p ~/tls-work/microapp-dev
cd ~/tls-work/microapp-dev
```

### 10.2 Generate the private development CA

```bash
openssl genrsa -out microapp-dev-ca.key 4096

openssl req -x509 -new \
  -key microapp-dev-ca.key \
  -sha256 \
  -days 3650 \
  -out microapp-dev-ca.crt \
  -subj "/CN=MicroApp-Dev-Root-CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -addext "subjectKeyIdentifier=hash"
```

### 10.3 Generate the website key and CSR

```bash
openssl genrsa -out microapp.local.key 2048

openssl req -new \
  -key microapp.local.key \
  -out microapp.local.csr \
  -subj "/CN=microapp.local"
```

### 10.4 Create the certificate extensions file

```bash
cat > microapp.local.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:microapp.local
EOF
```

The `subjectAltName` value is important. Modern browsers validate the hostname against the SAN extension, not only the certificate Common Name.

### 10.5 Sign the website certificate

```bash
openssl x509 -req \
  -in microapp.local.csr \
  -CA microapp-dev-ca.crt \
  -CAkey microapp-dev-ca.key \
  -CAcreateserial \
  -out microapp.local.crt \
  -days 397 \
  -sha256 \
  -extfile microapp.local.ext
```

### 10.6 Validate the certificate and protect the private keys

```bash
openssl verify -CAfile microapp-dev-ca.crt microapp.local.crt

openssl x509 -in microapp.local.crt \
  -noout -subject -issuer -ext subjectAltName

ls -l microapp-dev-ca.* microapp.local.*
```

Expected verification:

```text
microapp.local.crt: OK
```

The CA private key and website private key should be readable only by the owner. The lab used permissions `600` for the generated files.

**Never copy `microapp-dev-ca.key` to Windows or Kubernetes. Never commit either private key to Git.** The CA certificate `microapp-dev-ca.crt` is public and is the file to distribute to client devices for trust.

---

## 11. Stage 6 — Create the Kubernetes TLS Secret

Traefik reads the certificate and private key from a Kubernetes TLS Secret in the same namespace as the Ingress.

Run on `ks@master`:

```bash
cd ~/tls-work/microapp-dev

kubectl create secret tls microapp-local-tls \
  --namespace micro-app-dev \
  --cert=microapp.local.crt \
  --key=microapp.local.key \
  --dry-run=client -o yaml | kubectl apply -f -
```

Verify metadata and key sizes only:

```bash
kubectl describe secret microapp-local-tls -n micro-app-dev
```

Expected Secret type:

```text
Type: kubernetes.io/tls
Data
====
tls.crt: ... bytes
tls.key: ... bytes
```

Do not print or share the Secret YAML/JSON because it contains the private key encoded as Base64.

---

## 12. Stage 7 — Create the HTTPS Ingress

Create the file:

```bash
cd ~/Micro_App_Doc/kubernetes
nano ingress/dev/02-frontend-https-ingress.yaml
```

Contents:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: microapp-dev-https-ingress
  namespace: micro-app-dev
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - microapp.local
      secretName: microapp-local-tls
  rules:
    - host: microapp.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

Validate and apply:

```bash
kubectl apply --dry-run=server -f ingress/dev/02-frontend-https-ingress.yaml
kubectl apply -f ingress/dev/02-frontend-https-ingress.yaml
```

Check both Ingress resources:

```bash
kubectl get ingress -n micro-app-dev
kubectl describe ingress microapp-dev-https-ingress -n micro-app-dev
```

The HTTPS Ingress uses:

- EntryPoint `websecure`.
- Host `microapp.local`.
- TLS Secret `microapp-local-tls`.
- Backend Service `frontend-service:80`.

Do not attach the HTTP redirect Middleware to this HTTPS Ingress. Doing so can create a redirect loop.

---

## 13. Stage 8 — Create the HTTP-to-HTTPS redirect Middleware

The lab uses a Kubernetes Middleware custom resource called `https-redirect`.

Create the file:

```bash
cd ~/Micro_App_Doc/kubernetes/ingress/dev
nano 03-http-to-https-middleware.yaml
```

Contents:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: https-redirect
  namespace: micro-app-dev
spec:
  redirectScheme:
    scheme: https
    port: "31443"
    permanent: true
```

The explicit port is required because HTTPS is exposed by this lab on NodePort `31443`, not standard port `443`.

Validate and apply:

```bash
kubectl apply --dry-run=server -f 03-http-to-https-middleware.yaml
kubectl apply -f 03-http-to-https-middleware.yaml
```

Verify:

```bash
kubectl get middleware -n micro-app-dev
kubectl describe middleware https-redirect -n micro-app-dev
```

The HTTP Ingress uses this reference:

```yaml
traefik.ingress.kubernetes.io/router.middlewares: micro-app-dev-https-redirect@kubernetescrd
```

This is the legacy provider naming format used by the current lab. The Traefik startup log also warned that `safeNaming` was not explicitly configured. Do not enable `safeNaming` without checking and updating Middleware references; the generated resource names can change.

---

## 14. Stage 9 — Configure Windows hostname resolution and certificate trust

The following steps are run on the **Windows client**, not inside the Linux SSH session.

### 14.1 Add the hostname to the Windows hosts file

Open Notepad as Administrator and edit:

```text
C:\Windows\System32\drivers\etc\hosts
```

Add:

```text
192.168.56.12    microapp.local
```

Save the file. Then open an elevated or normal Command Prompt and run:

```cmd
ipconfig /flushdns
```

The lab used worker2 `192.168.56.12` as the client-facing NodePort address. Confirm that this node remains reachable from the Windows machine.

### 14.2 Copy only the public CA certificate to Windows

Open a **new Windows PowerShell window on Windows**. Do not run this PowerShell command inside the Linux `ks@master` SSH prompt.

```powershell
scp ks@192.168.56.10:/home/ks/tls-work/microapp-dev/microapp-dev-ca.crt "$env:USERPROFILE\Desktop\microapp-dev-ca.crt"
```

### 14.3 Trust the CA in the Windows user certificate store

```powershell
certutil -user -addstore -f Root "$env:USERPROFILE\Desktop\microapp-dev-ca.crt"
```

Expected message:

```text
CertUtil: -addstore command completed successfully.
```

Chrome successfully opened the lab website after the CA trust setup.

### 14.4 Firefox note

Firefox may use a separate certificate trust store depending on its configuration. If Firefox still reports an unknown issuer, open Firefox Settings -> Privacy & Security -> Certificates -> View Certificates -> Authorities -> Import, select `microapp-dev-ca.crt`, and enable **Trust this CA to identify websites**.

Do not click through browser certificate warnings as a substitute for installing the correct CA.

---

## 15. Stage 10 — Validate the full HTTP and HTTPS flow

### 15.1 Check Kubernetes resources

Run on `ks@master`:

```bash
kubectl get pods -n traefik -o wide
kubectl get svc -n traefik -o wide
kubectl get ingressclass
kubectl get ingress -n micro-app-dev
kubectl get middleware -n micro-app-dev
kubectl get secret microapp-local-tls -n micro-app-dev
kubectl get svc -n micro-app-dev -o wide
```

### 15.2 Test HTTP from the Linux master

The Windows hosts-file change applies to Windows only. Linux `ks@master` may not resolve `microapp.local`, so use `--resolve` for tests from the master:

```bash
curl --resolve microapp.local:31080:192.168.56.12 \
  -I http://microapp.local:31080/
```

The final configured HTTP Ingress should return a permanent redirect. In the lab, the observed status was `308`.

### 15.3 Test HTTPS and certificate trust from the Linux master

```bash
curl --resolve microapp.local:31443:192.168.56.12 \
  --cacert ~/tls-work/microapp-dev/microapp-dev-ca.crt \
  -I https://microapp.local:31443/
```

Observed successful result:

```text
HTTP/2 200
content-type: text/html
server: nginx/1.31.6
```

### 15.4 Test the complete HTTP-to-HTTPS redirect

```bash
curl \
  --resolve microapp.local:31080:192.168.56.12 \
  --resolve microapp.local:31443:192.168.56.12 \
  --cacert ~/tls-work/microapp-dev/microapp-dev-ca.crt \
  -L -I http://microapp.local:31080/
```

Observed lab result:

```text
HTTP/1.1 308 Permanent Redirect
Location: https://microapp.local:31443/

HTTP/2 200
content-type: text/html
server: nginx/1.31.6
```

`308 Permanent Redirect` is a permanent redirect that preserves the request method and body. This is useful for application requests that use methods such as POST, although the browser should use the HTTPS URL for login and registration.

### 15.5 Test from the Windows browser

Open:

```text
http://microapp.local:31080
```

The browser should redirect to:

```text
https://microapp.local:31443
```

The lab successfully loaded the KartikeyaSoft Microservices Lab website in Chrome over HTTPS. The login response and User Profile / Item API data were visible in the page.

---

## 16. Validate the backend API flow

The frontend JavaScript uses these API paths:

```text
POST /api/auth/register
POST /api/auth/login
POST /api/users
GET  /api/users
POST /api/items
GET  /api/items
```

The API requests go first to the frontend NGINX because the frontend JavaScript uses relative URLs on the same hostname.

Useful read-only tests through Traefik:

```bash
curl --resolve microapp.local:31443:192.168.56.12 \
  --cacert ~/tls-work/microapp-dev/microapp-dev-ca.crt \
  -i https://microapp.local:31443/api/users

curl --resolve microapp.local:31443:192.168.56.12 \
  --cacert ~/tls-work/microapp-dev/microapp-dev-ca.crt \
  -i https://microapp.local:31443/api/items
```

During the lab validation, both read endpoints returned HTTP 200 through the frontend reverse proxy. Auth login was also observed returning HTTP 200 from the browser.

Do not run POST registration or create operations with invented data when only checking connectivity; those operations write application data.

---

## 17. Current URLs and ports

| Purpose | URL / port |
|---|---|
| HTTP entry | `http://microapp.local:31080` |
| HTTPS entry | `https://microapp.local:31443` |
| HTTP NodePort | `31080` |
| HTTPS NodePort | `31443` |
| Existing frontend NodePort | `30080` |
| Traefik Service | `traefik` in namespace `traefik` |
| Frontend backend | `frontend-service:80` in `micro-app-dev` |

Use the HTTPS URL for normal browser access after certificate trust has been configured.

---

## 18. Helm management commands

Run these from `ks@master`:

```bash
# List the release
helm list -n traefik

# Show release status
helm status traefik -n traefik

# Show revision history
helm history traefik -n traefik

# Show all effective values
helm get values traefik -n traefik --all

# Show the installed manifest
helm get manifest traefik -n traefik

# Upgrade while preserving existing values
helm upgrade traefik traefik/traefik \
  --version 43.0.0 \
  --namespace traefik \
  --reuse-values \
  -f ~/Micro_App_Doc/helm/traefik/values-header-hardening.yaml \
  --wait --timeout 5m

# Roll back to a previous revision only when required
helm rollback traefik 2 -n traefik --wait
```

Do not run `helm uninstall traefik` during routine troubleshooting. It removes the Ingress Controller and causes external application access through Traefik to stop.

When applying multiple override files in later upgrades, include both override files if you are not using `--reuse-values`, or inspect the effective configuration first. In this lab, the two corrective upgrades used `--reuse-values`, so revision 3 retained both fixes.

---

## 19. Troubleshooting guide

| Symptom | Likely reason | Checks / action |
|---|---|---|
| `Could not resolve host: microapp.local` on Linux master | The hostname mapping was added only to the Windows hosts file. | Use `curl --resolve microapp.local:PORT:192.168.56.12 ...` on Linux, or configure Linux `/etc/hosts` if desired. |
| Browser says site cannot be reached | Wrong node IP, NodePort blocked, or Traefik Service/Pod not ready. | Check `kubectl get pods -n traefik -o wide`, `kubectl get svc -n traefik`, and Windows connectivity to `192.168.56.12`. |
| Traefik returns 404 | Hostname does not match the Ingress rule, wrong IngressClass, or Ingress not being watched. | Check `kubectl get ingress -n micro-app-dev`, `kubectl describe ingress ...`, and `kubectl get ingressclass`. |
| Traefik returns 502/503 | Backend Service/port is wrong or there are no ready backend endpoints. | Check `kubectl get svc -n micro-app-dev`, `kubectl get endpointslices -n micro-app-dev`, and frontend Pod readiness. |
| HTTPS shows unknown issuer | Browser does not trust the private development CA. | Import `microapp-dev-ca.crt` into the relevant browser/OS trust store. Do not bypass the warning. |
| HTTPS shows hostname mismatch | Server certificate SAN does not contain `DNS:microapp.local`. | Inspect with `openssl x509 -in microapp.local.crt -noout -ext subjectAltName`. |
| HTTP redirects to wrong port | Middleware redirect port does not match HTTPS NodePort. | Check Middleware `port: "31443"` and the Traefik Service HTTPS NodePort. |
| Middleware not found | Incorrect namespace/name reference or CRD resource was not applied. | Check `kubectl get middleware -n micro-app-dev` and the Ingress annotation. |
| `namespace is not within watched namespaces` | Traefik cannot read its published Service because its namespace is not in the watched list. | Ensure `providers.kubernetesIngress.namespaces` includes both `micro-app-dev` and `traefik`. |
| Header alias warning | Header-alias protection is not configured. | Check effective Helm value `global.aliasHeadersStrategy: delete` and recent Traefik startup logs. |
| `curl.exe: command not found` on Linux | `curl.exe` is the Windows executable name. | Use `curl` on Linux; use `curl.exe` in Windows PowerShell. |

### Useful logs

```bash
kubectl logs deployment/traefik -n traefik --since=15m

kubectl describe ingress microapp-dev-ingress -n micro-app-dev
kubectl describe ingress microapp-dev-https-ingress -n micro-app-dev
kubectl describe middleware https-redirect -n micro-app-dev
```

---

## 20. Security notes and lab limitations

1. **Private CA:** `microapp-dev-ca.crt` is public and can be installed in a trusted client store. `microapp-dev-ca.key` is the CA private key and must remain protected.
2. **Kubernetes TLS Secret:** `microapp-local-tls` contains the website private key. Restrict Kubernetes Secret access through RBAC and enable encryption at rest for etcd as a separate Kubernetes security task.
3. **TLS termination:** In this implementation, browser-to-Traefik traffic is HTTPS. Traefik forwards to `frontend-service:80` over HTTP inside the cluster. This is edge TLS termination, not end-to-end TLS to every Pod.
4. **Frontend NodePort still exists:** The existing `frontend-service` was observed as NodePort `30080`. That direct NodePort can bypass the Traefik HTTP redirect and TLS entrypoint. It was left unchanged to avoid changing the existing Helm-managed frontend Service during this Ingress task. If the desired policy is to force every browser request through Traefik, change the frontend Service to `ClusterIP` through its owning Helm chart in a separately tested change.
5. **NodePort access:** NodePorts are convenient for this VirtualBox lab. A production setup would normally use a cloud/network LoadBalancer or a controlled host-level load-balancing design, standard public DNS, and a publicly trusted certificate or managed certificate lifecycle.
6. **HSTS is not enabled:** The current URLs use non-standard ports `31080` and `31443`. HSTS is intentionally deferred. With an explicit non-standard port, a browser's HSTS upgrade rules can preserve the explicit port, which would not match the current HTTPS listener if it upgrades `31080` to HTTPS on `31080`.
7. **SafeNaming warning:** The Traefik startup log previously warned that `safeNaming` was not explicitly configured. The current Middleware reference uses the legacy naming format. Do not enable SafeNaming without reviewing the generated provider resource names and updating references as needed.
8. **Vault is separate:** Traefik Ingress does not replace HashiCorp Vault or VSO. Vault/VSO continue managing database credentials. The application still consumes its Kubernetes Secret as configured.
9. **No authentication added by Ingress:** This Ingress implementation provides routing, TLS termination and HTTP redirection. It does not replace application-level login, authorization, rate limits, WAF policies or API security.

---

## 21. Final implementation checklist

- [x] Traefik Helm release deployed in namespace `traefik`.
- [x] Traefik chart version `43.0.0` and application version `v3.8.0` verified.
- [x] Traefik HTTP NodePort `31080` and HTTPS NodePort `31443` verified.
- [x] IngressClass `traefik` verified as default.
- [x] Kubernetes Ingress provider watches `micro-app-dev` and `traefik`.
- [x] Published Service namespace error corrected.
- [x] `global.aliasHeadersStrategy: delete` applied.
- [x] HTTP Ingress routes `microapp.local/` to `frontend-service:80`.
- [x] Private development CA and `microapp.local` certificate generated.
- [x] TLS Secret `microapp-local-tls` created in `micro-app-dev`.
- [x] HTTPS Ingress routes to `frontend-service:80` using the TLS Secret.
- [x] Windows hostname mapping configured for `microapp.local`.
- [x] Chrome successfully opened the frontend over HTTPS.
- [x] HTTP-to-HTTPS redirect Middleware applied.
- [x] HTTP request returned `308 Permanent Redirect` to port `31443`.
- [x] Final HTTPS request returned `HTTP/2 200` with the trusted development CA.
- [ ] HSTS intentionally deferred until the lab uses standard HTTPS port 443 (or an architecture that handles HSTS port behavior correctly).
- [ ] Decide separately whether to remove the existing frontend NodePort `30080` after verifying that no other lab workflow depends on it.

---

## 22. Official documentation

- [Traefik v3.8 documentation](https://doc.traefik.io/traefik/v3.8/)
- [Traefik Kubernetes Ingress provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-ingress/)
- [Traefik Kubernetes Ingress routing](https://doc.traefik.io/traefik/v3.8/reference/routing-configuration/kubernetes/ingress/)
- [Traefik RedirectScheme Middleware](https://doc.traefik.io/traefik/v3.8/reference/routing-configuration/http/middlewares/redirectscheme/)
- [Traefik header alias security](https://doc.traefik.io/traefik/v3.8/security/header-aliases/)
- [Traefik Helm chart v43.0.0 values](https://github.com/traefik/traefik-helm-chart/blob/v43.0.0/traefik/values.yaml)
- [Traefik Helm chart v43.0.0 release notes](https://github.com/traefik/traefik-helm-chart/releases/tag/v43.0.0)
- [Kubernetes Ingress concepts](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes Service types, including NodePort](https://kubernetes.io/docs/concepts/services-networking/service/)

---

**End of README — Traefik Ingress implementation for the Microservices Dev lab.**
