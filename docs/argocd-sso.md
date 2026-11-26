## argo cd login with entra id (ad accounts)

> **status (2026-11-25): not live.** The patches in `infra/argocd/patches/` aren't applied to the cluster
> (`argocd-cm` has no `url` or `oidc.config`), so Argo CD still uses its local admin login. Argo CD moved to
> `argocd.ui.gavinf.com` the same day, and this page now uses that name. When you set SSO up, the Entra app
> registration's redirect URI must be exactly `https://argocd.ui.gavinf.com/auth/callback`; if a registration
> already exists with the old `argocd.k8s.ad.gavinf.com` URI, change it there.

argo cd's login goes through microsoft entra id, and who can do what comes from **ad groups** on
DC01. log in as `gcf@ad.gavinf.com` with the ad password; being in `argocd-admins` makes you an
argo admin. no dex, argo talks oidc to entra directly. costs nothing (entra id free).

the entra side (tenant, domain, entra connect sync of the `homelab` OU) is in the ad-at-home repo:
`docs/entra-connect-gui.md`. this doc assumes that's done.

### how it fits together

```
browser ──► argocd.ui.gavinf.com ──"log in via Entra ID"──► login.microsoftonline.com
                                                                    │ user signs in with ad password
                                                                    │ (password hash synced by entra connect)
             argo-server ◄── id token: email + groups: [argocd-admins] ──┘
                 │
                 └─ argocd-rbac-cm: g, argocd-admins, role:admin  → admin in argo

DC01 (ad) ── homelab/groups/argocd-admins ──entra connect, every 30 min──► entra id group
infisical prod:/argocd CLIENT_SECRET ──operator──► Secret argocd/argocd-entra-oidc ──► argocd-cm
```

### values

| thing | value |
|---|---|
| tenant id | `14c65079-c84e-46c8-9b91-428e39e09c43` |
| app registration | `Argo CD (homek8s)`, single tenant |
| redirect uri (web) | `https://argocd.ui.gavinf.com/auth/callback` |
| groups claim | security groups, emitted as `sAMAccountName` |
| ad groups | `argocd-admins` → `role:admin`, `argocd-viewers` → `role:readonly` |
| client secret | infisical **prod** `/argocd` key `CLIENT_SECRET` |

### files

| file | what |
|---|---|
| `infra/argocd/oidc-secret.yaml` | InfisicalSecret → Secret `argocd/argocd-entra-oidc`, labeled `app.kubernetes.io/part-of: argocd` (argo ignores secrets without it) |
| `infra/argocd/patches/argocd-cm-oidc.yaml` | merge patch: `url` + `oidc.config` |
| `infra/argocd/patches/argocd-rbac-cm.yaml` | merge patch: group → role mapping, empty default policy |

the two configmaps came from the upstream install and already hold upstream data, so they're
**patched**, not applied as whole ConfigMaps. that's why they're in `patches/`, out of the way of
`kubectl apply -f infra/argocd/`.

---

### part 1: ad groups (DC01, ADUC)

1. **homelab → groups → right-click → New → Group.** name `argocd-admins`, scope **Global**,
   type **Security**. repeat for `argocd-viewers`.
2. open `argocd-admins` → **Members → Add** → `gcf`.
3. push them to entra now instead of waiting 30 min (powershell on DC01):
   ```powershell
   Start-ADSyncSyncCycle -PolicyType Delta
   ```
4. check: entra.microsoft.com → **Entra ID → Groups** shows both, source **Windows Server AD**.

### part 2: app registration (entra.microsoft.com, as the cloud admin)

1. **Entra ID → App registrations → + New registration.**
   - name: `Argo CD (homek8s)`
   - supported account types: **Single tenant only**
   - redirect uri: platform **Web**, `https://argocd.ui.gavinf.com/auth/callback`
   - **Register.**
2. on the overview page, copy **Application (client) ID**. it's not a secret; it goes in
   `infra/argocd/patches/argocd-cm-oidc.yaml` in place of `REPLACE_WITH_APPLICATION_CLIENT_ID`.
3. **Certificates & secrets → Client secrets → + New client secret.** description `argocd`,
   expiry **24 months**. copy the **Value** column right away (not "Secret ID"; the value is only
   shown once). put it straight into infisical (part 3), not in git or chat.
   - write the expiry date down. when it lapses, logins fail with `invalid_client`
     (see troubleshooting).
