# ad_dns

A controller's DNS service: where it sends what it doesn't know, that stale records are removed, and static A
records. Run it on
every controller after promotion. It reads first and changes only what differs; check mode says what it would
change. On a machine without the DNS Server role it fails (in check mode it says what it would set instead).

## Variables

| Variable | Required | Default | What |
|---|---|---|---|
| `ad_dns_forwarders` | yes | | the addresses everything outside the controller's zones goes to, in order (`[192.0.2.53]`) |
| `ad_dns_scavenging_interval` | no | `"7.00:00:00"` | how often stale records are removed, a TimeSpan |
| `ad_dns_records` | no | `[]` | static A records, each `{zone, name, addresses}` (`{zone: example.test, name: ldap, addresses: [192.0.2.10]}`) |

## What it does, and the same by hand

1. **Forwarders**, exactly the list (the promotion often copies the DNS client's servers there):

   ```powershell
   (Get-DnsServerForwarder).IPAddress
   Set-DnsServerForwarder -IPAddress 192.0.2.53
   ```

   Beware a loop: if the forwarder forwards the domain's own zone back to the controllers, a name that doesn't
   exist bounces between them. Forward to a resolver that sends the controllers only their own zone.

2. **Scavenging** on the server, at the interval:

   ```powershell
   Get-DnsServerScavenging
   Set-DnsServerScavenging -ScavengingState $true -ScavengingInterval 7.00:00:00
   ```

3. **Aging** on every directory-integrated primary zone (the domain's and `_msdcs`; not `TrustAnchors`, not the
   automatic ones). Scavenging removes only records in zones with aging on, and only those that registered
   themselves and stopped refreshing (no-refresh and refresh intervals, 7 days each by default); static records
   never age:

   ```powershell
   Get-DnsServerZone | Where-Object IsDsIntegrated | Get-DnsServerZoneAging
   Set-DnsServerZoneAging -Name example.test -Aging $true
   ```

4. **Records** (`ad_dns_records`): each name's A records made exactly its addresses, with no timestamp (static,
   never aged). Written on one controller of the play (`run_once`): the zone is in the directory and replicates;
   two controllers adding the same name before replication would leave a conflict object. Only A records; a name
   that is also registered dynamically (a machine's own) is no place for this:

   ```powershell
   Get-DnsServerResourceRecord -ZoneName example.test -Name ldap -RRType A
   Add-DnsServerResourceRecordA -ZoneName example.test -Name ldap -IPv4Address 192.0.2.10
   Remove-DnsServerResourceRecord -ZoneName example.test -RRType A -Name ldap -RecordData 192.0.2.9 -Force
   ```
