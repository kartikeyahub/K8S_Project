# HashiCorp Vault Installation, Web UI Access, and KV v2 Secret Management

This guide documents the HashiCorp Vault server installed on a dedicated Ubuntu VM, how to access its web interface, and how to create and manage database credentials using both the Vault CLI and Web UI.

The examples use the Dev environment. Kubernetes integration with Vault Secrets Operator (VSO) is a separate workflow: Vault can be installed and secrets can be created before Kubernetes is connected to it.

> **Security:** Never commit Vault root tokens, unseal keys, database passwords, private CA keys, or unredacted Vault output to Git, README files, screenshots, tickets, or chat. Replace example values locally. The commands below prompt for database passwords rather than placing them directly in command history.

---

## 1. Lab architecture

### 1.1 Vault VM details

| Component | Value |
|---|---|
| VM name | `vault` |
| Operating system | Ubuntu Server 22.04 LTS (lab VM) |
| Installation | Native Ubuntu package / systemd service |
| Vault address | `192.168.56.16` |
| Vault API and Web UI | `8200/TCP` (HTTPS) |
| Vault cluster communication | `8201/TCP` (Raft cluster traffic) |
| Configuration file | `/etc/vault.d/vault.hcl` |
| TLS directory | `/etc/vault.d/tls/` |
| Raft data directory | `/opt/vault/data` |
| Audit log | `/var/log/vault/audit.log` |

### 1.2 Related lab systems

| System | Address | Purpose |
|---|---:|---|
| Kubernetes master | `192.168.56.10` | Kubernetes API server / control plane |
| Kubernetes worker 1 | `192.168.56.11` | Kubernetes workloads |
| Kubernetes worker 2 | `192.168.56.12` | Kubernetes workloads |
| Kubernetes worker 3 | `192.168.56.13` | Kubernetes workloads |
| Dev PostgreSQL VM | `192.168.56.14` | Dev databases |
| Production PostgreSQL VM | `192.168.56.15` | Production databases |
| Vault VM | `192.168.56.16` | Central secrets service |

Vault is hosted outside Kubernetes so the secrets service does not depend on the cluster it will later serve.

### 1.3 Vault secret path convention

The KV v2 secrets engine is mounted at `kv/`. The planned environment layout is:

```text
Vault
└── kv/                         # KV v2 mount
    ├── dev/
    │   └── db-credentials
    ├── test/
    │   └── db-credentials
    ├── qa/
    │   └── db-credentials
    └── prod/
        └── db-credentials
```

The current Dev example uses:

```text
kv/dev/db-credentials
```

The mount (`kv`) and the path inside the mount (`dev/db-credentials`) are separate values in VSO configuration. For example, VSO uses `mount: kv` and `path: dev/db-credentials`.

---

## 2. VM sizing and prerequisites

The lab VM was planned with these starting resources:

| Resource | Lab allocation |
|---|---:|
| CPU | 2 vCPU |
| Memory | 4 GB RAM |
| Disk | 30 GB |
| Network | VirtualBox host-only network; management access as required |

Confirm the Vault VM has the static address `192.168.56.16` and can reach the systems it needs:

```bash
ip -br addr
ping -c 3 192.168.56.10
ping -c 3 192.168.56.14
```

The Vault service account must be able to read the TLS files and write to `/opt/vault/data` and `/var/log/vault`.

---

## 3. Install Vault on Ubuntu

> **Run on `ks@vault` (`192.168.56.16`).** Do not run these installation commands on `ks@master`.

