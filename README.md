# QLabsinfo Website

Official website for **QLabsinfo (Quantum Labs Infotech)**.

A static HTML/CSS/JavaScript website served by Nginx in Docker. GitHub Actions builds and publishes the Docker image to GitHub Container Registry (GHCR), then deploys it to an Oracle Cloud Infrastructure (OCI) Ubuntu VM over SSH. Caddy is the public reverse proxy and manages HTTPS certificates.

## 1. Architecture

```text
Developer workstation
  | git push to main
  v
GitHub repository
  | GitHub Actions: build image
  v
GitHub Container Registry (GHCR)
  | SSH deployment
  v
OCI Ubuntu VM
  |-- Caddy :80 / :443
  |     |-- HTTPS / Let's Encrypt
  |     `-- reverse_proxy 127.0.0.1:8080
  |
  `-- Website container: Nginx :80
        `-- Host binding: 127.0.0.1:8080
```

A visitor's request resolves through DNS to the OCI public IP, reaches Caddy on port 80 or 443, and is proxied to the Nginx website container on host loopback port 8080.

### Components

| Component | Purpose |
|---|---|
| GitHub | Source-code repository |
| GitHub Actions | Automated build and deployment |
| Docker | Packages and runs the website |
| GHCR | Stores the Docker image |
| OCI Compute | Hosts the website |
| Nginx | Serves static files |
| Caddy | Reverse proxy and automatic HTTPS |
| GoDaddy DNS | Points the domain to the VM |
| Let's Encrypt | Issues TLS certificates |

## 2. Repository structure

```text
qlabsinfo-website/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── assets/
│   ├── css/style.css
│   ├── js/main.js
│   └── images/
├── index.html
├── Dockerfile
├── nginx.conf
├── .dockerignore
└── README.md
```

## 3. Environment reference

Values from the original deployment:

| Setting | Value |
|---|---|
| GitHub repository | `qlabsinfo/qlabsinfo-website` |
| Branch | `main` |
| Image | `ghcr.io/qlabsinfo/qlabsinfo-website:latest` |
| VM user | `ubuntu` |
| VM public IP at setup | `129.225.94.138` |
| Website container | `qlabsinfo-website` |
| Website host binding | `127.0.0.1:8080:80` |
| Caddy container | `qlabsinfo-caddy` |
| Public ports | TCP `80`, TCP `443` |
| Domains | `qlabsinfo.com`, `www.qlabsinfo.com` |

If the VM public IP changes, update the GoDaddy A record and GitHub Actions `VM_HOST` secret.

## 4. Prerequisites

- Git installed on the developer workstation.
- GitHub access to this repository.
- OCI Ubuntu VM with a public IPv4 address.
- Docker installed on the VM.
- GoDaddy DNS access for the domain.
- SSH key pair for GitHub Actions deployment.
- GHCR package access.

## 5. Clone the repository

Run in Windows PowerShell:

```powershell
git --version
mkdir "$HOME\Downloads\Git" -Force
cd "$HOME\Downloads\Git"
git clone https://github.com/qlabsinfo/qlabsinfo-website.git
cd qlabsinfo-website
git status
code .
```

## 6. Make changes and push

Edit the required files, such as `index.html`, `assets/css/style.css`, or `assets/js/main.js`.

Review, commit, and push:

```powershell
git status
git diff
git add .
git commit -m "Update website content"
git push origin main
```

A push to `main` triggers the GitHub Actions workflow.

Useful Git commands:

```powershell
git pull origin main
git status
git log --oneline -5
git diff
```

## 7. Docker image

The `Dockerfile` packages the website and Nginx configuration. GitHub Actions builds the image and pushes it to:

```text
ghcr.io/qlabsinfo/qlabsinfo-website
```

The workflow publishes a `latest` tag and a commit-SHA tag. Production builds are normally performed by GitHub Actions.

Optional local build/test (requires Docker):

```powershell
docker build -t qlabsinfo-website:local .
docker run --rm -d --name qlabsinfo-website-local -p 8080:80 qlabsinfo-website:local
curl.exe -I http://localhost:8080/
docker rm -f qlabsinfo-website-local
```

## 8. GitHub Actions and repository secrets

Workflow file:

```text
.github/workflows/deploy.yml
```

It runs on pushes to `main` and supports manual execution (`workflow_dispatch`).

The workflow:
1. Checks out the repository.
2. Authenticates to GHCR using GitHub Actions `GITHUB_TOKEN`.
3. Builds and pushes the Docker image.
4. Connects to the OCI VM using SSH.
5. Pulls the new image.
6. Replaces the website container, retaining a temporary rollback container.
7. Checks the website endpoint and rolls back if the health check fails.

In GitHub, open **Repository → Settings → Secrets and variables → Actions → Repository secrets** and configure:

| Secret | Value |
|---|---|
| `VM_HOST` | VM public IP |
| `VM_USER` | `ubuntu` |
| `VM_SSH_KEY` | Full private deployment SSH key |
| `VM_KNOWN_HOSTS` | Verified SSH host-key entry/entries |

The private key's public counterpart must be installed in the VM user's `~/.ssh/authorized_keys`. Never commit private keys or tokens.

## 9. Connect to the OCI VM

From PowerShell:

```powershell
ssh -i "$HOME\.ssh\qlabsinfo_deploy" ubuntu@129.225.94.138
```

Replace the IP if it changes. On the VM:

```bash
whoami
hostname
lsb_release -a
docker --version
docker compose version
docker ps -a
```

The deployment uses `/opt/qlabsinfo` for configuration and data:

```bash
sudo mkdir -p /opt/qlabsinfo/{apps,configs,data,logs}
sudo chown -R ubuntu:ubuntu /opt/qlabsinfo
chmod 700 /opt/qlabsinfo/configs
```

## 10. GHCR authentication on the VM

Create a GitHub Personal Access Token with the minimum package-read permission required (`read:packages`), following your GitHub security policy.

On the VM:

```bash
mkdir -p /opt/qlabsinfo/configs
chmod 700 /opt/qlabsinfo/configs
nano /opt/qlabsinfo/configs/ghcr-read-token
```

Paste the token into the editor, save, and exit. Then:

```bash
chmod 600 /opt/qlabsinfo/configs/ghcr-read-token
chown ubuntu:ubuntu /opt/qlabsinfo/configs/ghcr-read-token
cat /opt/qlabsinfo/configs/ghcr-read-token | docker login ghcr.io -u qlabsinfo --password-stdin
```

Expected: `Login Succeeded`.

Do not print the token, put it in shell history, or commit it. Revoke and replace it if exposed.

## 11. GoDaddy DNS

Configure these website DNS records:

| Type | Name | Value |
|---|---|---|
| A | `@` | OCI VM public IPv4 address |
| CNAME | `www` | `qlabsinfo.com` |

The original VM IP was `129.225.94.138`.

Remove conflicting parked/old website records if they point elsewhere. **Do not delete email DNS records** such as MX, SPF, DKIM, or DMARC.

Verify from PowerShell:

```powershell
nslookup qlabsinfo.com
nslookup www.qlabsinfo.com
```

Both names should resolve to the VM's public IP.

## 12. OCI network configuration

In OCI Console, open **Compute → Instances → your VM → Networking → Primary VNIC → Subnet → Security List**.

Required ingress:

| Source | Protocol | Destination port | Purpose |
|---|---|---:|---|
| `0.0.0.0/0` | TCP | `80` | HTTP and certificate validation |
| `0.0.0.0/0` | TCP | `443` | HTTPS |
| Trusted public IP `/32` | TCP | `22` | SSH administration |

Restrict SSH to trusted IPs. Also verify:
- The VM has a public IPv4 address.
- The subnet is public and associated with the intended security list.
- The VCN route table has `0.0.0.0/0` targeting the Internet Gateway.
- The operating-system firewall permits the required inbound traffic.

From Windows:

```powershell
Test-NetConnection 129.225.94.138 -Port 80
Test-NetConnection 129.225.94.138 -Port 443
```

Look for `TcpTestSucceeded : True`.

## 13. Website container

The deployment workflow must publish the Nginx container on host loopback, not on a public interface:

```bash
-p 127.0.0.1:8080:80
```

This maps host port 8080 to container port 80. Caddy is the public entry point.

Check the container and endpoint on the VM:

```bash
docker ps
docker ps -a
docker logs --tail 100 qlabsinfo-website
curl -I http://127.0.0.1:8080/
```

Expected: HTTP 200 from Nginx.

## 14. Caddy reverse proxy and HTTPS

Caddy listens on public ports 80 and 443, redirects HTTP to HTTPS, obtains/renews certificates, and forwards requests to the website container.

Caddyfile path:

```text
/opt/qlabsinfo/caddy/Caddyfile
```

Configuration:

```caddyfile
qlabsinfo.com, www.qlabsinfo.com {
    encode gzip
    reverse_proxy 127.0.0.1:8080
}
```

Caddy data/configuration are persisted at:

```text
/opt/qlabsinfo/caddy/data
/opt/qlabsinfo/caddy/config
```

Run Caddy using host networking:

```bash
docker run -d \
  --name qlabsinfo-caddy \
  --network host \
  --restart unless-stopped \
  -v /opt/qlabsinfo/caddy/Caddyfile:/etc/caddy/Caddyfile:ro \
  -v /opt/qlabsinfo/caddy/data:/data \
  -v /opt/qlabsinfo/caddy/config:/config \
  caddy:2
