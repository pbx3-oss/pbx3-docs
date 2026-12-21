# Network and site name

Route: `/ip-settings`

- Edit bind / NAT / **site name** as exposed.
- Hostname, local IP, public IP, MAC are typically **read-only**.
- **Static IPv4** is a secondary address. Save adds it on the host as `/32` beside Local IP. Use **Commit** in the header to bind SIP to it. Clear the field and Save, then Commit, to remove it. After a Static IPv4 change, point phones at the address they should register to.

Changing public IP or DNS without Cert Sync and catalog updates breaks fleet and LE.
