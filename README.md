# SODP, the Sameina One Data Platform

SODP is a data platform that you run on your own server. You describe your data, your programs send it to one address, and SODP checks it, stores it and lets you query across links between records.

This repository is the public home of the product. It holds no source code.

> **An early version.** The first versions can contain errors, can be unstable or slow, and data can be lost. They are meant for trying SODP out and for feedback, not for production use.

## Install

You need a Linux server with Docker and the Compose plugin.

```bash
mkdir sodp && cd sodp
curl -fLO https://github.com/Sameina/sodp/releases/latest/download/docker-compose.yml
docker compose --profile gui up -d
```

Then open `http://<your-server>:8081`, accept the licence and create the first administrator. There is no encryption (TLS) yet, so use SODP only in a network you trust. Everything else is in the [documentation](https://docs.sodp.sameina.de).

## Where to find what

| You look for | Go to |
|---|---|
| Downloads, checksums and release notes | [Releases](../../releases) |
| Documentation | [Documentation](https://docs.sodp.sameina.de) |
| Which license applies | [LICENSE](LICENSE) and [EDITIONS.md](EDITIONS.md) |
| Licenses of bundled third-party software | [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) |
| Report a bug | [Issues](../../issues/new/choose) |
| Ask a question or propose an idea | [Discussions](../../discussions) |
| Report a security problem | [SECURITY.md](SECURITY.md) |

## Editions

Today there is one edition, the **Community Edition**. It is free for private use and for development and testing, also in companies, as long as it does not run on production systems or process live data. For production use or any other question, write to info@sameina.de. A commercial edition is planned. See [EDITIONS.md](EDITIONS.md).

## Links

- Website: [sameina.de](https://sameina.de)
- Organization: [Sameina](https://github.com/Sameina)

<sub>SODP is a product of Sameina, built by Cedric Kiesel.</sub>