### 3.1 Update Ubuntu and install prerequisites

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y wget curl gpg openssl ca-certificates
```

### 3.2 Add the official HashiCorp package signing key and repository

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor \
  -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

```bash
echo "deb [arch=$(dpkg --print-architecture) \
signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com \
$(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list
```

### 3.3 Install Vault Community Edition

```bash
sudo apt update
sudo apt install -y vault
```

Verify the binary and service account:

```bash
vault version
command -v vault
id vault
```

Your lab instance previously reported Vault `2.2.2`. Always run `vault version` on the VM to confirm the version currently installed.

The official Linux package supplies the Vault binary, a `vault` service account, a systemd unit, and a default configuration file. The default configuration may contain a `storage "file"` block; this guide replaces it with the Raft configuration below.

---

## 4. Create TLS certificates for the Vault listener

Vault listens on HTTPS at `192.168.56.16:8200`. The server certificate must include the Vault VM IP address as an IP Subject Alternative Name (SAN), because clients connect by IP address.

The following commands create a private lab CA and a server certificate signed by that CA. For a real production service, use a governed internal PKI or managed certificate authority and a certificate rotation process.

### 4.1 Create the private CA and server certificate

> **Run on `ks@vault`.** Keep the CA private key offline after issuing the server certificate.

```bash
cd /tmp
umask 077
```

Create the CA private key and self-signed CA certificate:

```bash
openssl genrsa -out vault-ca.key 4096

openssl req -x509 -new -nodes \
  -key vault-ca.key \
  -sha256 -days 3650 \
  -out vault-ca.crt \
  -subj "/CN=MicroApp-Vault-CA"
```

Create the Vault server private key and certificate signing request:

```bash
openssl genrsa -out vault-server.key 3072

openssl req -new \
  -key vault-server.key \
  -out vault-server.csr \
  -subj "/CN=192.168.56.16"
```

Create certificate extensions with the Vault IP address:

```bash
cat > vault-server.ext <<'CERT_EXTENSIONS'
subjectAltName = IP:192.168.56.16
extendedKeyUsage = serverAuth
keyUsage = digitalSignature,keyEncipherment
CERT_EXTENSIONS
```

Sign the server certificate:

```bash
openssl x509 -req \
  -in vault-server.csr \
  -CA vault-ca.crt \
  -CAkey vault-ca.key \
  -CAcreateserial \
  -out vault-server.crt \
  -days 825 \
  -sha256 \
  -extfile vault-server.ext
```

Inspect the certificate and CA fingerprint:

```bash
openssl x509 -in vault-server.crt -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -in vault-ca.crt -noout -fingerprint -sha256
```

### 4.2 Install the TLS files with suitable permissions

```bash
sudo install -d -o vault -g vault -m 0750 /etc/vault.d/tls

sudo install -o vault -g vault -m 0644 \
  vault-ca.crt /etc/vault.d/tls/ca.crt

sudo install -o vault -g vault -m 0644 \
  vault-server.crt /etc/vault.d/tls/vault.crt

sudo install -o vault -g vault -m 0600 \
  vault-server.key /etc/vault.d/tls/vault.key
```

Check ownership and permissions:

```bash
sudo ls -ld /etc/vault.d
sudo ls -ld /etc/vault.d/tls
sudo ls -l /etc/vault.d/tls
```

The server private key should be readable only by the Vault service account (mode `0600`). The CA private key `vault-ca.key` must not be copied to Kubernetes or browser workstations. Store it securely offline, then remove the working copy from `/tmp` after confirming the protected offline copy exists.

### 4.3 Make the public CA certificate readable by the Vault CLI user

The Vault service runs as the `vault` service account, but administrators normally run the Vault CLI as their own Linux account (for example, `ks`). That user must be able to traverse the parent directories and read the public CA certificate referenced by `VAULT_CACERT`.

If `vault status` reports an error such as:

```text
failed to read environment: Error loading CA File: open /etc/vault.d/tls/ca.crt: permission denied
```

run the following on `ks@vault`:

```bash
sudo chmod 755 /etc/vault.d
sudo chmod 755 /etc/vault.d/tls
sudo chmod 644 /etc/vault.d/tls/ca.crt
```

Verify that the current user can read the CA certificate and that it is a valid PEM X.509 certificate:

```bash
test -r /etc/vault.d/tls/ca.crt && echo "CA certificate is readable"
openssl x509 -in /etc/vault.d/tls/ca.crt -noout -subject -issuer
```

These permission changes expose only directory traversal/listing and the **public** CA certificate. Do not apply these permissions recursively. Do not change the permissions of `vault.key`; keep it owned by `vault:vault` with mode `0600`. The CA private key (`vault-ca.key`) must remain offline and must never be copied into Kubernetes or to browser workstations.

---

## 5. Configure Vault with Integrated Storage (Raft)

The lab uses Vault Integrated Storage (Raft). The single-node configuration stores Vault data under `/opt/vault/data`.

### 5.1 Create the Raft data directory

```bash
sudo mkdir -p /opt/vault/data
sudo chown -R vault:vault /opt/vault
sudo chmod 0750 /opt/vault /opt/vault/data
```

### 5.2 Back up and replace the default Vault configuration

```bash
sudo cp -a /etc/vault.d/vault.hcl /etc/vault.d/vault.hcl.backup
sudo nano /etc/vault.d/vault.hcl
```

Use this configuration:

```hcl
ui = true

