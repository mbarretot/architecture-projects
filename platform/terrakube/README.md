# 🛰️ Terrakube (self-hosted OpenTofu runs)

Local [Terrakube](https://github.com/terrakube-io/terrakube) 2.28 used as the remote backend for the Azure lab: every `tofu plan`/`apply` runs in its executor and is visible step by step in the UI (https://terrakube.localhost, `admin@example.com` / `admin` from the bundled LDAP).

Copied from upstream `docker-compose/` with two network aliases added in `docker-compose.yml` (`terrakube-minio`, `terrakube-redis`).

> 🔐 `.env` is **not versioned**. Copy it from upstream before starting:
> `curl -o .env https://raw.githubusercontent.com/terrakube-io/terrakube/main/docker-compose/.env`

---

# Terrakube Docker Compose

This is the standalone full-stack Compose environment. For source development,
prefer the repository's Dev Container; it supplies debuggers and development
tooling.

## Prerequisites

- Docker Engine or Docker Desktop with the Compose plugin
- mkcert on the host

No custom Docker subnet, DNS server, or hosts-file entries are required. The
stack uses the loopback-reserved `*.localhost` names.

## Start

Trust mkcert's local CA once on the host:

```sh
mkcert -install
```

Generate the local certificate from this directory:

```sh
mkcert -key-file key.pem -cert-file cert.pem \
  localhost terrakube.localhost terrakube-api.localhost \
  terrakube-registry.localhost terrakube-executor.localhost \
  terrakube-dex.localhost
cp "$(mkcert -CAROOT)/rootCA.pem" rootCA.pem
docker compose up -d
```

Restart the browser after the one-time CA installation, then open
<https://terrakube.localhost> and sign in with `admin@example.com` / `admin`.

If organisation policy blocks `mkcert -install`, use the organisation's
approved process for trusting a development CA.

The generated certificate, private key, and root CA are local development
files and must not be committed.

## Storage backend

The bundled S3-compatible storage service is intended for local development
and demonstrations. Configure an appropriate storage backend for production.

> Lab note: the compose mounts `key.pem` / `cert.pem` (upstream README says privkey/fullchain). Login: `tofu login terrakube-api.localhost`.
