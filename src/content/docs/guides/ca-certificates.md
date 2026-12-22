---
title: CA Certificates
description: TLS root-store flags (--use-bundled-ca, --use-system-ca, --use-openssl-ca) and extra-CA environment variables (VAEL_EXTRA_CA_CERTS, NODE_EXTRA_CA_CERTS, SSL_CERT_FILE, SSL_CERT_DIR) for vjs and vjs-lite, with precedence and corporate-CA recipes.
---

Every TLS connection VaelJS makes — global `fetch()`, `vael:fetch`,
`node:https`, `node:tls`, `node:http2` / QUIC, `vael:s3`, `vael:otel`,
WebSocket upgrade via the Node TLS client, and the `https:` / package
download transport — verifies certificates against **one process-wide root
store**, resolved once at startup. You choose the base store with one of
three flags, then *append* extra anchors (a corporate CA, a private PKI)
with environment variables. There is no separate trust configuration per
subsystem.

Certificates are loaded in **pure Rust** (the bundled Mozilla store plus
bounded PEM/DER parsers, every certificate validated as a real X.509 trust
anchor). No system OpenSSL library is linked, on any platform.

## The three root-store flags

At most one mode is active: the **last** `--use-*-ca` flag wins. The flags
are extracted from the option prefix before the script/subcommand, and are
rejected (exit `2`) on commands they don't apply to, such as `types` and
`tasks`.

### `--use-bundled-ca` (default)

The bundled Mozilla root store (`webpki-roots`) is built in. This is the
default when no flag is given, and it works identically on every platform —
no files to install, nothing to mount into a container. This is the correct
choice for public-TLS scripts and for portable deployments.

```sh
vjs --use-bundled-ca fetch-api.vts
```

### `--use-system-ca`

The first existing usable **OS CA bundle file** for the platform — never
unioned across files, the store is exactly one bundle:

- **Linux:** `/etc/ssl/certs/ca-certificates.crt`, then
  `/etc/pki/tls/certs/ca-bundle.crt`, `/etc/pki/tls/cert.pem`,
  `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem`, `/etc/ssl/cert.pem`,
  `/etc/ssl/certs/ca-bundle.crt`.
- **BSD:** `/etc/ssl/cert.pem`, `/usr/local/etc/openssl/cert.pem`,
  `/etc/openssl/cert.pem`.

If no readable bundle exists, the bundled Mozilla roots are used with a
startup warning rather than an empty store.

:::caution[macOS and Windows]
`--use-system-ca` is **not supported on macOS or Windows** in current
builds: the native Keychain / Certificate Store is not wired into the
pure-Rust loader, so the flag fails at startup with an explanatory error
instead of silently falling back to Mozilla roots. Use the default bundled
store plus `VAEL_EXTRA_CA_CERTS` (below), or `--use-openssl-ca` if you have
an OpenSSL-style bundle file.
:::

```sh
vjs --use-system-ca fetch-api.vts   # Linux/BSD: distro CA bundle
```

### `--use-openssl-ca`

Node-compatible OpenSSL locations, still loaded in pure Rust — honoring
OpenSSL's environment variables without linking OpenSSL:

- **Bundle file:** `$SSL_CERT_FILE` if set (strict: a set-but-unreadable or
  certificate-free file is a startup **error**), else the first usable of
  `/usr/lib/ssl/cert.pem`, `/usr/local/ssl/cert.pem`, `/etc/pki/tls/cert.pem`,
  `/etc/ssl/cert.pem`, `/etc/openssl/cert.pem`,
  `/etc/pki/tls/certs/ca-bundle.crt`, `/etc/ssl/certs/ca-certificates.crt`,
  `/etc/ssl/certs/ca-bundle.crt`.
- **Certificate directory:** `$SSL_CERT_DIR` if set (only that directory is
  read, and a missing/unreadable explicit directory is a startup error),
  else `/usr/lib/ssl/certs`, `/usr/local/ssl/certs`, `/etc/openssl/certs`
  (Android: `/system/etc/security/cacerts`, `/etc/ssl/certs`). Regular-file
  symlinks inside the directory are followed, matching the `c_rehash` layout.
- If nothing loads at all, the bundled Mozilla roots are used with a startup
  warning.

```sh
SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
SSL_CERT_DIR=/etc/ssl/certs \
  vjs --use-openssl-ca fetch-api.vts
```

## Extra CA environment variables

On top of whichever base store is active, extra anchors are **appended** in
this fixed order (duplicates removed):

1. `VAEL_EXTRA_CA_CERTS` — the VaelJS-native variable.
2. `NODE_EXTRA_CA_CERTS` — the Node.js-compatible variable.
3. `SSL_CERT_FILE` — appended only when the mode is *not* `--use-openssl-ca`
   (in OpenSSL mode it already *is* the primary bundle, so it is not added
   twice).