api_addr = "https://192.168.56.16:8200"
cluster_addr = "https://192.168.56.16:8201"

disable_mlock = true

storage "raft" {
  path    = "/opt/vault/data"
  node_id = "vault-lab-1"
}

listener "tcp" {
  address         = "192.168.56.16:8200"
  cluster_address = "192.168.56.16:8201"

  tls_cert_file   = "/etc/vault.d/tls/vault.crt"
  tls_key_file    = "/etc/vault.d/tls/vault.key"
  tls_min_version = "tls12"
}
```

**Important: configure only one storage backend.** The initial package configuration may contain a `storage "file"` block. If both `storage "raft"` and `storage "file"` are active, Vault fails with:

```text
error parsing 'storage': only one "storage" block is permitted
```

Remove or comment out the old `storage "file"` block. Do not keep both blocks active.

Check the active storage declarations:

```bash
sudo grep -nE '^[[:space:]]*storage[[:space:]]+' /etc/vault.d/vault.hcl
```

There should be exactly one active declaration: `storage "raft"`.

`disable_mlock = true` is included in this lab configuration for the integrated storage setup. Also review host swap settings and Vault's current hardening guidance before treating this VM as a production service.

### 5.3 Start and enable the Vault service

```bash
sudo systemctl enable vault
sudo systemctl restart vault
sudo systemctl status vault --no-pager
```

If startup fails, inspect the service log before changing files:

```bash
sudo journalctl -u vault.service -n 80 --no-pager
```

Check the listener:

```bash
sudo ss -lntp | grep -E ':8200|:8201'
```

Port `8200` serves the API and Web UI. Port `8201` is for Vault cluster communication; it is not the user-facing UI port.

---

## 6. Configure the Vault CLI connection

The CLI needs the server address and CA certificate path. If `VAULT_ADDR` is unset, the CLI defaults to `https://127.0.0.1:8200`, which does not match this VM's listener address.

Set the variables in the current shell:

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"
```

Verify the endpoint:

```bash
vault status
```

To persist these non-secret connection variables for future interactive Bash sessions:

```bash
cat >> ~/.bashrc <<'BASH_VAULT_ENV'

# HashiCorp Vault CLI endpoint and CA trust
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"
BASH_VAULT_ENV

source ~/.bashrc
```

Do **not** put `VAULT_TOKEN`, a root token, a password, or an unseal key in `.bashrc`.

Verify:

```bash
echo "$VAULT_ADDR"
echo "$VAULT_CACERT"
```

---

## 7. Initialize Vault for the first time

Initialization prepares Vault's storage backend. It is a one-time operation for this storage. Do not run `vault operator init` after Vault reports `Initialized true`.

### 7.1 Check initialization status

```bash
vault status
```

Before initialization, the expected values include:

```text
Initialized     false
Sealed          true
```

### 7.2 Initialize with Shamir key shares

The lab uses five key shares and a threshold of three:

```bash
vault operator init -key-shares=5 -key-threshold=3
```

Vault prints five unseal key shares and an initial root token. These values are highly sensitive:

- Store the five unseal key shares securely and separately.
- Store the initial root token securely.
- Do not paste these values into a README, source repository, screenshot, terminal transcript, or chat.
- Three distinct key shares are required to unseal this Vault instance.
- Do not store all shares together on the Vault VM.

If Vault already reports `Initialized true`, skip initialization and use the existing unseal keys. Running `vault operator init` against an initialized cluster returns an error; it does not reset the cluster.

### 7.3 Unseal Vault

Run the command without putting the key on the command line; this keeps the key out of shell history:

```bash
vault operator unseal
```

Enter one unseal key at the hidden prompt. Repeat with two other distinct shares:

```bash
vault operator unseal
vault operator unseal
```

Check status:

```bash
vault status
```

Expected after successful unsealing:

```text
Initialized     true
Sealed          false
Storage Type    raft
```

### 7.4 Authenticate to Vault

```bash
vault login
```

Enter the root token at the hidden prompt. Do not share the output because the CLI prints token information. For a safe authentication check that does not display the token:

```bash
vault token lookup >/dev/null && echo "Vault authentication successful"
```

Use the root token only for initial administration. Create policies and restricted authentication methods for routine administration and application access.

---

## 8. Enable Vault audit logging

Vault audit devices record API request and response details. They are different from the Vault server's operational logs.

### 8.1 Create the audit directory

```bash
sudo install -d -o vault -g vault -m 0750 /var/log/vault
```

### 8.2 Enable the file audit device

Run as an authenticated Vault administrator:

```bash
vault audit enable file \
  file_path=/var/log/vault/audit.log \
  mode=0600
