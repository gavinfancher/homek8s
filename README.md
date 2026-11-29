# homek8s

The Kubernetes cluster that runs my self-hosted apps. Three Ubuntu nodes running k3s (a control plane and two workers), built by
Ansible, deployed with GitOps through Argo CD, with real TLS from Let's Encrypt and secrets pulled
from Infisical, so no secret values live in git. Nothing on it is reachable from the internet
except through outbound Cloudflare Tunnels.

What runs on it today:

| App | What it is | Reached at |
|---|---|---|
| [wishly](https://github.com/gavinfancher/wishly) | yearly email reminders. API, 3 replicas spread across the workers | wishly.dev (Cloudflare Tunnel) |
| [easydocs](https://github.com/gavinfancher/easydocs) | self-hosted markdown docs with a web editor | easydocs.gavinf.com (Cloudflare Tunnel) |
| [homecloud](https://github.com/gavinfancher/homecloud) | dashboard that creates and manages VMs on my Proxmox host | homecloud.ui.gavinf.com (LAN / Tailscale) |
| [pg-backup](https://github.com/gavinfancher/homelab/tree/main/postgres/backup) | CronJob: dumps the homelab Postgres to S3 every 2h (being set up) | nothing, outbound to S3 only |
| [nextup](https://github.com/gavinfancher/nextup) | job-application tracker with a LaTeX editor | nextup.ui.gavinf.com (LAN / Tailscale) |
| [speedtest](https://github.com/gavinfancher/homelab/tree/main/speedtest) | browser speed test to the homelab (applied by hand, not Argo) | speed.ui.gavinf.com (LAN / Tailscale) |
| [typetest](https://github.com/gavinfancher/typetest) | typing trainer (static web build; data stays in the browser) | typetest.ui.gavinf.com (LAN / Tailscale) |
| Argo CD, Grafana | operations | argocd. / grafana.ui.gavinf.com (LAN / Tailscale) |

## How it fits together

```
                      ┌──────────── GitHub ─────────────┐
                      │ app repos ──Actions──► GHCR      │
                      │ deploy/ manifests (image tag     │
                      │ bumped by CI on every build)     │
                      └──────────────┬───────────────────┘
                                     │ Argo CD polls, applies, prunes, reverts hand edits
                                     ▼
 ┌─────────────────────────── k3s cluster (10.0.4.0/24) ───────────────────────────┐
 │  k8s-cp  10.0.4.20   control plane, tainted: runs no app pods                   │
 │  k8s-w1/w2  .21-.22   6 CPU / 32 GB each, all app pods                          │
 │                                                                                 │
 │  Argo CD ─────────────► wishly · easydocs · homecloud · nextup · typetest       │
 │  Traefik (2 replicas, one per node) ── *.ui.gavinf.com via Caddy, wildcard TLS  │
 │  cert-manager ── DNS-01 via Cloudflare API ──► Let's Encrypt                    │
 │  Infisical operator ── outbound HTTPS ──► Infisical Cloud ──► k8s Secrets       │
 │  cloudflared (per public app) ── outbound only ──► Cloudflare ──► the internet  │
 │  kube-prometheus-stack ── Prometheus, Alertmanager, Grafana                     │
 └─────────────────────────────────────────────────────────────────────────────────┘
        ▲ kubectl over Tailscale                ▲ *.ui.gavinf.com → Caddy (10.0.4.61), which
        │ (cp's Tailscale IP is in the cert)    │ hands k8s names to Traefik on .21/.22/.20
```

Design choices, and why:

- **k3s, not kubeadm.** One binary, comes with Traefik and a Helm controller, and runs well on
  small machines. The control plane VM has 1 vCPU and 4 GB.
- **The control plane is tainted `CriticalAddonsOnly`**, so a busy app can't starve the API server.
- **GitOps with Argo CD.** Every app's manifests live in its own repo under `deploy/`. CI builds
  the image, pushes it to GHCR, and commits the new tag. Argo notices and rolls it out. A
  `kubectl edit` by hand gets reverted (`selfHeal`), so git is always what's running.
- **No inbound ports.** Public apps use a Cloudflare Tunnel: `cloudflared` pods connect *out* to
  Cloudflare, so my home router forwards nothing. Internal tools are only on the LAN and Tailscale.
- **Internal names are `*.ui.gavinf.com`, through Caddy.** DC01's `ui.gavinf.com` zone sends every name to
  the Caddy VM (homelab `caddy/`), which serves non-k8s UIs itself and hands every other name to Traefik. So a
  new internal app only needs an Ingress host `<name>.ui.gavinf.com`: no DNS record. Caddy tries the workers
  first and the control plane last, so rebooting one node doesn't take the sites down. (Until 2026-11-25 the
  names were `*.k8s.ad.gavinf.com`, DNS straight to the control plane.)
- **TLS via DNS-01.** Let's Encrypt can't reach a private cluster over HTTP, so cert-manager
  proves ownership with a TXT record in Cloudflare. One wildcard cert (`*.ui.gavinf.com`) covers every
  internal app; Caddy verifies it when it connects. Details: [docs/tls.md](docs/tls.md).
- **Secrets in Infisical Cloud, not in git or in the cluster.** If the cluster ran its own secret
  store, a rebuild would depend on an app inside the cluster being up. Details: [docs/secrets.md](docs/secrets.md).

## Repo layout

```
init/ansible/         playbook.yml: bare Ubuntu nodes → working cluster + local kubeconfig
                      os-upgrade.yml, tailscale-upgrade.yml: patching across the homelab
init/cp, init/wn/     the k3s configs the playbook templates, as plain files for reference
infra/                cluster add-ons, applied by hand (not managed by Argo yet)
  cert-manager/         HelmChart + Let's Encrypt staging/prod ClusterIssuers
  traefik/              2 replicas, HTTP→HTTPS redirect, wildcard Certificate + default TLSStore
  infisical/            secrets operator HelmChart
  argocd/               Argo's ingress, one Application per app in this repo, and Entra ID
                        login (oidc-secret.yaml + patches/, see docs/argocd-sso.md)
  monitoring/           Grafana dashboards as ConfigMaps (dashboard-vitals.yaml: the homek8s vitals board)
docs/                 tls.md, secrets.md, argocd.md, argocd-sso.md, manual-install.md (the by-hand version)
```

## Rebuild from scratch

The order matters: each step needs the one before it. Steps marked **(manual)** aren't in git yet;
see [Known gaps](#known-gaps).

1. **Nodes.** Four Ubuntu machines with fixed IPs (DHCP reservations) matching
   `init/ansible/inventory.ini`. Run [pixie](https://github.com/gavinfancher/pixie)'s playbook first:
   it sets hostnames and joins every node to Tailscale, which the control plane's cert needs.
2. **Cluster.**
   ```sh
   cd init/ansible && ansible-playbook playbook.yml
   kubectl get nodes          # 4 Ready
   ```
   This turns swap off, installs k3s on the control plane, joins the workers with its token, and
   writes `~/.kube/config` pointing at the control plane's Tailscale IP (the old one is backed up).
3. **DNS.** Nothing cluster-specific: DC01's `ui.gavinf.com` zone (`*` → Caddy, 10.0.4.61) and the Caddy VM come
   from homelab `caddy/` and ad-at-home `docs/ui-zone-https-gui.md`. Caddy already hands unknown names to Traefik.
4. **TLS.** cert-manager, the Cloudflare token secret, and the wildcard cert. Follow
   [docs/tls.md](docs/tls.md) steps 1–6 (staging first, then prod, then the redirect).
5. **Secrets.** `kubectl apply -f infra/infisical/helmchart.yaml`, then create the operator's
   login secret by hand ([docs/secrets.md](docs/secrets.md), step 3).
6. **Argo CD (manual).** Install v3.5.5 from the upstream manifest into `argocd`, then follow
   [docs/argocd.md](docs/argocd.md) and `kubectl apply -f infra/argocd/`.
7. **Monitoring (manual).** `helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack --version 92.13.1 -n monitoring --create-namespace --set 'grafana.ingress.enabled=true' --set 'grafana.ingress.hosts={grafana.ui.gavinf.com}'`
   (Grafana's admin login comes from the Secret `monitoring/grafana-admin`, made by hand.) Then
   `kubectl apply -f infra/monitoring/`: the sidecar loads the dashboards, e.g. https://grafana.ui.gavinf.com/d/homek8s-vitals.
8. **Apps.** `kubectl apply -f deploy/argocd/<app>.yaml` from each app repo. Argo does the rest.
   Each app's README lists its own one-time setup (Infisical folder, tunnel token).

What can't come from git: the Cloudflare API token, the Infisical machine identity, and each
app's tunnel token. All of them are in my password manager, and each is a single `kubectl create secret`.

## Day-2 operations

| Task | How |
|---|---|
| Patch every Linux box (not the Proxmox host) | `ansible-playbook -i tailscale.ini os-upgrade.yml`, reboots one at a time |
| Upgrade Tailscale everywhere | `ansible-playbook -i tailscale.ini tailscale-upgrade.yml` |
| Deploy an app change | push to the app repo's `main`. CI builds, bumps the tag, Argo syncs |
| Roll back a deploy | `git revert` the CI's tag-bump commit. Argo rolls back to the old image |
| Add a secret to an app | add it in Infisical **prod**. The operator syncs and restarts pods within ~60s |
| Check cert expiry | `kubectl get certificate -n kube-system`. cert-manager renews 30 days before |
| Drain a worker | `kubectl drain k8s-w2 --ignore-daemonsets --delete-emptydir-data`. Wishly's pods move to the other worker |
| What's out of sync | `kubectl -n argocd get applications`, or the Argo UI |

## What broke and how I fixed it

**cert-manager hung forever on the first certificate.** Before asking Let's Encrypt to check,
cert-manager verifies the TXT record itself, using the cluster's DNS. That goes to DC01, which is
authoritative for `ad.gavinf.com` internally and so never sees the public Cloudflare record: split
DNS. Fixed by pointing cert-manager's self-check at public resolvers
(`--dns01-recursive-nameservers-only --dns01-recursive-nameservers=1.1.1.1:53,8.8.8.8:53`).

**Infisical sync returned 404 for a folder that clearly existed.** I'd created it in the `dev`
environment, and the cluster only reads `prod`. Now the docs say to check the environment first, and
the troubleshooting table in [docs/secrets.md](docs/secrets.md) maps each error to its cause.

**New pods stuck in `CreateContainerConfigError`.** I'd pushed a Deployment that referenced a
Secret before the operator had created it. Old pods kept serving, so nothing went down, but the
rollout stalled. The fix is ordering: apply the `InfisicalSecret` and confirm it synced, *then* push
the Deployment change.

**The patch playbook would have rebooted the whole cluster at once.** `os-upgrade.yml` had no
`serial`, so Ansible's default of 5 parallel hosts would reboot the control plane and every worker
together. Added `serial: 1`, so each machine is back before the next one starts.

## Known gaps

What I'd want fixed before calling this production. These are listed in order.

- **Alerts don't reach me.** Prometheus and Alertmanager are running, but nothing routes alerts to
  a phone or inbox. In Nov 2026 a side project (`hearts`) crash-looped for 11 days, 2,400+
  restarts, before I happened to notice.
  Next: route Alertmanager to email/ntfy, starting with `KubePodCrashLooping` and `TargetDown`.
- **Monitoring has blind spots.** node-exporter doesn't run on the control plane (so the vitals board's
  node panels show the two workers), and Argo CD, cert-manager and Traefik aren't scraped (no cert-expiry or
  request-rate panels). Next: a control-plane toleration for node-exporter and ServiceMonitors for those three.
- **Not everything is in git.** Argo CD itself and kube-prometheus-stack were installed by hand, and
  `infra/` is applied with `kubectl`, not by Argo. Next: an app-of-apps root Application that owns
  `infra/`, so step 4 onwards of the rebuild becomes one `kubectl apply`.
- **No datastore backup.** k3s keeps cluster state in SQLite on the control plane. Everything
  deployed comes back from git, but persistent volumes (`local-path`, on one node's disk) have no
  backup. Next: a nightly k3s snapshot and PV backup to object storage, plus a tested restore.
- **One control plane.** Ingress no longer depends on it (Caddy load-balances across Traefik on every node),
  but the API server and Argo CD do. The internal sites now depend on the Caddy VM instead: if it's down, so
  are they (public apps on tunnels keep working).
- **Secrets aren't encrypted at rest** in the k3s datastore. Next: turn on `secrets-encryption`.
