# Serving country

Every new PBX3 installation requires an explicit choice of the country it serves. The interactive installer prompts for the country. Automated installations must set `PBX3_COUNTRY`.

| Code | Country | Dial code | National prefix | International prefix | Emergency numbers |
|------|---------|-----------|-----------------|----------------------|-------------------|
| `GB` | United Kingdom | +44 | 0 | 00 | 999, 112 |
| `IE` | Ireland | +353 | 0 | 00 | 112, 999 |
| `US` | United States | +1 | 1 | 011 | 911 |
| `CA` | Canada | +1 | 1 | 011 | 911 |
| `FR` | France | +33 | 0 | 00 | 15, 17, 18, 112 |
| `DE` | Germany | +49 | 0 | 00 | 110, 112 |
| `NL` | Netherlands | +31 | 0 | 00 | 112 |
| `CUSTOM` | Another country | Enter your own | Enter your own, or leave empty | Enter your own | Enter your own |

`UK` is accepted as an alias for `GB`.

## Automated installation

Pass the country directly to `sudo` for either `/opt/pbx3/scripts/installer.sh` or `./scripts/install-home-host.sh`:

```bash
sudo PBX3_COUNTRY=IE /opt/pbx3/scripts/installer.sh
```

Without a country, a non-interactive fresh installation stops before making changes.

## Custom country and preset overrides

Set `PBX3_COUNTRY_CONFIG` to a JSON file. For a country without a national prefix, set `national_prefix` to an empty string:

```bash
cat > /tmp/country.json <<'EOF'
{
  "name": "Spain",
  "dial_code": "34",
  "national_prefix": "",
  "international_prefix": "00",
  "dialplan": "_NXXXXXXXX _00XXX.",
  "emergency": "112"
}
EOF

sudo PBX3_COUNTRY=CUSTOM PBX3_COUNTRY_CONFIG=/tmp/country.json \
  /opt/pbx3/scripts/installer.sh
```

The same file can override a preset's `dialplan`, `transform`, `inbound_transform`, or `emergency` values.

## Choose later in the admin interface

To prepare a node before choosing its country, install with `PBX3_COUNTRY=DEFER`. The Home dashboard then asks an administrator to choose a country. Open **System → Instance Globals → Serving country**, select a preset or **Custom**, review the starting values, and save. Tenant creation is blocked until a country is selected. Commit the configuration after saving.

## Fleet commissioning

Install the node with its country, or with `PBX3_COUNTRY=DEFER`, and pass the country during onboarding:

```bash
./onboard-fleet-instance.sh ... --country US
./onboard-fleet-instance.sh ... --country CUSTOM --country-config ./country.json
```

`--country-config` is a file on the machine running the onboarding script. If the node already has a country, onboarding uses that selection. For legacy nodes, omit `--country` to preserve their existing settings.

The fleet service token can also read `GET /api/fleet/serving-country` and set an initial country with `POST /api/fleet/serving-country`, for example `{"country":"DE"}`. Instance administrators use `POST /api/serving-country` with the same body.

## What the country sets

- The default outbound dial patterns and the fleet Egress trunk transform.
- The initial country and emergency numbers for new tenants. An administrator can change each tenant's country separately.
- The initial outbound transform for new trunks, and a suggested inbound transform for carriers that send national numbers.
- Asterisk tones and the home country used to classify call records.
- High-risk Class of Service rules for new tenants, when `PBX3_COS_HIGHRISK_SEED=true`. Countries outside the UK use the non-UK list, which includes `+4470`.

Presets are starting points. Edit the current values in Instance Globals, tenant settings, outbound routes, and trunks. Set language and timezone separately.

Verify emergency calling with your carrier using an approved test procedure before putting the PBX into service.

## Calls for tenants with a serving country

The following behavior applies to tenants that have a serving country. Install the matching **pbx3cagi** package, then commit the configuration to generate the updated dialplan.

### Inbound caller ID and return calls

