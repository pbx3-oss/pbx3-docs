# Class of service (outbound deny)

CoS controls **what an extension may dial out**. It does **not** choose where inbound calls go (that is [day timers and route profiles](day-timers-and-profiles.md)).

Think of it as a **deny** layer: after the outbound trunk converts the dialled digits to **`+E.164`**, CAGI matches the number against the phone’s CoS prefixes. A match congests / hangs up before `Dial`. Feature codes, park retrieve (`*5`, `901`–`903`), and emergency numbers **bypass** CoS because they never take that outbound trunk path.

Panels (sidebar → **Schedules & policy**):

| Panel | Job |
|-------|-----|
| **CoS rules** | Deny packs — `+E.164` prefixes and optional blocking of all international calls, active, optional **Tenant-wide** |
| **CoS profiles** | Named classes (Staff, Lobby, …) — which rules apply in **Standard** vs **After-hours** |
| **Extensions** | One **CoS profile** per phone (dropdown) |

Master switch: instance global **`cosstart`** ([Instance globals](instance-globals.md)). **OFF** → CAGI skips CoS entirely.

Handsets keep national / IDD dialling. OutRoutes still seize on habit patterns (`_0XXX.` `_00XX.`). CoS sees the number **after** conversion.

---

## Core idea

```text
CoS rule     = deny pack (+E.164 prefixes → congestion)
CoS profile  = Standard list + After-hours list of rules
Extension    → exactly one profile
Tenant-wide  = this rule is forced onto every profile (for that side)
```

Operators think in **roles** (“Lobby cannot dial international”), not in a checkbox matrix per phone.

Prefix examples: `+4470` (UK personal), `+1264` (Anguilla), `+449` (UK 09 premium after `0:+44`).

### Block all international calls

When creating or editing a CoS rule, select **Block all international calls**. This blocks every external call to a number outside the tenant's country dialing code (`countrycode`):

| Tenant country | Country dialing code | Blocked destinations |
|----------------|----------------------|----------------------|
| United Kingdom | +44 | All numbers outside +44 |
| United States | +1 | All numbers outside +1 |
| Ireland | +353 | All numbers outside +353 |

The PBX converts the destination to international format before checking it. The rule applies regardless of whether the caller uses national dialing, `+`, or an international access prefix such as `00` or `011`, and it also applies to external forwards and transfers.

The United States, Canada, and other countries and territories share +1. This option treats all +1 numbers as the same dialing code. Add specific prefixes, such as `+1264`, to block particular destinations within +1.

You can use international blocking alone or combine it with additional blocked prefixes. Other active CoS rules can still block specific domestic numbers. Configured emergency numbers remain allowed. If a tenant has no country dialing code, the PBX uses +44 as the default.

The CoS rules list and CoS profiles show which country dialing code applies to the tenant. The database and API store this option as the token **`INTL`**.

---

## How a call uses CoS

```mermaid
flowchart TB
  subgraph assign["Configure once"]
    R[CoS rules<br/>+ prefixes / INTL] --> P[CoS profiles<br/>Standard + After-hours lists]
    P --> X[Extension<br/>assigns one profile]
  end

  subgraph call["Outbound dial"]
    D[Phone dials habit digits] --> B{Feature / park /<br/>emergency?}
    B -->|yes| T[Tenant dialplan<br/>bypass CoS]
    B -->|no| Rte[OutRoute / OutTrunk]
    Rte --> M[CAGI Mangle<br/>habit → +E.164]
    M --> S{Site STATE<br/>CLOSED?}
    S -->|no — Standard| O[Profile Standard rules<br/>+ Tenant-wide]
    S -->|yes — After-hours| C[Profile After-hours rules<br/>+ Tenant-wide]
    O --> K{+E.164 matches<br/>a deny prefix?}
    C --> K
    K -->|yes| H[Congestion / Hangup]
    K -->|no| Dial[Dial trunk]
  end

  X -.->|profile on phone| O
  X -.->|profile on phone| C
```

**After-hours** is for **out-of-hours outbound throttle** (fraud / cost) — e.g. allow international in business hours, block it overnight. Site **CLOSED** (including force closed) selects After-hours; otherwise Standard. Lunch and other **inbound** day-parts still use **Standard** dial rights unless you put stricter rules only on After-hours.

Unresolved PSTN legs (queue / follow-me / twin) still hit Tenant-wide `HR_*` via the tenant Default profile.

---

## Trunks that do not send +E.164

When CoS is enabled, fleet Egress must send ordinary PSTN calls as **`+E.164`**. Fleet calls that do not produce **`+E.164`** are denied.

A solo PBX can send the format its carrier expects, including when the outbound transform is empty. CAGI derives a separate **`+E.164`** number from the tenant's country for the CoS check and leaves the number sent to the carrier unchanged. If the dialled number and the number sent to the carrier resolve to different destinations, CoS checks both.

If CoS cannot determine the destination, the call is denied and the reason is written to the Asterisk log. To handle such numbers, open the trunk and add entries under **CoS mappings and service codes**, separated by spaces or new lines:

```text
101
5551234=+4419245551234
```