```

There are no `-p` mappings because host networking shares the VM's network namespace.

**Important networking detail:** With bridge networking, `127.0.0.1` inside the Caddy container means the Caddy container itself. That caused the earlier upstream `connection refused` / HTTP 502 errors. The working arrangement is Caddy with `--network host`, proxying to host `127.0.0.1:8080`.

Check Caddy:

```bash
docker ps -a --filter name=qlabsinfo-caddy
docker logs --tail 100 qlabsinfo-caddy
sudo ss -tulpn | grep -E ':80|:443'
```

## 15. End-to-end verification

Run checks in this order to isolate failures.

### A. Website container — on VM

```bash
curl -I http://127.0.0.1:8080/
```

Expected: HTTP 200.

### B. Caddy listeners — on VM

```bash
sudo ss -tulpn | grep -E ':80|:443'
docker logs --tail 100 qlabsinfo-caddy
```

Expected: Caddy listening on TCP 80 and 443.

### C. Caddy TLS and proxy — on VM

Use the domain hostname while directing the connection to localhost:

```bash
curl -I --resolve qlabsinfo.com:443:127.0.0.1 https://qlabsinfo.com
curl -I --resolve www.qlabsinfo.com:443:127.0.0.1 https://www.qlabsinfo.com
```

Expected: HTTP 200.

### D. Public connectivity — on Windows

```powershell
Test-NetConnection 129.225.94.138 -Port 80
Test-NetConnection 129.225.94.138 -Port 443
```

Expected: `TcpTestSucceeded : True`.

### E. Public URLs — on Windows

```powershell
curl.exe -I http://qlabsinfo.com
curl.exe -I https://qlabsinfo.com
curl.exe -I https://www.qlabsinfo.com
```

Expected: HTTP redirects to HTTPS; both HTTPS URLs return HTTP 200.

### F. Browser

Open:
- https://qlabsinfo.com
- https://www.qlabsinfo.com

Confirm the website loads and the browser reports a secure connection.

## 16. Troubleshooting

### Website container is down or unhealthy

```bash
docker ps -a
docker logs --tail 100 qlabsinfo-website
docker images | grep qlabsinfo
curl -I http://127.0.0.1:8080/
```

Inspect the GitHub Actions deployment log before making manual production changes.

### Caddy returns 502

```bash
curl -I http://127.0.0.1:8080/
docker logs --tail 100 qlabsinfo-caddy
docker inspect -f '{{.HostConfig.NetworkMode}}' qlabsinfo-caddy
```

Expected network mode is `host`. Verify the Caddyfile upstream is `127.0.0.1:8080`. If recreating Caddy, use the command in Section 14 and do not delete its persistent data directories.

### HTTPS cannot be reached from the internet

```bash
docker ps -a --filter name=qlabsinfo-caddy
sudo ss -tulpn | grep -E ':80|:443'
sudo iptables -L INPUT -n -v
sudo nft list ruleset
```

From Windows:

```powershell
Test-NetConnection 129.225.94.138 -Port 443
```

Check OCI ingress rules, NSGs if used, route table, Internet Gateway, public IP, and OS firewall. Do not blindly flush firewall rules or disable the firewall; make targeted, persistent changes.

### DNS points to the wrong address

```powershell
nslookup qlabsinfo.com
nslookup www.qlabsinfo.com
```

Check the GoDaddy A/CNAME records and allow for DNS propagation. Preserve email-related DNS records.

### TLS or certificate errors

```bash
docker logs --tail 200 qlabsinfo-caddy
timedatectl
sudo ss -tulpn | grep -E ':80|:443'
```

Check DNS, public reachability of ports 80/443, system time, and writable persistent Caddy storage. A direct request to `https://127.0.0.1` may fail because the certificate is issued for the domain, not the IP. Use the `curl --resolve` tests in Section 15.