After the called number identifies the tenant, PBX3 converts the caller's number to **+E.164** when possible, using that tenant's country. For example, a caller ID of `020 7946 0018` received by a UK tenant becomes `+442079460018`. On the fleet, the SBC uses the receiving tenant's projected country, so an Irish tenant converts a national caller ID such as `015550100` to `+35315550100`. Withheld, anonymous, alphanumeric, and short service numbers are preserved.

Phones can return a call by dialing the **+E.164** number. PBX3 converts it to the tenant's national or international dialing format and uses the tenant's outbound routes. The same Class of Service restrictions apply as for any other outbound call.

### Shared trunks

Each trunk keeps its own **Inbound transform**, which should match the format sent by the carrier. New tenants start with the instance country. If a trunk serves tenants in different countries and cannot distinguish their inbound numbers, the trunk page shows a warning. Ask the carrier to send **+E.164** and use **+E.164** for the inbound numbers, or use a separate trunk for each country.

### Forwards, follow-me, queues, and transfers

External forwards, follow-me calls, external queue members, IVR destinations, and transfers use the tenant that owns the forwarding extension, queue, IVR, or transferring phone. This also applies when the original caller is external. These calls follow the same Class of Service rules as direct calls.

Enter a new external forwarding destination in national or international format. PBX3 saves recognizable external numbers as **+E.164**. Internal destinations and short service numbers remain unchanged. Previously saved destinations are preserved until edited and are interpreted using the owning tenant's country.

Outbound calls use the extension's caller ID, then the tenant's caller ID, then the trunk's caller ID. If the instance has tenants in different countries, PBX3 avoids using a trunk caller ID that may belong to another country. The tenant page warns when the tenant has no caller ID. Set a number that can receive callbacks, including emergency callbacks.

### Outbound caller identity and P-Asserted-Identity

PBX3 converts the selected outbound caller ID to **+E.164** using the owning tenant's country. For example, a UK tenant caller ID stored as `02079460000` is sent as `+442079460000`. You can also save the tenant caller ID as **+E.164**, such as `+441924919766`. The saved setting remains unchanged. This applies to direct calls and emergency calls. If the selected caller ID cannot be converted, PBX3 tries the next configured caller ID and logs a warning. If none can be converted, the call still proceeds; configure a valid caller ID for callbacks.

When an external call is forwarded or transferred back out to a carrier (a hairpin call), PBX3 preserves the original caller's number in **+E.164** format on **From**. It sends the PBX caller ID, selected in the order above, in the **Diversion** header from Asterisk's RDNIS value. This includes external forwards, follow-me, external queue members, and transfers. Alphanumeric and short service callers are preserved as received. A local extension that is forwarded externally sends the selected PBX caller ID as its caller ID.

On a solo PBX, enable **Send P-Asserted-Identity (PAID)** on each SIP trunk whose carrier requires this header, such as Gamma. Save and commit to apply the change. Enable it only for trusted carriers. The option is off by default, and existing PJSIP overlay settings remain in effect until you change this option.

The default identity recipe is:

- Direct call: **From** is the extension caller ID, then the tenant caller ID. **P-Asserted-Identity** is the tenant caller ID. **Diversion** is omitted.
- Hairpin call: **From** is the original caller. **P-Asserted-Identity** is the tenant caller ID. **Diversion** is the diverting PBX caller ID.

When a caller withholds their number, the trusted carrier still receives the asserted identity together with `Privacy: id`, so the carrier does not display the number to the called party.

On a solo trunk, open **Advanced** to override From, P-Asserted-Identity, and Diversion for that carrier. You can set different choices for direct calls, same-carrier hairpins, and cross-carrier hairpins, choose the number format, and group trunks that belong to the same carrier. Save and commit to apply the change.

On the fleet, home nodes send the default recipe to the SBC. Configure carrier identity on **SBC Admin → Peering → Peers → Caller identity**. The SBC applies those settings, including failover to another carrier, and then applies the carrier's **Number dialect**. Select **UK — Gamma** for a Gamma carrier on the SBC.

Emergency calls use the same caller identity for callbacks, while the dialed emergency number remains the original short digits.

### Fraud detection

For tenants with a serving country, PBX3 stores the normalized **+E.164** destination of an outbound call alongside the dialed digits in the searchable call record. The IRSF and off-hours velocity detectors match these normalized destinations. For older call records, the detectors derive the normalized destination using the tenant's country.