```

Expected message:

```text
Success! Enabled the file audit device at: file/
```

If the audit device is already enabled at `file/`, do not enable it again. Check it with:

```bash
vault audit list
```

Check the log file:

```bash
sudo ls -l /var/log/vault/audit.log
sudo tail -n 5 /var/log/vault/audit.log
```

Protect audit logs because they contain detailed API activity. The file audit device does not rotate logs itself. Configure and test log rotation for a long-running server. HashiCorp documents sending Vault `SIGHUP` after rotation so the file device reopens its log file.

---

## 9. Enable and verify the KV v2 secrets engine

KV v2 stores versioned key/value secrets. Updating a KV v2 secret creates a new version. Earlier versions can be inspected or recovered, subject to the engine's retention settings and the caller's policy.

### 9.1 Inspect existing secrets engines

```bash
vault secrets list -detailed
```

If `kv/` already exists, check its options and confirm version `2`. Do not try to enable another secrets engine at a mount path that is already in use.

### 9.2 Enable KV v2 only when `kv/` is not already mounted

```bash
vault secrets enable -path=kv kv-v2
```

Verify:

```bash
vault secrets list -detailed
```

For the `kv/` mount, verify that the engine type is `kv` and its version option is `2`.

---

## 10. Create the Dev database secret using the Vault CLI

The current Dev database username is `dev_app`. The secret path is `kv/dev/db-credentials`.

For the current Dev Kubernetes setup, the Item Service Deployment reads `DB_USERNAME` and `DB_PASSWORD` from `dev-db-secret`, while its datasource URL is supplied by the `external-postgres-item` ConfigMap. Therefore this example stores those two credential keys. If other Dev Deployments require additional keys, include those keys too before VSO takes ownership of the Kubernetes Secret.

### 10.1 Prompt for the password without echoing it

```bash
read -r -p "Dev DB username [dev_app]: " DEV_DB_USERNAME
DEV_DB_USERNAME=${DEV_DB_USERNAME:-dev_app}

read -r -s -p "Dev PostgreSQL password: " DEV_DB_PASSWORD
echo
```

### 10.2 Write the secret to Vault KV v2

The `-` value tells the Vault CLI to read the password from standard input instead of placing it directly in the command text:

```bash
printf '%s' "$DEV_DB_PASSWORD" | vault kv put kv/dev/db-credentials \
  DB_USERNAME="$DEV_DB_USERNAME" \
  DB_PASSWORD=-
