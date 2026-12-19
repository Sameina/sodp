# Security policy

## Reporting a vulnerability

Please do **not** open a public issue or discussion for security problems.

**By e-mail, encrypted:** security@sameina.de

This address is only for security problems in SODP. Please encrypt your
report with our OpenPGP key:

- Public key: [`security/pgp-key.asc`](security/pgp-key.asc) (Ed25519 / Curve25519, expires 2028-10-24)
- Fingerprint: `9BCF B809 B8FA 968F 4488  80A5 C943 3634 77B5 F169`

Check the fingerprint against the copy on [sameina.de](https://sameina.de)
before you trust the key.

**Without PGP:** use GitHub's private reporting instead:
**Security tab → "Report a vulnerability"** in this repository. If neither
works for you, send a short mail to security@sameina.de **without any
details** and ask for a secure channel.

For everything that is not a security problem, use
[SUPPORT.md](SUPPORT.md).

## What to include

Affected version, steps to reproduce and the impact you see. Do not include
real credentials or customer data.

## What to expect

- We reply within 5 business days if possible.
- A fix or mitigation in a later release. Its release notes say that it
  contains a security fix and how urgent the update is, without details.
- **30 days after that release** we publish a GitHub Security Advisory in
  this repository, with a CVE ID where appropriate. The time gives users the
  chance to update before the details are known.
- Credit in the advisory if you want it.
- We do not publish exploits.

## Coordinated disclosure

Please keep the problem confidential until we have published the advisory.
In any case you are free to publish **90 days** after the day we received
your report.

It ends earlier if we explicitly give you our consent to publish. If the
problem becomes public or is actively exploited before that, we may publish
the advisory earlier and tell you.

## Supported versions

Only the latest released version receives security fixes. SODP has not had a
public release yet.