Both detectors use the same worldwide high-risk list for every country and add the premium-rate ranges of the tenant responsible for the call. Additional prefixes configured through the fleet velocity policy or `PBX3_OPS_VELOCITY_PREFIXES` are also checked; use **+E.164** for prefixes that should mean the same destination in every country. Custom countries use the worldwide list and any additional configured prefixes. Tenants without a serving country retain their previous velocity matching.

The pbx3 package upgrade adds the required call-record columns. If you deploy the Asterisk configuration manually, run `/opt/pbx3/scripts/apply-sqlite-add-cdr-normalized.sh` as root before restarting Asterisk.

### Allowed numbers

To keep a country or range blocked while allowing specific numbers, open the tenant page and enter those numbers under **Allowed numbers**, one complete number per line. Use **+E.164**, for example `+18765550100`, or a national or international dialing format. PBX3 saves each number as **+E.164** and removes duplicates. Save and commit to apply the list.

Everyone in that tenant can call the listed numbers, even when Class of Service blocks their country or range. The same list applies to direct calls, forwards, and transfers, according to the tenant responsible for the call. Both fraud detectors exclude calls to these numbers. If a trunk sends a different number from the one dialed, both numbers must be on the list to use this exception. Call barring, route PINs, and concurrency limits still apply.

The list accepts up to 1,000 complete numbers per tenant. Prefixes and wildcards are rejected. Remove a number from the list to restore the existing rules for it. Only instance administrators can edit the list in the admin interface. Fleet administrators can use `GET` and `PUT /api/fleet/tenants/{tenant}/allowed-numbers` with the fleet service token; `PUT` replaces the list with `{"numbers":["+18765550100"]}`.

### Optional local dialing

Country presets use full national numbers. If a tenant needs abbreviated local dialing, set both **Local area** and **Local dialplan** on the tenant. The expanded number goes through the tenant's normal conversion and Class of Service check. The tenant page warns if the local dialplan overlaps internal numbers or emergency numbers.

### Emergency calls

Each tenant starts with the emergency numbers of its serving country. Edit **Emergency numbers** on the tenant page and enter numbers of 2 to 6 digits separated by spaces, for example `15 17 18 112` in France. After Commit, PBX3 creates an exact emergency route for each number. These routes take priority over an internal extension or other internal number with the same digits. The tenant and extension pages warn about such overlaps.

Emergency calls send the original short digits. They are exempt from Class of Service, call barring, route PINs, and concurrency limits. On a solo PBX, an emergency call first tries an outbound route that lists that exact number, then **MainOut**, the tenant's other active outbound routes, and finally the tenant's own active trunks. It tries the next trunk if a trunk does not answer, unless the caller cancels. Intersite trunks are skipped.

You can create an outbound route containing an exact two-digit emergency number to choose which trunks are tried first. Ordinary outbound route patterns still need at least three characters.

**Users who are abroad should use a local phone to call emergency services.** PBX3 routes emergency calls according to the country of the tenant, which may differ from the user's current location. Set a tenant or extension caller ID that can receive emergency callbacks.

Use a simulated carrier for routine emergency-call tests. Verify service with your carrier only through its approved test procedure.

### Non-emergency service codes

Add directory services and other short service codes under **CoS mappings and service codes** on the trunk. For a tenant with a serving country, Commit creates an outbound entry for each such code if that number is not already used by an internal number. PBX3 sends the original short digits and applies normal Class of Service, call barring, route PIN, and concurrency restrictions.

### Fleet emergency routing

Update the SBC and its admin service before updating fleet home nodes. In SBC admin, open each outbound carrier under **Peering → Peers** and set **Country for emergency calls and service codes**. You can also choose whether that carrier is preferred for emergency calls, accepts only emergency calls, or accepts only service codes.

The home node marks these calls in the SIP header `X-PBX3-Call`. The SBC accepts this header only from a trusted home node, checks that the tenant belongs to that node, and selects a carrier using the tenant country stored locally on the SBC. The SBC removes the header before sending the original digits to the carrier. If no carrier is configured for that country, the call fails.

