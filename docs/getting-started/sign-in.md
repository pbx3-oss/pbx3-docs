# Sign in to the admin UI

**Open the SPA at [https://app.pbx3.com](https://app.pbx3.com)** unless you are on the [Lab Vite path](../installation/install-lab-spa.md) (`http://localhost:5173`).

PBX3 uses **one SPA** and **one reception screen**. Fill **Target**, **Email**, and **Password**, then **Sign in**. The SPA reads the Target shape. You do not pick “tenant”, “instance”, or “fleet”.

There is no chooser, no instance list, and no tenant list before login.

| Mode | Token | Used for |
|------|-------|----------|
| **Tenant / instance admin** | Sanctum (per node) | Tenants, extensions, Commit, Backup, Certificates |
| **Fleet console** | Gatekeeper session | Instances, Jobs, DIDs, Reconcile, Users |

Keep those separate (do not mix tokens). If the account requires TOTP, a second step asks for the authenticator code.

## What to type in Target

| Who | Target | Fleet field |
|-----|--------|-------------|
| **Tenant admin** | Tenant URL `https://{tenant-shortuid}.{apex}` or the bare tenant shortuid | Shown — type that fleet’s control URL |
| **Instance admin** | Instance API URL, typically `https://{instance-shortuid}.{apex}:44300/api` | Hidden |
| **Fleet admin** | Fleet / control URL | Hidden (Target **is** the fleet) |
| **Solo / singleton admin** | Instance `:44300` URL (LAN IP is fine) | Hidden |

Examples:

| Role | Target | Fleet |
|------|--------|-------|
| Golden tenant (lab) | `https://hf3zzv.pbx3.com` | `https://control.pbx3.com` |
| Golden instance | `https://08jzwn.pbx3.com:44300/api` | — |
| Fleet | `https://control.pbx3.com` | — |
| Solo / LAN | `https://192.168.1.53:44300/api` | — |

On a fleet, the tenant FQDN is the name you type. It is often **not** a public admin API (SIP goes to the SBC). After a tenant move, the same Fleet + tenant URL still sign in. The home may have changed; the tenant name does not have to.

You do **not** build or host a SPA per fleet. Attach another fleet by typing **that** fleet’s control URL.

## Tenant admin

1. Open **[https://app.pbx3.com](https://app.pbx3.com)**.
2. **Target:** tenant URL or shortuid (example `https://hf3zzv.pbx3.com`).
3. **Fleet** appears. Type the control URL (lab: `https://control.pbx3.com`). Pages may pre-fill the lab fleet; change it if this tenant belongs to another fleet.
4. Tenant admin email and password for **that** tenant.
5. **Sign in.** After success you land in **that tenant only**.

The SPA looks up **this tenant’s** current home on that fleet’s Gatekeeper, then signs in to the node. It does not show the instance name before credentials.

If Gatekeeper is down, tenant login fails. An instance admin who has the node `:44300` URL can still sign in. Calls do not need Gatekeeper.

## Instance admin (day-to-day)

Use this for a fleet home, a LAN node, or any admin who has the node API URL.

1. Open **[https://app.pbx3.com](https://app.pbx3.com)**.
2. **Target:** `https://{host-or-ip}:44300/api`  
   Examples: `https://192.168.1.53:44300/api`, `https://08jzwn.pbx3.com:44300/api`.
3. Email + password for that node’s Sanctum admin.
4. **Sign in.** The Fleet field stays hidden. No Gatekeeper call.

After login, an instance admin sees tenants **on that node**. That is node scope, not a fleet roster.

The top bar shows the connected instance.

### Solo (or any node not in the catalog)

A **LAN / localhost** home, a fresh solo install, or any singleton uses the same instance Target. No catalog, Gatekeeper, or SBC is required. See [Solo trial](solo-trial.md).

#### First visit with a lab snakeoil certificate

Until the node has a **trusted** Let’s Encrypt (or custom) cert, the browser blocks `fetch` from **app.pbx3.com** to the node even when `curl -k` works. Trust the cert **once in the same browser**:

1. Open `https://{host-or-ip}:44300/up` in a new tab (same browser profile as the SPA).
2. Accept the certificate warning (Advanced → proceed / continue to site).
3. Confirm the page returns OK / HTTP success.
4. Return to **app.pbx3.com** and sign in again with the same API URL in **Target**.

That exception is per browser (and usually per hostname/IP). After [First Let's Encrypt](../tls/first-letsencrypt.md) on a public FQDN, this step is unnecessary.

**Prefer Pages over Vite for multi-node lab.** [Vite](../installation/install-lab-spa.md) proxies `/api` to a **single** `VITE_API_PROXY_TARGET` — awkward when you hop between several PBXes during testing (restart + env change per node). **app.pbx3.com** + the instance URL in **Target** (and one snakeoil trust per host) switches targets without that. Use Vite when you are **editing the SPA** itself.

## Fleet console

1. Open **[https://app.pbx3.com](https://app.pbx3.com)**.
2. **Target:** the fleet control URL (lab: `https://control.pbx3.com`). On Lab Vite, Target `/fleet-gk` is the proxied control host.
3. Fleet email and password (not the node Sanctum password). Lab user: `fleet@pbx3.com` (password in ops secret store).
4. **Sign in.** Inventory (instances, tenants, DIDs) appears **after** fleet identity.

**Enter Fleet** after an instance login is the dual-hat path: the Fleet shell still asks for Gatekeeper email/password. Nav stays locked until that Sign in succeeds. **Exit** returns to instance mode; **Logout** ends the fleet session.

Break-glass Bearer paste is ops-only under Advanced on the Fleet gate — prefer normal fleet login.

## Lab endpoints (reference)

| Role | URL |
|------|-----|
| Shared SPA | `https://app.pbx3.com` |
| Golden tenant (lab) | `https://hf3zzv.pbx3.com` |
| Golden API | `https://08jzwn.pbx3.com:44300/api` |
| Second node | `https://bzy54n.pbx3.com:44300/api` |
| Gatekeeper | `https://control.pbx3.com` |
| SBC admin | `https://sbc.pbx3.com/admin` |
| Lab Vite (LAN only) | `http://localhost:5173` |

## Checks when login fails

See [Cannot log in](../troubleshooting/cannot-log-in.md).
