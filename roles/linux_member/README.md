# linux_member

Joins a Debian or Ubuntu machine to an existing Active Directory domain under its own host name, and lets SSSD show
the domain's users and groups to the machine: one uid for a user on every member, short names, one home directory
pattern and shell for everyone, and a list of the domain's groups whose members may log in. A machine whose keytab
already works is not joined again, so a second run changes nothing. The host name is not changed: naming the
machine is the caller's. Written against Ubuntu 26.04 (SSSD 2.12, adcli 0.9.2).

**Before it runs** (the caller's to set up):

- the machine's DNS answers the domain's SRV records (`host -t SRV _ldap._tcp.example.test` names the controllers)
- its clock is within 5 minutes of the controllers' (Kerberos refuses more)
- it reaches the controllers on 53, 88, 389, 445 and 3268 (TCP and UDP where both), 464 for the password change
- its short host name is at most 15 characters (the computer account's name; the role stops on a longer one)

## Variables

| Variable | Required | Default | What |
|---|---|---|---|
| `linux_member_domain` | yes | | the DNS name of the domain (`example.test`) |
| `linux_member_join_user` | yes | | a user allowed to join machines: its bare name (`admin`) or `admin@EXAMPLE.TEST` |
| `linux_member_join_password` | yes, secret | | that user's password (given to adcli on stdin, never on its command line) |
| `linux_member_ou` | no | `""` | the OU for the computer object (`OU=servers,DC=example,DC=test`); empty: `CN=Computers`. Only at the join |
| `linux_member_allow_groups` | no | `[]` | the domain's groups whose members may log in; **empty: no domain user may** |
| `linux_member_homedir` | no | `/home/%u` | a domain user's home (`%u`: the short name). The role makes no home |
| `linux_member_shell` | no | `/bin/bash` | a domain user's shell |
| `linux_member_ssh_password_groups` | no | `[]` | groups whose members may log in over SSH with their password; empty: no such file |
| `linux_member_ssh_service` | no | `ssh` | the SSH daemon's unit, reloaded when that file changes |

The argument spec (`meta/argument_specs.yml`) stops a run that lacks a required one.

## What it does, and the same by hand

1. **The packages**: `realmd sssd sssd-tools adcli libnss-sss libpam-sss krb5-user`. `libpam-sss` puts `pam_sss`
   into `/etc/pam.d/common-*` itself (`pam-auth-update`); `pam_mkhomedir` is **not** turned on (a home on a share
   is made where root is root, not on a client).

   ```
   sudo apt-get install -y realmd sssd sssd-tools adcli libnss-sss libpam-sss krb5-user
   ```

2. **`/etc/krb5.conf`**: the realm (the domain in capitals) and KDCs from DNS. Only for `kinit`, `klist` and adcli by
   hand: SSSD finds the controllers itself.

3. **Is it a member?** `adcli testjoin` logs in to a controller with the machine's keytab (`/etc/krb5.keytab`):

   ```
   realm discover example.test                     # the domain, its controllers' type, what it needs
   sudo adcli testjoin --domain=example.test       # 0: a member, its password the one the domain knows
   ```

4. **The join**, only when the test fails: the computer account is made (or its password reset) and the keytab
   written.

   ```
   sudo adcli join --domain=example.test --login-user=admin --domain-ou='OU=servers,DC=example,DC=test'
   # asks for admin's password; the role gives it on stdin (--stdin-password)
   ```

   The account is made on one controller; the next test may ask another one that does not have it yet ("Client
   'NAME$@EXAMPLE.TEST' not found in Kerberos database"). The role repeats the test every 10 s for up to 3 minutes
   (seen: under a minute).

5. **`/etc/sssd/sssd.conf`** (`root:sssd 0640`: SSSD 2.10 and later runs as the user `sssd` and its unit sets this
   at every start, so anything else is undone):

   | Line | Why |
   |---|---|
   | `id_provider = ad`, `ad_domain`, `krb5_realm` | the users, groups and logins come from the domain |
   | `ldap_id_mapping = True` | the uid and gid are worked out from the SID: the same on every member, nothing stored in the directory |
   | `use_fully_qualified_names = False` | `alice`, not `alice@example.test` |
   | `override_homedir`, `default_shell` | the same for every user, whatever the directory says |
   | `cache_credentials = True` | a user who logged in once may again while no controller answers |
   | `dyndns_update = False` | the machine does not write its own name into the domain's DNS |
   | `access_provider = simple` + `simple_allow_groups` | only those groups' members log in; with no group: `access_provider = deny` (simple with empty lists would let everyone in) |
   | `realmd_tags` | so `realm list` shows the domain as configured |

   ```
   sudo install -m 0640 -o root -g sssd sssd.conf /etc/sssd/sssd.conf
   sudo systemctl restart sssd
   ```

6. **`/etc/nsswitch.conf`**: `sss` after the other sources of `passwd`, `group`, `shadow` (local users first).

7. **SSH with a password** for the given groups only: `/etc/ssh/sshd_config.d/40-linux-member.conf` with
   `Match Group <groups>` and `PasswordAuthentication yes`. sshd takes the first value it reads, and this file comes
   before a distribution's `50-`/`60-` file that says `no`; everybody else keeps that file's setting.

## Checking it

```
sudo adcli testjoin --domain=example.test              # Sucessfully validated join (sic)
id alice                                                # uid from the SID, the domain's groups
getent passwd alice                                     # the home and shell from sssd.conf
sudo sssctl domain-status example.test                  # Online, the controllers in use
sudo sssctl user-checks alice -a acct -s sshd           # pam_acct_mgmt: Success, or Permission denied
sudo sshd -T -C user=alice,host=x,addr=192.0.2.1 | grep -i passwordauth
```

## What goes wrong

- **The clock**: more than 5 minutes off and the join fails ("Clock skew too great"). `timedatectl` first
- **DNS**: the machine asks a server that does not know the domain: "Couldn't lookup domain controller SRV records"
- **A stale computer account**: a machine of the same name joined before (or another machine has the name). adcli
  resets its password when the joining user may; if the account belongs elsewhere, remove it in the directory first
- **Logins slow while a controller is down**: SSSD tries another; a user who logged in before gets in from the
  cache when none answers. A local user is found in `files` first; its group list is still asked of SSSD too,
  which answers for an unknown name without the controllers once it knows it (its negative cache)
- **A user not allowed**: `Access denied for user ... by PAM account configuration` in sshd's log

## Leaving the domain

```
sudo adcli delete-computer --domain=example.test --login-user=admin    # the account goes from the directory
sudo rm /etc/krb5.keytab /etc/sssd/sssd.conf && sudo systemctl stop sssd
```

Or `sudo realm leave example.test` (removes the configuration; `--remove` also deletes the account).