```

Clear the shell variables after the write:

```bash
unset DEV_DB_PASSWORD DEV_DB_USERNAME
```

Expected output identifies the secret path and version. Do not share a command transcript if it contains any actual credential value.

### 10.3 Verify the secret without displaying values

List the Dev path:

```bash
vault kv list kv/dev/
```

Read metadata only:

```bash
vault kv metadata get kv/dev/db-credentials
```

List field names without printing their values:

```bash
vault kv get -format=json kv/dev/db-credentials | \
python3 -c 'import json,sys; d=json.load(sys.stdin)["data"]["data"]; print("\n".join(sorted(d.keys())))'
```

Expected keys for this example:

```text
DB_PASSWORD
DB_USERNAME
```

Avoid running `vault kv get` in a shared terminal or screenshot because it prints secret values.

---

## 11. Create the Dev database secret using the Vault Web UI

The Vault UI is served by the same HTTPS listener as the API. The server configuration includes `ui = true`, and the listener is bound to `192.168.56.16:8200`.

### 11.1 Open the browser URL

From a workstation that can reach the VirtualBox host-only network, open:

```text
https://192.168.56.16:8200/ui/
```

If the browser cannot connect:

1. Confirm the Vault service is running on the VM.
2. Confirm the listener is bound to `192.168.56.16:8200`.
3. Confirm the workstation has a route to the VirtualBox host-only network.
4. Check the Vault VM firewall for the workstation's source address.

### 11.2 Trust the private CA in the browser workstation

Because this lab uses a private CA, the browser may report that the certificate is not trusted until the CA certificate is installed in the workstation's trust store.

Transfer the **public** CA certificate from the Vault VM to the workstation. For example, from Windows PowerShell:

```powershell
scp ks@192.168.56.16:/etc/vault.d/tls/ca.crt "$env:USERPROFILE\Downloads\vault-ca.crt"
```

Verify the certificate fingerprint on the Vault VM and workstation:

```bash
openssl x509 -in vault-ca.crt -noout -fingerprint -sha256
```

On Windows, an administrator can open `certlm.msc`, navigate to **Trusted Root Certification Authorities > Certificates**, and import the verified `vault-ca.crt`. On Linux, install the public CA in the system CA trust directory and run the distribution's CA update command. Firefox may use its own certificate store depending on its settings.

Do not install or distribute `vault-ca.key` or `vault-server.key` to the browser workstation. Do not permanently bypass certificate validation as a substitute for trusting the correct CA.

HashiCorp recommends that browsers accessing a TLS-protected Vault UI trust the root CA that issued the server certificate. The server certificate must contain the IP address or DNS name used in the browser URL as a SAN.

### 11.3 Unseal Vault through the UI

If Vault was restarted or the VM rebooted, the UI may show that Vault is sealed.

For this Shamir configuration, provide three distinct unseal key shares to complete unsealing. This can be done through the UI's unseal flow or through the CLI commands shown earlier. Never share the key values or screenshots containing them.

A successful unseal should present the Vault UI login page.

### 11.4 Log in to the UI

1. Open `https://192.168.56.16:8200/ui/`.
2. Select the token authentication method when prompted.
3. Enter the authorized Vault token privately.
4. Select **Sign in**.

For initial setup, the root token can administer Vault. For routine operations, use a restricted identity and policy rather than the root token.

Do not save a root token in the browser, README, source repository, or an application configuration file.

### 11.5 Navigate to the KV secrets engine

After login:

1. Open **Secrets** from the left navigation.
2. Open **Secrets Engines** if the engine list is not already displayed.
3. Select the `kv/` secrets engine.
4. Navigate to the `dev/` path, or use the create-secret action to enter `dev/db-credentials`.
5. Select **Create new secret**. Button placement can vary slightly by UI version.

When you are already inside the `kv/` mount, enter `dev/db-credentials` as the secret path. Do not enter `kv/dev/db-credentials` as the path inside that mount.

### 11.6 Enter the Dev secret fields

Create these key/value entries:

| Key | Value |
|---|---|
| `DB_USERNAME` | `dev_app` |
| `DB_PASSWORD` | Existing Dev PostgreSQL password, entered privately |

If the existing Kubernetes Secret contains other required keys, add those exact keys and values too. Do not omit values that a Deployment or application currently depends on.

Select **Save** to write the secret. KV v2 creates a new secret version.

### 11.7 Verify through the UI

1. Open the `kv/` engine.
2. Navigate to `dev/db-credentials`.
3. Confirm that the secret path exists.
4. Check the version metadata.
5. Avoid displaying secret values in screenshots or shared sessions.

The UI and CLI operate on the same Vault data. A secret created from the UI can be read by the CLI, and a secret created by the CLI appears in the UI.

---

## 12. Update a secret and understand KV v2 versioning