### GitHub Actions deployment fails

Check the Actions run and verify:
- Workflow path and branch trigger.
- Exact repository secret names and values.
- `VM_SSH_KEY` is the correct private key.
- The matching public key is in `~/.ssh/authorized_keys`.
- `VM_KNOWN_HOSTS` contains the verified VM host key.
- VM SSH access works.
- GHCR package permissions and authentication work.

On the VM:

```bash
docker pull ghcr.io/qlabsinfo/qlabsinfo-website:latest
```

### SSH fails

From Windows:

```powershell
Test-NetConnection 129.225.94.138 -Port 22
ssh -i "$HOME\.ssh\qlabsinfo_deploy" ubuntu@129.225.94.138
```

On the VM, check:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Typical permissions: `.ssh` directory `700`, `authorized_keys` file `600`.

## 17. Useful operational commands

On the VM:

```bash
docker ps
docker ps -a
docker images
docker system df
docker logs --tail 100 qlabsinfo-website
docker logs --tail 100 qlabsinfo-caddy
docker logs -f qlabsinfo-website
docker logs -f qlabsinfo-caddy
curl -I http://127.0.0.1:8080/
sudo ss -tulpn | grep -E ':22|:80|:443|:8080'
```

On Windows:

```powershell
git status
git pull origin main
git add .
git commit -m "Describe the change"
git push origin main
nslookup qlabsinfo.com
Test-NetConnection 129.225.94.138 -Port 443
curl.exe -I https://qlabsinfo.com
curl.exe -I https://www.qlabsinfo.com
```

