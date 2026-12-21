# Network and site name

Route: `/ip-settings`

- Edit bind / NAT / **site name** as exposed.
- Hostname, local IP, public IP, MAC are typically **read-only**.
- **Static IPv4** is a secondary address. Save adds it on the host as `/32` beside Local IP; Commit binds SIP to it. Clear the field to remove it.

Changing public IP or DNS without Cert Sync and catalog updates breaks fleet and LE.
