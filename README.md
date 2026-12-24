# Homelab

Kubernetes homelab: a k3s cluster on a Minisforum mini PC (control plane), 4x Raspberry Pi
worker nodes, and a Dell laptop worker, provisioned with Ansible and managed with
GitOps via Argo CD. Blocky, running in the cluster, is the DNS and ad-blocking
server for the homelab LAN.

## Hardware

| Host | Role | OS | Arch |
|---|---|---|---|
| `arch-mini` | k3s control plane | Arch Linux | x86_64 |
| `pi-node-1` … `pi-node-3` | k3s workers | Debian 13 (Raspberry Pi 5, 8 GB) | arm64 |
| `pi-node-4` | k3s worker | Debian 13 (Raspberry Pi 4, 2 GB) | arm64 |
| `dell-node` | k3s worker | Debian 13 (Dell Inspiron 15 5579, 32 GB, USB Ethernet) | x86_64 |

## Network

```
Pis, dell-node ──eth──▶ switch ◀──eth── arch-mini ──Wi-Fi──▶ home router ──▶ internet
                                            ▲
                               phone ──Tailscale SSH (port 22 only)
```

- The homelab LAN is `192.168.8.0/24` on a plain switch. It has no DHCP server:
  every node has a static address, set by Ansible from `ansible_host` in
  `ansible/inventory.ini` (`ansible/roles/lan_route` on the Pis,
  `ansible/roles/common` on arch-mini).
- `arch-mini` is the LAN's internet gateway: its Wi-Fi joins the home network and
  it NATs `192.168.8.0/24` out through it (`ansible/roles/gateway`). The other
  nodes route via `192.168.8.130`. Wi-Fi power saving is off on arch-mini, since
  every packet the cluster sends to the internet crosses that link.
- The Pis resolve names through Blocky (`192.168.8.201`), then `1.1.1.1` when the
  cluster is down. arch-mini uses the home router's DNS.
- k3s is pinned to the LAN address `192.168.8.130` (`/etc/rancher/k3s/config.yaml`),
  not the Wi-Fi one.
- `make network` applies just these settings, without the rest of `site.yml`.

## Host security (arch-mini)

arch-mini is the only node connected to the home network, so it carries the
host-level controls:

- Firewall: an nftables chain (`ansible/roles/gateway`, table `homelab_fw`) runs
  before kube-proxy, so it also covers NodePorts and LoadBalancer ports. New
  connections are accepted only from an allowlist of interfaces: loopback, the
  homelab LAN, and the pod network. Every other interface, including the Wi-Fi
  uplink, the VPN, and any interface added later, gets replies and ping only. The
  tailnet (`tailscale0`) may open TCP 22 and nothing else.
- Remote access: Tailscale SSH from my own devices, in check mode (re-authenticate
  with the identity provider every 12 hours). The tailnet policy is
  `tailscale/policy.hujson`: deny by default, port 22 only, new devices need
  approval. Paste it into the Tailscale admin console after editing it.
- sudo asks for a password, so the `make site`, `make network`, and
  `make playbook` targets prompt for it (`--ask-become-pass`).
- The NFS server is off, and Rancher's Service is `ClusterIP`, reachable only
  through Traefik's `lan-only` allowlist.

## Stack