## 18. Security and maintenance

- Restrict SSH ingress to trusted source IPs.
- Keep public TCP ports 80 and 443 open for the website.
- Do not expose the website container directly on public port 8080.
- Store private keys and tokens in GitHub Secrets or protected VM files.
- Never commit credentials, private keys, or token files.
- Preserve Caddy's `/data` directory so certificate state survives container replacement.
- Preserve GoDaddy MX, SPF, DKIM, and DMARC records.
- Review firewall rules before changing them; do not flush all rules as a shortcut.
- Monitor GitHub Actions after deployments and keep the VM and images updated.

## 19. Setup checklist

- [ ] GitHub repository cloned and source reviewed.
- [ ] OCI Ubuntu VM provisioned with public IP.
- [ ] Docker installed and working.
- [ ] SSH access verified.
- [ ] Dedicated deployment SSH key configured.
- [ ] GitHub Actions repository secrets configured.
- [ ] GHCR image access configured.
- [ ] GoDaddy A and CNAME records configured.
- [ ] OCI ingress allows TCP 80 and 443.
- [ ] VCN route table sends `0.0.0.0/0` to the Internet Gateway.
- [ ] Website responds on `127.0.0.1:8080`.
- [ ] Caddy runs with host networking.
- [ ] Certificates issued for both domain names.
- [ ] Public port checks succeed.
- [ ] Both HTTPS URLs return HTTP 200.
- [ ] Website loads in a browser with a valid secure connection.

## 20. Glossary

| Term | Meaning |
|---|---|
| Repository | Project source code and its Git history |
| Git | Version control system |
| GitHub Actions | GitHub automation and CI/CD service |
| CI/CD | Continuous Integration and Continuous Delivery/Deployment |
| Docker image | Packaged application and runtime configuration |
| Container | Running instance of an image |
| GHCR | GitHub Container Registry |
| OCI | Oracle Cloud Infrastructure |
| VCN | Virtual Cloud Network |
| Ingress rule | Rule controlling incoming network traffic |
| Route table | Rules that direct network traffic |
| DNS | System mapping domain names to IP addresses |
| Reverse proxy | Service that forwards requests to another service |
| TLS/HTTPS | Encrypted browser-to-server communication |
| Nginx | Web server serving the static website |
| Caddy | Web server/reverse proxy with automatic HTTPS |

## Production links

- Website: https://qlabsinfo.com
- Alternate domain: https://www.qlabsinfo.com
- Source repository: https://github.com/qlabsinfo/qlabsinfo-website

This README documents the QLabsinfo deployment setup. Before reusing it elsewhere, replace environment-specific values such as public IPs, secret names, paths, and firewall rules with the target environment's values.
