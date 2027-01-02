# SPA catalog URL and Pages CORS

## Production model

- **One shared admin SPA:** **[https://app.pbx3.com](https://app.pbx3.com)** (GitHub Pages for `pbx3-oss/pbx3spa`). Operators and builders do **not** deploy their own SPA.
- Instances remain **API-only** (`:44300`).
- Sign-in is **one reception screen**. Attach a fleet by its **Gatekeeper / control** URL, not by a public S3 catalog JSON URL. Tenant login uses a **point lookup** on that fleet’s Gatekeeper.
- Each Gatekeeper must CORS-allow origin **`https://app.pbx3.com`**. Each node API must allow the same origin.

Lab / Golden may still serve `catalog/*.json` for operators. The SPA login screen does **not** fetch `instance-index.json` or `tenant-home.json`. Production fleets keep catalog objects private; Gatekeeper reads them with its IAM. See [Sign in](../getting-started/sign-in.md).

## Checklist (every fleet / node)

1. **Gatekeeper** CORS: include `https://app.pbx3.com` (and `http://localhost:5173` if you use Lab Vite).
2. **Each** node API CORS: same SPA origin + `Authorization` (lab nodes often allow `*`).
3. Solo trial: no catalog or Gatekeeper required — instance API URL only ([Rule 6 / Solo trial](../getting-started/solo-trial.md)).
4. Bucket CORS for browser `GET` of `catalog/*` is **not** the login path. Keep bucket CORS if operators or other tools still read objects from the browser. Lab Vite Gatekeeper proxy (`/fleet-gk`) is **Lab LAN only**; see [Admin SPA](../installation/install-lab-spa.md).

## Example CORS origins

```json
[
  "http://localhost:5173",
  "http://127.0.0.1:5173",
  "https://app.pbx3.com",
  "https://pbx3-oss.github.io"
]
```

## Lab fleet (reference)

| Role | URL |
|------|-----|
| Gatekeeper | `https://control.pbx3.com` |
| Golden tenant (lab) | `https://hf3zzv.pbx3.com` |
| Golden API | `https://08jzwn.pbx3.com:44300/api` |