When the fleet creates a tenant, it records the tenant's country in the fleet catalog and copies it to the SBC. For tenants that already exist, run the following on the fleet control host from the gatekeeper directory:

```bash
php bin/sync-tenant-countries.php
php bin/sync-tenant-countries.php --confirm
```

The first command previews the changes. Add `--tenant=SHORTUID` to limit either command to one tenant. The same operation is available to a fleet administrator with both instance and edge permissions as `POST /api/v1/tenants/{shortuid}/sync-country`, with `{"dry_run":true}` or `{"confirm":true}`.

Fleet reconciliation reports and repairs differences between the catalog country and the SBC. Calls continue to use the SBC's local data if the fleet control plane is unavailable. All tenants with a custom country share the `CUSTOM` carrier setting on the SBC.

## Existing installations

Back up the PBX before upgrading. Install the matching **pbx3cagi** package before the pbx3, API, and SPA changes. On the fleet, update the SBC and its admin service first.

Upgrading the pbx3 package or restoring a backup preserves existing routes, transforms, and Class of Service rules. It assigns each existing tenant a country from its current **Country code** when that dial code identifies one supported country. Existing emergency numbers are retained. If the tenant had its own emergency list and Instance Globals defined additional emergency numbers, those additional numbers are added to the tenant's list to preserve the previous emergency calling behavior.

If the dial code is shared, such as `+1` or `+7`, or does not match a preset, the Home dashboard lists the tenant. Open the tenant and choose its country. The preview preserves existing settings unless you select changes. Until you choose, the tenant continues to use its previous settings.

To run the upgrade manually, add the database columns first:

```bash
sudo /opt/pbx3/scripts/apply-sqlite-add-serving-country.sh /opt/pbx3/db/sqlite.db
sudo php /opt/pbx3/php/utilities/serving-country.php upgrade /opt/pbx3/db/sqlite.db
```

Commit the configuration after upgrading. On the fleet, synchronize existing tenants' countries as described under **Fleet emergency routing**.

## Change a tenant's country

An instance administrator can change a tenant's country at the bottom of the tenant page under **Tenant serving country**. A fleet administrator with instance and edge permissions can open **Fleet → Tenants**, then choose **Actions → Serving country** for the tenant. Tenant administrators can view their tenants' countries on their Home page.

1. Select **Change country**, choose the new country, and optionally adjust the preset settings.
2. Select **Preview changes**. Review the proposed changes to routes, transforms, Class of Service, emergency numbers, and forwarding destinations.
3. Select the changes to apply. Values that an operator previously customized remain unselected until you choose to replace them.
4. Select **Save country change**, then commit the configuration on the tenant's home instance.

**Country history** records who changed the country, when, and which settings were applied or preserved. If the configuration changes after the preview, preview the change again before saving.

For a shared trunk, PBX3 stores an outbound transform for that tenant and keeps the shared trunk's settings for other tenants. The tenant-specific transform applies to fleet Egress trunks and to solo carrier trunks that send **+E.164**. Intersite trunks keep their own transforms. When changing the default tenant, the preview also offers optional changes to instance defaults.

On the fleet, a change made by a fleet administrator synchronizes the fleet catalog and the SBC. After an instance administrator changes a fleet tenant's country, a fleet administrator must select **Synchronize country** in the same fleet panel. Country changes are unavailable in the fleet panel while that tenant is being moved.

## Export and move tenants

Tenant exports include the serving country and its configuration, the effective emergency numbers, tenant-specific outbound transforms, and country change history.

Before a fleet move, PBX3 checks that the tenant's country matches the fleet catalog and that the destination instance and its carriers support that country. For fleet destinations, the SBC must have an active emergency carrier for the country and an active outbound carrier route for its dial code. If the destination uses a different outbound transform, the imported tenant keeps its own transform when the destination supports **+E.164**. Check any warnings about carrier-specific inbound formats or Class of Service mappings.

If a move reports that the country is not synchronized, synchronize it before starting the move. The move stops if the tenant's country changes before export or cutover.
