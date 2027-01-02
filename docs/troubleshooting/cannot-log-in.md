# Cannot log in

Open **[https://app.pbx3.com](https://app.pbx3.com)** and use **one** reception screen: **Target**, **Email**, **Password**, **Sign in**. How to fill Target: [Sign in](../getting-started/sign-in.md).

| Symptom | Check |
|---------|-------|
| Login page has no instance list or tenant list | Expected. Type Target yourself. There is no chooser and no pre-login catalog. |
| “Enter a tenant URL, instance API URL, or fleet URL” | Target shape is not recognised. Tenant: `{shortuid}.{apex}` or bare shortuid. Instance: `:44300` or `/api`. Fleet: control URL. |
| Fleet field missing | Fleet shows only for a **tenant** Target. Instance `:44300` / `/api` and a control URL hide it. |
| “Enter the fleet (control URL)” | Tenant Target needs **Fleet**. Lab: `https://control.pbx3.com`. |
| Tenant “Sign-in failed” | Wrong password, unknown tenant, or wrong Fleet look the same. Confirm tenant URL, Fleet control URL, and tenant admin credentials. After a tenant move, keep the same Fleet + tenant URL. |
| “Too many attempts — try again later” | Tenant lookup is rate-limited. Wait, then retry. |
| “Cannot reach the fleet…” | Gatekeeper / lookup is down. Tenant login cannot resolve the home. Instance admins can sign in with the node API URL in **Target** (`https://…:44300/api`). Calls do not need the fleet. |
| Fleet Target sign-in fails | Control URL, fleet user enabled, Gatekeeper `/health`. Fleet password is not the node Sanctum password. |
| “Cannot reach the PBX API” but `curl -k …/up` is 200 | **Snakeoil / untrusted cert:** open `https://NODE:44300/up` in the **same browser**, accept the warning, retry SPA login with the same URL in **Target**. Cloud-oriented hints (SG / SSH tunnel) in that error are often irrelevant on LAN. |
| API “Load failed” / timeout | SG **44300** (cloud); UFW allows your client; `curl -k https://NODE:44300/up` → 200; API CORS allows SPA origin (`*` is fine on lab) |
| Browser TLS warning on `/up` | Expected until [First LE](../tls/first-letsencrypt.md) or a custom cert; accept once for lab ([Sign in](../getting-started/sign-in.md#first-visit-with-a-lab-snakeoil-certificate)). Vite only if editing the SPA — one proxy target at a time |
| Solo confusion | No catalog or Fleet required. **Target** is the instance API URL on **app.pbx3.com** as in [Solo trial](../getting-started/solo-trial.md). |
| Fleet gate stuck | Gatekeeper up (`/health`); fleet user enabled; Exit then Sign in again |
| Break-glass only works | Prefer email/password; rotate/revoke pasted tokens after ops |
| Instance admin “Invalid email or password” | Node Sanctum credentials. Tenant admins sign in with the **tenant** URL + **Fleet**, not by guessing the home `:44300` URL. |

Shared SPA: `https://app.pbx3.com` · Lab gatekeeper: `https://control.pbx3.com` · golden API: `https://08jzwn.pbx3.com:44300/api` · golden tenant (lab): `https://hf3zzv.pbx3.com`.
