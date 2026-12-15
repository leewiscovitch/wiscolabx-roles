# Changelog

Newest first. The version is `galaxy.yml`'s; each lab installs the collection at a commit, so a change that
alters a role's variables or behaviour also says so here.

## 0.9.0 (2026-12-15)

- Role `ad_dns`: `ad_dns_records`, static A records (`{zone, name, addresses}`), each name made exactly its list with
  no timestamp, written on one controller of the play (the zone replicates). Default `[]`: nothing changes for a lab
  that doesn't set it

## 0.8.0 (2026-12-15)

- New role `ad_ldaps_cert`: a server certificate for LDAPS from a PFX the lab packs (a public CA's, no AD Certificate
  Services): imported into the computer's Personal store unless its thumbprint is there with its key, the PFX
  removed from the machine whatever happened, an older certificate of the same subject removed with its key, then
  `renewServerCertificate` on the rootDSE (no restart). Tested on Windows Server 2025 with Let's Encrypt's RSA chain

## 0.7.0 (2026-12-03)

- New role `linux_member`: a Debian or Ubuntu machine joined by adcli (the password on stdin) unless `adcli
  testjoin` already passes, then that test repeated until replication brings the account; SSSD with id mapping,
  short names, one home pattern and shell, access by a list of groups (none: `access_provider = deny`);
  optionally SSH password logins for given groups (a `Match Group` file). Tested on Ubuntu 26.04 (SSSD 2.12)

## 0.6.0 (2026-11-19)

- `ad_controller`: a machine that is no controller yet first joins the domain as a member (with its reboot) and
  waits until every controller has its account with the same `pwdLastSet` before the promotion. A promotion from a
  workgroup raced replication on a real rotation ("DCPromo exited with 53 ... Access is denied"). New variable
  `ad_controller_account_timeout` (600); `ad_controller_ready_timeout` also bounds the join's reboot. The login
  Ansible uses must work on a member too (a local one does: the join keeps local accounts)
- `ad_demote`: after a demotion that worked and a module that failed after it, the reboot no longer uses
  `win_reboot` (its CIM read of the boot time fails on the session's token and its retry needs a new login, which
  the machine refuses: `UNREACHABLE` on a real demotion). Instead `shutdown.exe /r` over the open session, a wait
  for a new login, and an uptime check (`tasks/reboot.yml`; tested on a member). New variable
  `ad_demote_reboot_delay` (5)

## 0.5.1 (2026-11-19)

- `ad_demote`: when the module fails after a demotion that worked ("No mapping between account names and security
  IDs was done", seen on a real demotion), and both `dcpromo.log` ("no longer a domain controller") and the
  machine's product type (`ServerNT`) say so, the role reboots the machine itself and passes once it is a member
  server, instead of failing unrebooted. No variable changed

## 0.5.0 (2026-11-19)

- New role `ad_demote`: a running controller to a member server of its domain, with the reboot; waits until the
  machine reports itself a member server; checks the local Administrator password before it starts; reads
  `dcpromo.log` when it fails. Not for the last controller nor a holder of an operation master role

## 0.4.0 (2026-11-18)

- New role `ad_directory`: OUs, groups, users (the password only when one is made) and members added to groups;
  checks each user's password against the domain's policy before it starts; never removes
- New role `ad_member`: joins the machine to a domain into a given OU, with the reboot; reads `NetSetup.LOG` when it
  fails

## 0.3.0 (2026-11-18)

- New role `ad_controller`: a further controller of an existing domain, with DNS and a global catalog, the
  reboot, waits until SYSVOL is replicated in and shared; checks the recovery password before it starts

## 0.2.0 (2026-11-18)

- New roles `ad_forest` (a new forest with DNS, the reboot, waits until the directory is ready; checks the recovery
  password before it starts), `ad_dns` (forwarders, scavenging, aging) and `ad_time` (the PDC emulator follows given
  NTP servers, other controllers the domain)

## 0.1.0 (2026-11-18)

- The empty collection: `galaxy.yml` (dependencies `microsoft.ad` 1.12.1, `ansible.windows` 3.9.2),
  `meta/runtime.yml`, the rules (`AGENTS.md`). No roles yet