| Variable | Format | Notes |
| --- | --- | --- |
| `VAEL_EXTRA_CA_CERTS` | Path to a PEM bundle (a single raw DER certificate is also accepted) | **Strict:** missing, oversized, or certificate-free file fails startup. Symlinks are rejected. |
| `NODE_EXTRA_CA_CERTS` | Same | Same rules; useful when migrating Node scripts/services. |
| `SSL_CERT_FILE` | Same | Regular-file symlinks **are** followed (the standard OS layout, e.g. Ubuntu's `/usr/lib/ssl/cert.pem` → `/etc/ssl/certs/ca-certificates.crt`). |
| `SSL_CERT_DIR` | Path to a directory of certificates | Only consulted in `--use-openssl-ca` mode; explicit-but-unreadable is a startup error there. |

Limits: each explicitly configured file is capped at 4 MiB, extras may add
at most 512 certificates cumulatively, and the resolved store is capped at
1,024 certificates total. Every file — extras included — is validated as
X.509 trust anchors during parsing, so a non-certificate block in an
explicit file fails closed at startup rather than being silently skipped.

Because extras *append* to the base store, the corporate-CA recipe keeps
public TLS working too; you never have to choose between the company CA and
the public Web PKI:

```sh
VAEL_EXTRA_CA_CERTS=/etc/pki/tls/certs/corp-ca.pem vjs fetch-api.vts
# bundled Mozilla roots  +  your corporate CA, in one store
```

Note the interaction with the default: with no extra-CA variable set and the
bundled mode, resolution is lazy (first TLS use). As soon as any extra-CA
variable is present — or a non-bundled mode is selected — the store resolves
eagerly at startup, so a typo'd `VAEL_EXTRA_CA_CERTS` path fails immediately
instead of at the first fetch.

## Examples

### Corporate HTTPS proxy / self-signed internal CA (Linux)

Install the CA into the distro bundle **or** just point at the PEM — the
append behaviour makes the env var the zero-install option:

```sh
# Option A: append to the bundled store (works everywhere, incl. containers)
VAEL_EXTRA_CA_CERTS=$HOME/.pki/corp-ca.pem vjs internal-api.vts

# Option B: trust exactly what the OS trusts
vjs --use-system-ca internal-api.vts

# Option C: OpenSSL-style locations (e.g. existing SSL_CERT_* shell env)
vjs --use-openssl-ca internal-api.vts
```

### macOS

`--use-system-ca` exits with an error on macOS (see above). Export the CA
from Keychain to PEM once, then append it:

```sh
security find-certificate -a -c "Your Company CA" -p > ~/corp-ca.pem
VAEL_EXTRA_CA_CERTS=$HOME/corp-ca.pem vjs internal-api.vts
```

If your macOS setup already maintains an OpenSSL bundle (`/etc/ssl/cert.pem`
ships with the OS), `--use-openssl-ca` reads it directly.

### Windows

Same story: no native-store mode, so append:

```powershell
# PowerShell: export the corporate CA from the machine store to a PEM file,
# then:
$env:VAEL_EXTRA_CA_CERTS = "C:\pki\corp-ca.pem"
vjs internal-api.vts
```

### Docker / Alpine

Alpine images ship without CA certificates by default, but the bundled
store needs no files at all:

```dockerfile
FROM alpine:3
COPY vjs /usr/local/bin/vjs
COPY app.vts /app/app.vts
ENTRYPOINT ["vjs", "--use-bundled-ca", "/app/app.vts"]
```

For an internal CA, bake the PEM into the image and append it (or install
`ca-certificates` and use `--use-openssl-ca` / `--use-system-ca` so the
distro bundle at `/etc/ssl/cert.pem` is picked up):

```sh
apk add --no-cache ca-certificates
VAEL_EXTRA_CA_CERTS=/app/corp-ca.pem vjs internal-api.vts
```

### CI

Pin the trust source explicitly so runners can't silently change it. The
bundled store is the most reproducible baseline; append the CI-issued CA
when the job talks to internal services:

```sh
# public endpoints only — fully hermetic, no host store involved
vjs --use-bundled-ca fetch-release.vts

# internal endpoint behind a private PKI
VAEL_EXTRA_CA_CERTS=$CI_PKI_CA vjs --use-bundled-ca fetch-internal.vts
```

A missing `VAEL_EXTRA_CA_CERTS` file in CI fails at startup (exit non-zero,
`VAEL_EXTRA_CA_CERTS: cannot read CA file ...`) — fail closed rather than
fetching with the wrong roots.

## Which mode should I pick?

| Situation | Choice |
| --- | --- |
| Public HTTPS, any platform | Default bundled (`--use-bundled-ca` or no flag) |
| Public HTTPS in a minimal container | Default bundled — no CA files needed |
| Must match the distro trust store (Linux/BSD) | `--use-system-ca` |
| Existing OpenSSL env (`SSL_CERT_FILE`/`SSL_CERT_DIR`) to honor | `--use-openssl-ca` |
| Corporate/private CA on any platform | Default bundled **plus** `VAEL_EXTRA_CA_CERTS=<pem>` |
| macOS / Windows "system store" | Not available; export a PEM and use `VAEL_EXTRA_CA_CERTS` |

Network *permission* to connect at all is a separate gate — see
[Permissions](/guides/permissions/) (`--allow-net=connect@host:...`). CA
selection only decides which certificates those connections trust.

See also [Commands & Flags](/cli/commands/#ca-certificates-ca-root-stores).
