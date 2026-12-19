# Editions

Pricing is not published here. The license texts are in [licenses/](licenses/README.md).

## Community Edition

| | |
|---|---|
| Price | free |
| Covered | private use, development, testing and evaluation, also in companies |
| Not covered | production systems and live data |
| Source code | not public |
| Support | none included, see [SUPPORT.md](SUPPORT.md) |

Companies may work with the Community Edition in their development and test environments, as long as it does not run on production systems and does not process live data. Other companies, including customers and affiliated companies, may not use your installation. If you want to use it in another way, write to info@sameina.de.

### What it contains

- Datasets with typed fields, branches and links between records
- One HTTP API to send and read data, and your own ingestion endpoints
- Checking of every record, with drafts and rejects for what cannot be stored
- The query language ODPQL
- Users, roles and keys for sending programs
- The admin GUI, a separate program that you can add

### What it does not contain

Actions and rules that run on your data, custom field types, AI features, notifications, the update module, clustering, backup export and sign-in through LDAP, OIDC or SAML are not part of the Community Edition.

## Commercial edition

A commercial edition is planned but not available. What it will contain is not decided.

## How to check what you run

Every [release](../../releases) names its versions and carries the licenses of the bundled third-party software. If you are unsure which license applies to your installation, write to info@sameina.de.