When a secret is updated, KV v2 creates a new version rather than silently removing the previous version history.

For a password update, use the same prompt-and-stdin method:

```bash
read -r -s -p "New Dev PostgreSQL password: " DEV_DB_PASSWORD
echo

printf '%s' "$DEV_DB_PASSWORD" | vault kv put kv/dev/db-credentials \
  DB_USERNAME=dev_app \
  DB_PASSWORD=-

unset DEV_DB_PASSWORD
```

Check version metadata:

```bash
vault kv metadata get kv/dev/db-credentials
```

The Vault UI also displays secret version history. Be careful when viewing previous versions because the UI can reveal stored values.

---

## 13. Useful Vault CLI commands

| Task | Command |
|---|---|
| Check Vault status | `vault status` |
| Check installed version | `vault version` |
| Check enabled auth methods | `vault auth list` |
| Check secrets engines | `vault secrets list -detailed` |
| Enable KV v2 | `vault secrets enable -path=kv kv-v2` (only if absent) |
| List Dev secrets | `vault kv list kv/dev/` |
| Write a Dev secret | `vault kv put kv/dev/db-credentials ...` |
| Read a secret (displays values) | `vault kv get kv/dev/db-credentials` |
| Read secret metadata only | `vault kv metadata get kv/dev/db-credentials` |
| Check audit devices | `vault audit list` |
| Check Vault policy names | `vault policy list` |
| Save a Raft snapshot | `vault operator raft snapshot save <file>` |

---

## 14. Service management and reboot behavior

The Vault systemd service is enabled to start automatically:

```bash
sudo systemctl enable vault
sudo systemctl status vault --no-pager
```

After a VM reboot, check the service:

```bash
sudo systemctl status vault --no-pager
```

Set the CLI endpoint in the current terminal if needed:

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"
```

Check status:

```bash
vault status
```

With Shamir sealing, Vault starts sealed after a restart. This is expected. The data remains in Raft, but Vault cannot serve normal authenticated requests until it is unsealed.

Unseal using three distinct shares:

```bash
vault operator unseal
vault operator unseal
vault operator unseal
```

Then authenticate with an authorized token:

```bash
vault login
```

Do not run `vault operator init` after initial initialization. Do not delete `/opt/vault/data` to fix a sealed Vault.

---

## 15. Raft backup

A single-node Raft deployment is useful for this lab, but one node is not high availability. Raft supports high availability when multiple Vault nodes are configured; this current one-node lab remains a single point of failure.

Take a snapshot after important configuration changes:

```bash
mkdir -p "$HOME/vault-backups"
chmod 0700 "$HOME/vault-backups"

vault operator raft snapshot save \
  "$HOME/vault-backups/vault-$(date +%F-%H%M).snap"

