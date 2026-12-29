# Number dialects (PSTN formats)

Operators map each carrier Peer to a **number dialect** so dialled numbers and CLI survive ITSP format quirks (for example **upstream carrier** ↔ **Gamma**). Inventory stays E.164 **digits**; the fleet wire between node and SBC is **+E.164** (`+` + country code of the **node’s serving country**, not hard-coded `+44`).

**Who does what (policy):** `pbx3/pbx3-directory/docs/NUMBER_WIRE_POLICY.md`  
**Requirements:** `pbx3/pbx3-directory/docs/NUMBER_DIALECT_REQUIREMENTS.md` (same tree as other fleet specs).

**Naming:** **The SBC** = our edge product (admin UI / OpenSIPS). **Upstream carriers** (e.g. a UK national ITSP, **Gamma**, Twilio) = **Peers** on that edge — not names for the SBC itself.

## Why +E.164

ITU-T E.164 is the digit structure; for SIP routing across carriers and Teams-style peers, the userpart should include the leading **`+`** (e.g. UK `+441924918076`, US `+15556667777`). See [Twilio E.164](https://www.twilio.com/docs/glossary/what-e164).

## Two layers (do not conflate)

Full policy: **`NUMBER_WIRE_POLICY.md`**. Short form:

| Layer | Problem | Where (Phase 1 now) |
|-------|---------|---------------------|
| **Subscriber dial habit** | National / IDD access codes from the phone (UK `0…` / `00…`, US `1…` / `011…`) | **Node** — Egress trunk transformation mask (DNID only) |
| **Carrier wire format** | What upstream carrier / Gamma / etc. accept on R-URI and PAID/CLI | **SBC** — Peer Number dialect (+ optional strip / pri_prefix) |

Phase 2 may move habit normalize to the SBC when gated; carrier face stays on the SBC always.

### Node — DNID vs CLID

- **DNID (dialled number):** Egress / trunk **transformation mask** rewrites toward `+CC…` before the INVITE hits the SBC (pbx3cagi `Mangle`).
- **CLID:** Chosen on the node (`outboundClip` — extension / cluster / trunk). Tenants with a serving country send **+E.164** using that country; legacy tenants send the stored value. Direct calls send the PBX caller ID on **From** and the tenant caller ID on **P-Asserted-Identity**. External hairpin calls preserve the original caller on **From**, send the tenant caller ID on **P-Asserted-Identity**, and send the selected PBX caller ID in **Diversion**. Destination masks do **not** rewrite CLI.
- Store CLIDs as **`+CC…`** for the country that node serves so “as-is” already matches fleet wire. Carrier PAID shape (e.g. Gamma insists E.164 or +E.164) is enforced on the **SBC** outbound Peer dialect.
- Home nodes send the default identity recipe. Override From, P-Asserted-Identity, and Diversion per carrier on **SBC Admin → Peering → Peers → Caller identity**. Failover uses the next carrier’s settings.

### Node — access codes by serving country

| Serving country | National habit | Overseas IDD | Typical Egress `transform` |
|-----------------|----------------|--------------|----------------------------|
| UK | `0` + NSN | `00` + country + NSN (e.g. `0015139266349`) | `00:+ 0:+44` (fleet seed; longer prefix first) |
| US / NANP | `1` + 10 digits (often leave as-is) | `011` + country + NSN (e.g. `011441924918076`) | e.g. `011:+` when US fleet seed exists — **do not** apply UK `0:+44` |

Examples after node transform: `0015139266349` → `+15139266349`; `011441924918076` → `+441924918076`.

## Where to set carrier dialect (SBC)

In **SBC Admin → Peering → Peers**:

1. Open the upstream carrier / Gamma inbound or outbound Peer (not Asterisk destinations).
2. Set **Number dialect** (a **format recipe**, not a carrier brand — see requirements §5.3):
   - **UK — Upstream carrier (PAID + RPID)** — UK multi-accept; outbound +E.164; PAID + RPID (recipe id `uk-magrathea` until renamed — behavioural label only)
   - **UK — Gamma** — same inbound accept; outbound +E.164; PAID with From kept as presentation
   - **Strict +E.164** — Teams-style; inbound must already be `+…`
   - **None** — best-effort UK inbound; outbound leaves drouting strip/prefix alone
3. Optional **Advanced → strip / pri_prefix** — stock OpenSIPS drouting digit massage on outbound R-URI only (count to strip, then digit string to prepend). Prefer a dialect when CLI/PAID rules matter.
4. Save (triggers `dr_reload`).

Stored as `dialect=uk-magrathea` (etc.) in Peer `attrs` alongside `carrier=` / `role=`. Do **not** expect a new dialect id for every ITSP or country — reuse a recipe and set country via serving-country / `default_cc` when that lands on the Peer.

**Target (requirements §5.4):** ops must be able to **compose a new profile** from shipped parsers/renderers (and `default_cc`) without an OpenSIPS tip. Today only the built-in recipe enum is live; slot/profile editing is the next dialect slice.

## Call path (summary)

| Leg | Behaviour |
|-----|-----------|
| Phone → node | Tenant dial habit (national / IDD) |
| Node → SBC | DNID via transform → **`+CC…`**; CLID as stored (prefer `+CC…`) |
| Carrier → SBC | Accept whatever the Peer dialect allows (national / digit / `+` / IDD) |
| **SBC → Asterisk** | **Always emit DID as `+E.164`** on the fleet wire — independent of the received format |
| SBC → carrier | After `do_routing(0)`, render dialled + CLI/PAID for **outbound** Peer dialect |

Hop-1 drouting matches on **digit E.164** (no `+`) after the same normalize step. Details and DID allocation: [DIDs — where they are allocated](dids.md).

## Node / inroutes

The home **never** needs to know the carrier’s national/IDD face for matching. After the SBC rewrite, inbound DIDs arrive as **`+E.164`**. Prefer `inroutes.pkey` patterns that match `+CC…` (e.g. `+441924918076`). National-only regexes (`01924…`) will miss.

## Lab checklist

| # | Case | How |
|---|------|-----|
| M1 | upstream carrier inbound national / + / IDD | Set inbound Peer `uk-magrathea`; place test calls; confirm Asterisk R-URI `+44…` |
| M2 | upstream carrier outbound | Outbound Peer `uk-magrathea`; dial PSTN; confirm R-URI/CLI `+` and PAID |
| G1 | Gamma outbound | Outbound Peer `uk-gamma`; confirm PAID is +E.164 (or E.164 digits per contract) |
| X1 | Cross-carrier | upstream carrier DID inbound + Gamma egress; dialled/CLI rendered for Gamma |
| N1 | UK phone → US | Dial `001…`; node transform → `+1…` before SBC |

Offline matrices: `pbx3sbc-admin` PHPUnit `NumberDialectTest`.

## Carrier docs

Refer to each upstream carrier’s own SIP / CLI / LI documentation for wire-format contracts. Do not hard-wire a single vendor’s public PDFs into this guide.