| Layer | Tool | Where |
|---|---|---|
| Node provisioning | cloud-init + Ansible | `cloud-init/`, `ansible/` |
| LAN gateway | arch-mini NAT (nftables) + static addresses and routes | `ansible/roles/gateway`, `ansible/roles/lan_route` |
| Kubernetes | k3s (traefik ingress, servicelb disabled) | `ansible/roles/k3s_*` |
| GitOps | Argo CD (app-of-apps) | `bootstrap/`, `apps/` |
| LoadBalancer IPs | MetalLB (L2) | `apps/metallb*.yaml`, `infra/metallb/` |
| Ingress & allowlist | Traefik + `lan-only` IPAllowList | `apps/traefik-middleware.yaml`, `infra/traefik/` |
| Certificates | cert-manager | `apps/cert-manager.yaml` |
| Remote access | Tailscale SSH (deny-by-default policy) | `tailscale/policy.hujson` |
| Cluster UI | Rancher | `apps/rancher.yaml` |
| Object storage | Garage (S3-compatible, on dell-node) | `apps/garage.yaml` |
| Database | PostgreSQL 18 via CloudNativePG (one `Cluster`, `pg`) | `apps/cloudnative-pg.yaml`, `apps/postgres.yaml`, `infra/postgres/` |
| ML tracking | MLflow (backed by Garage S3) | `apps/mlflow.yaml` |
| LLM serving | llama.cpp (Qwen4-35B-A3B IQ4_XS, CPU, on dell-node) | `apps/llama-cpp.yaml`, `infra/llama-cpp/` |
| Chat UI | Open WebUI (`chat.internal`, on dell-node) | `apps/open-webui.yaml` |
| DNS & ad-blocking | Blocky (2 replicas, MetalLB `192.168.8.201`) | `apps/blocky.yaml`, `infra/blocky/` |

## Bootstrap Runbook

Everything below happens exactly once. After step 5, the cluster state is
whatever is in this repo's `apps/` and `infra/` directories on `main`.

### 1. Flash the Pis

Flash Raspberry Pi OS (64-bit, Debian 13) with Raspberry Pi Imager, using
`cloud-init/user-data.yaml` for first-boot config (hostname per node, user,
SSH key). The LAN has no DHCP server, so give each new Pi a static address in
the `192.168.8.0/24` range below `.200` at first boot (for example with a
cloud-init `network-config`), and record it in
`ansible/inventory.ini`. `make network` then manages the address from there.

### 2. Verify connectivity

```bash
make ping
```

### 3. Provision the cluster

```bash
make site        # base config + k3s server on arch-mini + agents (asks for sudo password)
make kubeconfig  # copy kubeconfig locally
kubectl get nodes -o wide
```

### 4. Install Argo CD

```bash
make argocd
make argocd-password   # initial admin password
kubectl -n argocd port-forward svc/argocd-server 8080:80
```

### 5. Hand control to GitOps

```bash
make root-app
```

The root Application watches `apps/` in this repo; every manifest there
becomes a managed app. From here on, cluster changes are pull requests.

Argo CD doesn't manage the root Application itself, so nothing restores its
settings if they drift. If `root` shows OutOfSync after a merge and never syncs,
check that auto-sync is still on
(`kubectl get application root -n argocd -o jsonpath='{.spec.syncPolicy}'`) and
run `make root-app` again to restore it from `bootstrap/root-app.yaml`.

## Repo Structure

```
├── Makefile                  # ping / site / network / kubeconfig / argocd / root-app
├── cloud-init/
│   └── user-data.yaml        # Pi first-boot template
├── ansible/
│   ├── inventory.ini         # control_plane + workers
│   ├── group_vars/all.yml    # k3s version pin
│   ├── site.yml              # full-cluster provisioning
│   ├── network.yml           # gateway + LAN routes + k3s node address
│   └── roles/
│       ├── common/           # swap off, hostnames, worker Wi-Fi off, Pi cgroup flags,
│       │                     # arch-mini static LAN address, NFS off, sudo password
│       ├── gateway/          # arch-mini NAT, firewall allowlist, Wi-Fi power save off
│       ├── lan_route/        # Pi static addresses + DNS, route via arch-mini
│       ├── k3s_server/       # k3s config, install + join token
│       └── k3s_agent/        # workers join the cluster
├── bootstrap/                # applied once, by hand
│   ├── argocd/values.yaml
│   └── root-app.yaml         # app-of-apps entry point
├── tailscale/
│   └── policy.hujson         # tailnet policy, pasted into the admin console
├── apps/                     # Argo CD Applications (one file per app)
│   ├── blocky.yaml
│   ├── cert-manager.yaml
│   ├── cloudnative-pg.yaml
│   ├── garage.yaml
│   ├── llama-cpp.yaml
│   ├── metallb.yaml
│   ├── metallb-config.yaml
│   ├── mlflow.yaml
│   ├── open-webui.yaml
│   ├── postgres.yaml
│   ├── rancher.yaml
│   └── traefik-middleware.yaml
└── infra/                    # raw manifests / values referenced by apps
    ├── blocky/               # kustomize: Deployment, Service, PDB + config.yml
    ├── llama-cpp/
    ├── metallb/
    │   └── ipaddresspool.yaml
    ├── postgres/             # kustomize: CNPG Cluster
    └── traefik/
        ├── ip-allowlist.yaml
        └── traefik-config.yaml
```