chmod 0600 "$HOME"/vault-backups/*.snap
```

Copy snapshots to a separate, protected backup location. Do not keep the only backup on the Vault VM. Periodically test recovery procedures in a safe environment. Back up unseal/recovery material separately from the Raft snapshot.

---

## 16. Firewall and network considerations

Vault API and UI use TCP port `8200`. The listener is bound to the Vault VM's host-only address. Restrict access to trusted administrators and required cluster systems.

### 16.1 Install UFW if it is not already installed

If the command `ufw` returns `command not found`, install the Ubuntu firewall package on `ks@vault`:

```bash
sudo apt update
sudo apt install ufw -y
```

Verify the installation and inspect the current firewall state:

```bash
ufw version
sudo ufw status verbose
```

### 16.2 Add the minimum required firewall rules

**Before enabling UFW, allow SSH and every trusted source that needs Vault access.** If you are connected over SSH, do not enable the firewall until the SSH rule is present. If you use the Vault Web UI from Windows, identify the Windows VirtualBox Host-Only adapter IPv4 address with `ipconfig` and add a rule for that exact address. For example, if that address is `192.168.56.1`:

```bash
sudo ufw allow from 192.168.56.1 to any port 8200 proto tcp
```

Replace the example with the actual workstation address. Do not allow the entire network unless there is a specific, reviewed requirement.

Example UFW rules on the Vault VM (adapt source addresses to your actual management workstation and cluster network):

```bash
sudo ufw allow OpenSSH

sudo ufw allow from 192.168.56.10 to any port 8200 proto tcp
sudo ufw allow from 192.168.56.11 to any port 8200 proto tcp
sudo ufw allow from 192.168.56.12 to any port 8200 proto tcp
sudo ufw allow from 192.168.56.13 to any port 8200 proto tcp
```

Set conservative defaults, review the rules, and only then enable UFW:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw status numbered
sudo ufw enable
sudo ufw status verbose
```

If a browser workstation also needs access, allow only that workstation's host-only IP before enabling UFW. Do not expose Vault port `8200` to the public internet.

Port `8201` is for Vault node-to-node cluster traffic. In a single-node lab, do not expose it to unrelated clients. In a multi-node Vault cluster, allow it only between Vault nodes as required.

For later Kubernetes authentication, the Vault VM must also reach the Kubernetes API server at `192.168.56.10:6443`. The Kubernetes API server's firewall must allow this source where host firewalls are enabled.

**Pod networking note:** VSO traffic can originate from a Calico Pod IP or be source-NATed depending on cluster networking. A firewall rule for node IPs alone does not prove Pod-to-Vault connectivity. Test from the VSO Pod network and restrict firewall rules to the actual required source ranges.

---

## 17. Troubleshooting

### 17.1 `VAULT_ADDR` unset; CLI tries `127.0.0.1:8200`

Cause: The CLI has no Vault address configured in the current shell.

Fix:

```bash
export VAULT_ADDR="https://192.168.56.16:8200"
export VAULT_CACERT="/etc/vault.d/tls/ca.crt"
```

### 17.2 Vault service fails with `only one "storage" block is permitted`

Cause: Both `storage "raft"` and `storage "file"` are active in `/etc/vault.d/vault.hcl`.

Fix: Keep only the intended Raft storage block. Back up the configuration before editing, then restart and inspect logs:

```bash
sudo systemctl restart vault
sudo journalctl -u vault -n 50 --no-pager
```

### 17.3 Vault is initialized but sealed after reboot

Cause: Expected behavior with Shamir sealing.

Fix: Enter three distinct unseal shares using `vault operator unseal`. Do not reinitialize Vault.

### 17.4 `vault: command not found` on Kubernetes master

Cause: The Vault CLI is installed on the dedicated Vault VM, not necessarily on the Kubernetes master.

Fix: Run Vault CLI commands on `ks@vault`. Run `kubectl` commands on `ks@master`.

### 17.5 Browser says the Vault certificate is not trusted

Cause: The workstation does not trust the private CA that issued the Vault server certificate, or the certificate SAN does not match the URL.

Fix: Verify the certificate fingerprint and SAN, then install the verified public CA certificate in the workstation trust store. Do not distribute the private CA key.

### 17.6 Browser or CLI cannot connect

Check the service, listener, IP address and firewall:

```bash
sudo systemctl status vault --no-pager
sudo ss -lntp | grep 8200
ip -br addr
sudo ufw status numbered
```

### 17.7 `Error loading CA File: permission denied`

Cause: The Linux user running the Vault CLI cannot traverse one of the parent directories or read the public CA certificate configured in `VAULT_CACERT`.

Fix the directory traversal and public CA certificate permissions without changing the Vault server private key:

```bash
sudo chmod 755 /etc/vault.d
sudo chmod 755 /etc/vault.d/tls
sudo chmod 644 /etc/vault.d/tls/ca.crt
```

Verify:

```bash
test -r /etc/vault.d/tls/ca.crt && echo "CA certificate is readable"
openssl x509 -in /etc/vault.d/tls/ca.crt -noout -subject -issuer
```

Keep `/etc/vault.d/tls/vault.key` owned by `vault:vault` with mode `0600`. Do not run a recursive `chmod` on the TLS directory.

### 17.8 `ufw: command not found`

Cause: UFW is not installed on the Ubuntu VM.

Fix:

```bash
sudo apt update
sudo apt install ufw -y
ufw version
```

Add and review the SSH, Kubernetes-node and required workstation rules before enabling UFW. Do not enable the firewall until the access rules needed for your current connection are in place.

### 17.9 Vault says it is already initialized

Cause: `vault operator init` was already completed for this Raft storage.

Fix: Do not initialize again. Use `vault status`, provide the existing unseal shares if sealed, and authenticate with a valid token.

---

## 18. Security and operational checklist

- [ ] Vault listens on HTTPS, not plaintext HTTP.
- [ ] The server certificate SAN includes `192.168.56.16`.
- [ ] Browser and Kubernetes clients trust the public CA certificate.
- [ ] The CA private key is stored offline and is not copied into Kubernetes.
- [ ] Only one storage backend is active in `vault.hcl`.
- [ ] The Raft data directory is owned by the `vault` service account.
- [ ] The Vault service starts automatically through systemd.
- [ ] The five Shamir shares are protected separately, and three are available to authorized operators for unsealing.
- [ ] The root token is secured and not used by applications.
- [ ] Audit logging is enabled and log rotation/retention are configured.
- [ ] KV v2 is mounted at `kv/` and the version is verified.
- [ ] Dev credentials are stored at `kv/dev/db-credentials`.
- [ ] Raft snapshots are copied off the Vault VM and recovery is tested.
- [ ] Firewall rules restrict Vault access to authorized systems.
- [ ] The single-node lab limitation is understood; a real production service requires a high-availability and disaster-recovery design.

---

## 19. Next step: Kubernetes integration (separate procedure)

The Vault server and KV secret can be created and managed independently from Kubernetes. The next integration stage uses Vault Secrets Operator (VSO) to synchronize a Vault secret into a Kubernetes Secret.

For the current Dev environment, the intended mapping is:

| Component | Value |
|---|---|
| Vault secret | `kv/dev/db-credentials` |
| Vault policy | `dev-db-policy` |
| Vault Kubernetes role | `dev-db-role` |
| Kubernetes namespace | `micro-app-dev` |
| Kubernetes destination Secret | `dev-db-secret` |
| Kubernetes ServiceAccount | `dev-vault-sa` |

VSO is installed once at cluster level. The VaultConnection, VaultAuth and VaultStaticSecret resources are environment-specific Kubernetes resources. The applications continue to consume `dev-db-secret`; they do not need the Vault root token or a Vault SDK.

Do not consider the Kubernetes integration complete until the VaultStaticSecret reports successful synchronization and the destination Kubernetes Secret contains every key required by the Dev Deployments.

---

## 20. Official references

- [Install Vault](https://developer.hashicorp.com/vault/install)
- [Vault configuration](https://developer.hashicorp.com/vault/docs/configuration)
- [TCP listener configuration](https://developer.hashicorp.com/vault/docs/configuration/listener/tcp)
- [Vault UI](https://developer.hashicorp.com/vault/docs/ui)
- [Vault GUI configuration and TLS](https://developer.hashicorp.com/vault/docs/configuration/ui)
- [Seal and unseal concepts](https://developer.hashicorp.com/vault/docs/concepts/seal)
- [Initialize Vault](https://developer.hashicorp.com/vault/docs/commands/operator/init)
- [Unseal Vault](https://developer.hashicorp.com/vault/docs/commands/operator/unseal)
- [Integrated Storage (Raft)](https://developer.hashicorp.com/vault/docs/configuration/storage/raft)
- [Set up KV v2](https://developer.hashicorp.com/vault/docs/secrets/kv/kv-v2/setup)
- [KV v2 engine](https://developer.hashicorp.com/vault/docs/secrets/kv/kv-v2)
- [Write KV secrets](https://developer.hashicorp.com/vault/docs/commands/kv/put)
- [Audit devices](https://developer.hashicorp.com/vault/docs/audit)
- [File audit device and rotation](https://developer.hashicorp.com/vault/docs/audit/file)
- [Raft snapshot commands](https://developer.hashicorp.com/vault/docs/commands/operator/raft)

---

**Document scope:** Vault installation on the dedicated Ubuntu VM, TLS listener setup, initialization/unseal, audit logging, KV v2 secret creation using CLI and Web UI, browser trust, service operations, backups, and troubleshooting. Kubernetes VSO synchronization is a separate procedure.
