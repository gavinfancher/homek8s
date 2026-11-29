# The app standard, and the plan to move every app to it

Written 2026-11-27. Status: **planned, nothing moved yet.**

## The standard

Every app I write is **one image**: FastAPI serves the API under `/api` and the built frontend at `/`.

| Piece | Choice |
|---|---|
| Image | One per app. A node stage builds the frontend, then python-slim + uv, non-root, read-only root filesystem. nextup's `Dockerfile` is the reference. |
| Frontend | Static files only. New apps: Vite + React + TypeScript, plain SPA. Existing plain HTML/JS frontends (easydocs, homecloud) stay as they are. |
| Backend | FastAPI + uv. API routes under `/api`, then the frontend: a file if it exists, else the page (SPA fallback). |
| Pod | `replicas: 1`, `strategy: Recreate`, tolerations of 30s for `unreachable` / `not-ready` (below). |
| State | Nothing kept in the pod. Postgres on `postgres.ad.gavinf.com`, files in R2. `/tmp` caches are fine. |
| Schema | New apps: Alembic, run by an Argo Sync-hook Job (typetest's `migrate-job.yaml`). Existing `init_schema()` at startup stays until that app's next schema change. |
| Health | `/healthz` never touches the database; `/readyz` does. |
| Internal app | Ingress host `<app>.ui.gavinf.com`. Caddy hands it to Traefik; nothing else to set up. |
| Public app | cloudflared → the same one image, on one hostname (`<app>.gavinf.com`). No Cloudflare Pages, no `-api` hostname, no CORS. |

**Exceptions:** wishly (stays split: Pages + API, 3 replicas; it sends reminders on a schedule and has to
stay up through deploys) and vendor images (speedtest, Argo CD, Grafana: run as shipped, only the pod
settings apply).

### Why one replica and Recreate

`homelab/ansible/os-upgrade.yml` patches every host at once, so a second replica doesn't keep an app up
during patching: the whole cluster reboots together. With one replica and `Recreate`, only one version
ever runs, which removes three problems at once:

- old and new code against the same schema (no expand/contract rules needed)
- a browser loading `index.html` from one pod and a hashed asset from another (404)
- a scheduled job firing once per pod

The price is a few seconds of downtime per deploy.

### Faster replacement when a node dies

By default a pod on a silent node is evicted after about 40s + 300s. These bring it to about 40s + 30s,
then the new pod's start:

```yaml
      tolerations:
        - { key: node.kubernetes.io/unreachable, operator: Exists, effect: NoExecute, tolerationSeconds: 30 }
        - { key: node.kubernetes.io/not-ready,   operator: Exists, effect: NoExecute, tolerationSeconds: 30 }
```

They go on every Deployment, cloudflared's too: a public app is down if either its pod or its tunnel
pod is. They only work because nothing is pinned to a node (no `local-path` volumes in these apps).

### No JavaScript on the server, ever

**JavaScript runs in the browser only.** Every server process is Python. Node is allowed at build time
(`npm ci`, `vite build` in the image's first stage) and never at run time: no Node servers, no SSR, no
Express, no server actions, no Cloudflare Worker code.

The test: **if `npm run build` produces a folder of files, it fits. If it produces a server you have to
start with `node`, it doesn't.**

Next.js (and Nuxt, SvelteKit, Remix / React Router in framework mode, Astro with an SSR adapter) is a
*server* framework. Its main features run JavaScript on a server for every request: server-side
rendering, server components, route handlers and server actions, middleware, image optimization,
incremental regeneration. That needs a Node process running in production, and FastAPI can't be it.

So a Next.js frontend would mean:

- **Two server processes, two languages.** A Node server and a Python server, so two containers (or
  a process supervisor in one, which hides crashes from Kubernetes). That's the split this standard
  exists to avoid: two images to build, two to keep in step, two to move when a node dies.
- **Two backends.** Next's route handlers and server actions make it easy to put logic, and database
  calls, in the frontend server as well. Then "where does this live?" has two answers.
- **Requests go through two hops.** Browser → Next server → FastAPI, with auth to pass along at each step.

Next.js can export static files (`output: 'export'`), but that turns off every server feature above.
What's left is a React SPA, which is what Vite builds more simply.

What server rendering buys (search engines see the content, a faster first paint on a slow phone)
matters for public content pages. Every app here is behind a sign-in or on the tailnet, so neither
matters. The one place it would, the public landing page and docs, is gavinf-dash, already static
Astro on Cloudflare.

Astro is fine as long as it stays in its default static mode. SvelteKit with `adapter-static` and
React Router in SPA mode are fine for the same reason.

The rule is for new work. What already exists (gavinf-dash's `worker.js`) stays as it is.

## Where each app is today

| App | Today | Gap to the standard |
|---|---|---|
| nextup | one image, 1 replica, Recreate, internal | tolerations only |
| typetest | **two images** (nginx web ×2, api ×2), RollingUpdate, internal; `typetest-api` tag is still `unbuilt` | merge into one image, pod settings |
| homecloud | **moved 2026-11-28:** one image, internal at `homecloud.ui.gavinf.com`, Recreate, 30s tolerations | Cloudflare cleanup (tunnel, DNS, Worker) |
| easydocs | **moved 2026-11-29:** one image, internal at `easydocs.ui.gavinf.com`, Recreate, 30s tolerations; profiles instead of sign-in | none |
| speedtest | vendor image, 1 replica, RollingUpdate (default), applied by hand | pod settings only |
| wishly | Pages + API, 3 replicas, RollingUpdate | public for now; plan to move it internal in wishly `docs/internal-plan.md` |
| dash | **moved 2026-11-29** from gavinf-dash: static page at `dash.ui.gavinf.com` (homelab `dash/`, applied by hand) | none |

easydocs and homecloud already serve their own pages in local dev (`STATIC_DIR` in both `main.py`), so
most of the code exists. Their pages already call the API by `/api/...` paths, prefixed by a `config.js`
base URL that will become empty.

## The plan

Order: least risk first. Internal apps before public ones, the smaller public app before the bigger one.
Each step is its own commit (or PR) in that app's repo, and is done when its checks pass.

### 0. Clean up first (homek8s, homelab)

- [ ] Delete `homek8s/init/ansible/os-upgrade.yml` (`serial: 1`); `homelab/ansible/os-upgrade.yml`
      (parallel) is the one in use.
- [ ] Fix the homek8s README: the "What broke" entry about `serial: 1`, the Day-2 "reboots one at a time"
      row, and the "Drain a worker" row.

### 1. speedtest (homelab, by hand)

- [ ] `strategy: { type: Recreate }` and the tolerations in `speedtest/speedtest.yaml`, then
      `kubectl apply -f speedtest/speedtest.yaml`.
- **Check:** `kubectl -n speedtest get deploy speedtest -o jsonpath='{.spec.strategy.type}'` → `Recreate`,
  and https://speed.ui.gavinf.com runs a test.

### 2. nextup

- [ ] Add the tolerations to `deploy/k8s/app.yaml`.
- **Check:** after Argo syncs, `kubectl -n nextup get pod -o yaml | grep -A1 tolerationSeconds` shows 30.

### 3. typetest: two images into one

- [ ] One `Dockerfile` at the repo root: stage 1 builds `web/` (`npm ci && npm run build`), stage 2 is
      today's `api/Dockerfile` plus `COPY --from=web /app/dist /app/web-dist`.
- [ ] In the API: after the routers, the SPA catch-all (nextup's `web.py`, the "built frontend" block),
      reading `TYPETEST_WEB_DIST`. Hashed `/assets/*` get `immutable`; `index.html` gets `no-cache`.
      Check the API's routes are all under `/api` first.
- [ ] `deploy/k8s`: delete `app.yaml` (the nginx Deployment and Service); `api.yaml` becomes the one
      Deployment (`replicas: 1`, Recreate, tolerations); the Ingress has one path, `/`; the migrate Job
      uses the same image; update `networkpolicy.yaml` for the single pod.
- [ ] CI: build one image, `ghcr.io/gavinfancher/typetest`; the release step bumps one tag.
- [ ] Delete `web/Dockerfile`, `web/docker/nginx.conf`, `api/Dockerfile`.
- **Check:** https://typetest.ui.gavinf.com loads, a test result saves and shows up on another device,
  a hard refresh on a deep link (any client-side route) doesn't 404, `kubectl -n typetest get pods` shows
  one app pod.

### 4. homecloud: done differently (2026-11-28)

Moved **internal** instead of onto one public hostname: one image, Ingress at `homecloud.ui.gavinf.com`, no
tunnel, no CORS, and a new dashboard UI. What's left is Cloudflare cleanup (destroy the tunnel and its DNS
record, delete the `homecloud` Worker, delete `TUNNEL_TOKEN` from Infisical). The steps below were the
public plan and are kept for easydocs, which follows them.

#### (original plan) homecloud: public, onto one hostname

Code (deployable before the cutover, nothing changes for users yet):

- [ ] Image: build context the repo root; `COPY frontend/static` into it; set `HOMECLOUD_STATIC_DIR`.
      The local-dev block in `main.py` becomes the production one.
- [ ] `config.js` in the image: `window.HOMECLOUD_API = ''` (same-origin).
- [ ] `deploy/k8s/api.yaml`: `replicas: 1`, Recreate, tolerations. Tolerations on `cloudflared.yaml` too.
- [ ] Tunnel (`infra/terraform/tunnel.tf`): add `homecloud.gavinf.com → the homecloud Service` to the
      ingress list, above the `-api` rule. Keep the `-api` route for now.
- **Check before cutover:** `kubectl -n homecloud port-forward svc/homecloud 8000` → http://localhost:8000
  shows the pages, sign in works.

Cutover (a few minutes of downtime; do it when no VM is provisioning):

- [ ] In Cloudflare, remove the Worker `homecloud`'s custom domain `homecloud.gavinf.com`.
- [ ] Terraform: a `cloudflare_dns_record` for `homecloud` → the tunnel, `terraform apply`.
- **Check:** https://homecloud.gavinf.com loads from the cluster (the response has no `cf-worker`
  header, and `kubectl -n homecloud logs deploy/homecloud` shows the request), sign in, start and stop a
  VM, open a log. Already signed-in browsers stay signed in: the origin didn't change, so the
  localStorage token is still there.
- **Back out:** delete the DNS record, re-add the Worker's custom domain. The Worker isn't deleted until
  the cleanup step.

Cleanup (a week later):

- [ ] Drop `HOMECLOUD_CORS_ORIGINS` and the CORS middleware; drop the `-api` route and DNS record.
- [ ] Delete the Worker, `frontend/wrangler.jsonc`, `config.production.js`, the Workers Builds project.
- [ ] README: the diagram becomes `browser ──► homecloud.gavinf.com ── tunnel ──► homecloud`.

### 5. easydocs: done differently (2026-11-29)

Moved **internal** like homecloud, not onto a public hostname: one image at `easydocs.ui.gavinf.com`, no tunnel,
no CORS, no Worker, and no sign-in: you pick a profile, kept in a cookie. R2's CORS rule now allows the `.ui`
origin. The steps below were the public plan, kept for the record.


Same steps, with `EASYDOCS_STATIC_DIR` and `window.EASYDOCS_API`. Two differences:

- **Page routes:** `_redirects` maps 9 URLs to 4 pages; `main.py`'s local-dev block already does the same.
  Diff the two before cutover so no route is lost (`/docs/*`, `/admin/edit/*`, the admin tabs).
- **R2 uploads:** the bucket's CORS rule allows `https://easydocs.gavinf.com`, the origin the pages are
  still served from, so it doesn't change. **Check:** upload an image in the editor and see it in a doc.
- **Sign-in throttle:** it reads the visitor's address from cloudflared's forwarded headers, the same as
  today. **Check:** a wrong password still counts against the right IP (`kubectl logs`).

### 6. Write it down (homek8s)

- [ ] README's app table and diagram: homecloud and easydocs at one hostname each, typetest one pod.
- [ ] Link this doc from the README's design choices.
- [ ] Later: a GitHub template repo (`app-template`) made from nextup's image and these deploy files,
      so the next app starts on the standard.

## Not in this plan

- **wishly:** stays split and at 3 replicas, on purpose (see Exceptions).
- **Moving easydocs and homecloud to Vite:** not needed. Their frontends are static files already, which
  is all the standard asks.
- **Alembic for easydocs, homecloud, nextup:** when each next changes its schema.
- **gavinf-dash:** done 2026-11-29. The dashboard is `dash.ui.gavinf.com` (homelab `dash/`); `gavinf.com` is a
  301 to gavinfancher.com; `dash.gavinf.com` and `auth.gavinf.com` are gone.
- **What's lost by leaving Pages:** the public pages now depend on the homelab being up. Cloudflare
  still caches `.js` / `.css` through the tunnel by default, but not HTML, so a homelab outage means
  the sign-in page is down too. For these two apps that's fine: the API was already down whenever
  the homelab was.
