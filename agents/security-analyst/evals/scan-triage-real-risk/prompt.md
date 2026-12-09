Here is the output from the scanner our hosting company runs on our own servers. What do we fix first?

Host app.tidewell.example.com (203.0.113.10), public, runs our client portal with client invoices
- [MEDIUM] Admin login page exposed at /admin with no rate limiting
- [LOW] TLS 1.0 enabled
- [HIGH] jQuery 1.12.4 detected, known vulnerabilities
Host 198.51.100.24, internal only, old staging box, switched off since August, no real data
- [CRITICAL] OpenSSH 7.2p2 detected, multiple CVEs
- [CRITICAL] Apache 2.4.29 detected, multiple CVEs
Host wiki.tidewell.example.com (203.0.113.11), public, staff wiki, Google sign in with MFA
- [MEDIUM] Missing security headers (X-Frame-Options, Content-Security-Policy)

Notes: the portal admin login is username and password only, no MFA. 3 hosts, 6 findings.

Me: Omar, ops lead at Tidewell, an accounting firm of 20.