4. **Token configuration → + Add groups claim.**
   - tick **Security groups**.
   - under **ID**, pick **sAMAccountName**. do the same under **Access**.
   - **Add.** this makes the token say `argocd-admins` instead of a group GUID, so
     `policy.csv` reads like the names in ADUC. it only works for groups synced from ad, which
     these are.
5. **API permissions:** leave the default `Microsoft Graph → User.Read`. click **Grant admin
   consent for Default Directory → Yes**, so users don't get a consent prompt on first login.

leave **Enterprise apps → (app) → Properties → Assignment required** on **No**. assigning
*groups* to an app needs entra id p1; instead anyone in the tenant can authenticate, and argo's
rbac gives them nothing unless they're in one of the groups.

### part 3: client secret into infisical

infisical → project `k8s-test-7-nrf` → **Production** → new folder `argocd` → add secret
`CLIENT_SECRET` = the value from part 2 step 3. (check it's **Production**, not dev; see the
404 in `docs/secrets.md`.)

### part 4: cluster (run by hand, in order)

```sh
cd ~/port/projects/homek8s

# 1. the secret. wait until it reports synced before going on
kubectl apply -f infra/argocd/oidc-secret.yaml
kubectl -n argocd describe infisicalsecret argocd-entra-oidc | grep -B4 'Type:.*secrets.infisical'
kubectl -n argocd get secret argocd-entra-oidc --show-labels    # CLIENT_SECRET + part-of=argocd

# 2. after putting the real client id in the file
kubectl -n argocd patch cm argocd-cm      --type merge --patch-file infra/argocd/patches/argocd-cm-oidc.yaml
kubectl -n argocd patch cm argocd-rbac-cm --type merge --patch-file infra/argocd/patches/argocd-rbac-cm.yaml

# 3. argo-server picks up configmap changes on its own; restart to be sure
kubectl -n argocd rollout restart deploy/argocd-server
kubectl -n argocd rollout status deploy/argocd-server
```

### part 5: test

1. private window → `https://argocd.ui.gavinf.com` (lan or tailscale). there's a new
   **Log in via Entra ID** button.
2. sign in as `gcf@ad.gavinf.com`, ad password, mfa.
3. back in argo: **User Info** (left menu) shows the email and **Groups: argocd-admins**.
   applications are visible and you can sync/delete.
4. remove `gcf` from `argocd-admins` in ADUC, run the delta sync, log out and back in: the app
   list is empty. put them back.

the local `admin` login still works (break-glass, in case entra or the network is down).
`argocd-initial-admin-secret` is the original password; change it or delete that secret once sso
works.

### troubleshooting

| symptom | cause |
|---|---|
| no "Log in via Entra ID" button | `oidc.config` not applied or argo-server not restarted. `kubectl -n argocd get cm argocd-cm -o yaml` |
| entra error `AADSTS50011` redirect uri mismatch | redirect uri in the app registration isn't exactly `https://argocd.ui.gavinf.com/auth/callback`, or `url` in argocd-cm is missing/http |
| `invalid_client` / `AADSTS7000215` | wrong or expired client secret. new secret in entra → update infisical → operator syncs → restart argo-server |
| argo-server log: `config referenced '$argocd-entra-oidc:CLIENT_SECRET', but key does not exist` or secret not found | Secret not synced yet, or it's missing the `app.kubernetes.io/part-of: argocd` label |
| logged in but sees nothing, **User Info** shows no groups | groups claim not added (part 2 step 4), or the user isn't in the group / sync hasn't run |
| groups show as GUIDs | groups claim set to Group ID, not sAMAccountName. either change it, or use the GUIDs in `policy.csv` |
| `AADSTS50105` user not assigned | **Assignment required** was turned on. turn it off (group assignment needs p1) |
| new group membership not taking effect | ad → entra sync (up to 30 min, or force a delta), then log out and in; the token is cached until then |

### later

- **cli sso** (`argocd login argocd.ui.gavinf.com --sso`): add a **Mobile and desktop
  applications** redirect uri `http://localhost:8085/auth/callback`, turn on **Allow public client
  flows**, and add `cliClientID` to `oidc.config`.
- same pattern for **grafana** (`auth.azuread` in grafana's config, same groups claim).
- once argo manages `infra/` (known gaps in the README), these patches become part of that app.