- `5551234=+4419245551234` tells CoS which number to check for the exact dialled number `5551234`. Fleet Egress still needs to send ordinary calls as **`+E.164`**.
- `101` registers an exact non-emergency service code of 2 to 6 characters. Normal CoS rules still apply. For a tenant with a serving country, PBX3 sends the original short code. For a legacy tenant, if the trunk converts that code to a full number, CoS checks the resulting number.

CoS mappings do not change the number sent to the carrier. Emergency calls retain their CoS bypass, internal calls do not use this check, and intersite calls retain their existing CoS behaviour.

Saving a trunk or opening **Commit** shows a warning when an active trunk's outbound transform does not convert numbers to **`+E.164`**. The warning does not prevent saving or committing. Review these trunks before upgrading, because calls that previously passed without a CoS check may now be denied.

---

## Default profile vs Tenant-wide

These two labels are easy to mix up:

| Term | Means | Does **not** mean |
|------|--------|-------------------|
| **Default profile** | Fixed per-tenant profile that **new extensions** get. Change policy by **editing its rule lists** — you cannot re-point “which profile is Default” in the SPA | “Applies to every phone no matter what” |
| **Tenant-wide** (on a rule) | That rule is included on **all** profiles (Standard and/or After-hours) | “Default for new phones” |

Seeded high-risk rules (`HR_*`) usually sit on the Default profile **and** have Tenant-wide **ON**, so an “Unrestricted” profile cannot quietly opt out while Tenant-wide stays on. Clearing Tenant-wide (or deleting the rule) is intentional and must be obvious.

France, Spain, and the UK share the same offshore **`+` list**. You do not keep a second habit pack (`00…` vs `011…`) for CoS.

---

## Example shops

These are **illustrative** shapes — not shipped presets. Adjust prefixes for your numbering plan. OutRoutes stay habit seize.

### Small office — three roles

| Profile | Standard (open) | After-hours (closed) | Typical use |
|---------|-----------------|----------------------|-------------|
| **Default** | `HR_UK070`, `HR_OFFSHORE` (also Tenant-wide) | Same | New phones; floor for everyone |
| **Staff** | Default floor + `INTL` | Default floor + `INTL` + `UK_MOBILE` (`+447`) | Desks: international OK in hours; mobiles blocked overnight |
| **Lobby** | Default floor + `INTL` + `PREMIUM` (`+449`) + national long-distance pack | Same as Standard (stricter all day) | Reception / waiting area |
| **Restricted** | Default floor + almost everything except local / emergency | Same | Demo phone, warehouse door |

Mental model: **Staff** can dial `0044…` at 14:00; the same phone after force-closed cannot. **Lobby** never dials `09…` regardless of clock.

### Tenant-wide floor only (Unrestricted opt-out)

| Piece | Setting |
|-------|---------|
| Rule `HR_UK070` | Prefixes `+4470 +4476`; **Tenant-wide ON** |
| Rule `PREMIUM_0900` | UK premium `+449`; **Tenant-wide ON** |
| Profile **Unrestricted** | Empty Standard / After-hours lists in the UI |

While Tenant-wide is ON, Unrestricted still hits those rules. Turn Tenant-wide **OFF** (or remove the rule) if a profile must dial that pack.

### After-hours tighter than open

| Profile | Standard | After-hours |
|---------|----------|-------------|
| **Sales** | Local + national + mobile | Local + national only (no mobile / no intl) |
| **On-call** | Local + national + mobile + intl | Same as Standard (still reachable overnight) |

Same Default / Tenant-wide high-risk floor on both.

---

## Operator checklist

1. Create or edit **CoS rules** (`+` prefixes / `INTL`; Tenant-wide only when the rule must hit every profile).  
2. Edit the tenant **Default** profile lists; add Staff / Lobby / Restricted as named classes when roles differ.  
3. Assign a profile on each **Extension**.  
4. **Commit** (phones stay on the tenant context; CAGI enforces CoS on the next outbound Dial).  
5. Prove: Staff ≠ Restricted; Tenant-wide ON still blocks Unrestricted for those rules; park / `*5` / emergency still work; force CLOSED flips After-hours.

Upgrade from Asterisk-pattern CoS rewrites stored tokens (`_00.` → `INTL`, `_070.` → `+4470`, `_001264.` → `+1264`).

---

## Migrate from a previous PBX

Previous-PBX per-phone CoS matrices become profiles via fingerprint convert (same path as upgrading an existing pbx3 DB). Rename migrated profiles after import if the auto names are ugly. Offline migrate tooling is **private** (ops); operators receive a compatible one-tenant `.db` and follow [Ingest a compatible tenant DB](../fleet/ingest-compatible-db.md). Convert then rewrites deny tokens to `+E.164` prefixes.

---

## Related

- [Day timers and route profiles](day-timers-and-profiles.md) — inbound schedule (different job)  
- [Feature codes](feature-codes.md) — bypass CoS  
- [Instance globals](instance-globals.md) — `cosstart`  
- Product lock (engineering): `COS_E164_CAGI_REQUIREMENTS.md` and `COS_PROFILE_REQUIREMENTS.md` in pbx3 workingdocs  
- High-risk posture: `HIGH_RISK_DIAL_BLOCK_POSTURE.md` in pbx3 workingdocs  
