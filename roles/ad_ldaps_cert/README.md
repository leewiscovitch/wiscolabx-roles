# Role `ad_ldaps_cert`

A server certificate for LDAPS (636, and 3269 on a global catalog) on a domain controller, from a certificate
authority outside the domain (a public one, for instance): no AD Certificate Services. The lab packs the PFX; the role
puts it in and makes the directory service use it, without a restart.

## Variables

| Variable | Default | |
|---|---|---|
| `ad_ldaps_cert_pfx_src` | required | the PFX on the Ansible controller: the key, the certificate and its chain |
| `ad_ldaps_cert_pfx_password` | required | its password (never logged) |
| `ad_ldaps_cert_thumbprint` | required | the certificate's SHA-1 thumbprint, 40 hex digits (`openssl x509 -noout -fingerprint -sha1`, colons removed) |
| `ad_ldaps_cert_remote_dir` | `C:\Windows\Temp` | where the PFX lies on the machine during the import |
| `ad_ldaps_cert_store` | `Cert:\LocalMachine\My` | the computer's Personal store, where the directory service looks |
| `ad_ldaps_cert_remove_older` | `true` | remove a certificate with the same subject and another thumbprint, its key too |

The certificate must name the controller's DNS name (in its subject alternative names) and carry Server
Authentication in its extended key usage; an RSA key is the safe choice.

## What it does, and by hand

1. **Is it there?** `Get-ChildItem Cert:\LocalMachine\My | Where-Object Thumbprint -eq <thumbprint>` with
   `HasPrivateKey`: if so, nothing is copied or imported (`changed=0`).
2. **The import:** the PFX copied to the machine, then
   `Import-PfxCertificate -FilePath <pfx> -CertStoreLocation Cert:\LocalMachine\My -Password (ConvertTo-SecureString ...)`.
   The key is not exportable (no `-Exportable`). The chain's CA certificates go to the Intermediate store. The PFX
   is removed whatever happened (`Remove-Item`).
3. **The one before** (same subject, another thumbprint): `Remove-Item Cert:\LocalMachine\My\<thumbprint> -DeleteKey`.
4. **Taken up without a restart:** the rootDSE's operational attribute `renewServerCertificate` written:
   `$r = [ADSI]'LDAP://localhost/RootDSE'; $r.Put('renewServerCertificate', 1); $r.SetInfo()`. The next TLS
   handshake on 636 uses the new certificate.

**What to check** (from any machine that trusts the CA):
`openssl s_client -connect <dc>:636 -verify_return_error -verify_hostname <dc>` shows the new serial
(`openssl x509 -noout -serial`), and `ldapsearch -H ldaps://<dc> -x -s base -b ""` reads the rootDSE. The role does
not check this itself: what reaches the machine, and from where, is the lab's.

**What goes wrong:** a certificate without Server Authentication, or without the controller's name, is ignored
by the directory service (636 resets the connection, as with no certificate). A client that does not trust the
chain fails the handshake: the PFX should carry the intermediates.

**The way back:** step 3 for the certificate, then step 4 again: 636 goes back to resetting.