## DNS (Blocky)

Blocky runs as two replicas on separate Pis behind the MetalLB IP
`192.168.8.201` (UDP and TCP 53). Its whole config is `infra/blocky/config.yml`;
kustomize turns it into a ConfigMap whose name includes a hash of the file, so
editing it and merging rolls the pods.

- Upstreams: Quad9 and Cloudflare over DNS-over-TLS, by IP.
- `*.internal` answers with Traefik's IP (`192.168.8.200`).
- Ad-blocking applies to clients outside the homelab LAN. Nodes (`192.168.8.0/24`)
  and pods (`10.42.0.0/16`) are never blocked, so a list can't break image pulls.

The Pis list `1.1.1.1` as their second DNS server, so they can still resolve
names and pull images when the cluster is down.

## Open WebUI

Chat UI at `http://chat.internal` (add `192.168.8.200 chat.internal` to `/etc/hosts`),
backed by the llama.cpp server in the `llm` namespace. Before the first sync, create
its session-signing key by hand (not stored in git):

```bash
kubectl -n llm create secret generic open-webui-secret \
  --from-literal=secret-key="$(openssl rand -hex 32)"
```

The first account created becomes admin. Its PVC (users, chats, settings) is
excluded from Argo CD pruning.

## Postgres (CloudNativePG)

The CloudNativePG operator (`cnpg-system`) runs one Postgres 18 `Cluster`, `pg`,
in the `postgres` namespace. It has a single instance pinned to arch-mini, with
its data on a 20 Gi `local-path` volume. The operator creates the pod, PVC,
Services, and Secrets from `infra/postgres/cluster.yaml`.

- Apps connect to `pg-rw.postgres.svc:5432`, never a pod or node IP.
- `initdb` created the `mlflow` database, owned by the `mlflow` role. Its
  credentials, including a ready-made `uri`, are in the `pg-app` Secret.
- Each new app gets its own database and role in this same `Cluster`.
- From a laptop: `kubectl -n postgres port-forward svc/pg-rw 5432`.
- Rancher installs several other kinds named `Cluster`, so
  `kubectl get cluster -n postgres` finds nothing. Use the full name:
  `kubectl get clusters.postgresql.cnpg.io -n postgres`.
- The operator chart's CRDs are too large for client-side apply, so
  `apps/cloudnative-pg.yaml` sets `ServerSideApply=true`.

There are no backups yet. Deleting the `Cluster`, or removing
`infra/postgres/cluster.yaml` from git (Argo CD prunes it), deletes the PVC and
the data with it.

## Adding an App

Drop a new Argo CD `Application` manifest in `apps/` (helm chart or a path
in this repo) and merge — the root app picks it up automatically.

## Next Steps

- [ ] kube-prometheus-stack (Grafana + Prometheus) — mind Pi RAM limits
- [ ] Storage: NFS provisioner or Longhorn (prefer SSD-backed nodes over SD cards)
- [ ] sealed-secrets or SOPS for secrets in git
- [ ] Renovate to keep chart versions in `apps/` current
- [ ] Postgres backups to Garage (Barman Cloud plugin), off-node copy, and a tested restore
- [ ] Move MLflow's backend from SQLite to Postgres so it can run on any Pi
