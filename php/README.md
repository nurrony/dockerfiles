# PHP-FPM + Apache images (Debian & Alpine) for Modern PHP Application and Frameworks

Multi-stage, multi-architecture container images that run **PHP-FPM behind Apache**
(`mod_proxy_fcgi`) under **supervisord**, as a **non-root** user. Two variants are built
from this repository, each in a `dev` and a `prod` flavour:

| Variant | Dockerfile | Base image | Image tag (manifest) |
|---|---|---|---|
| `regular` (Debian) | `Dockerfile` | `php:<ver>-fpm` | `nmrony/php:8.4-apache-dev` / `…-apache-prod` |
| `alpine` | `Dockerfile.alpine` | `php:<ver>-fpm-alpine` | `nmrony/php:8.4-apache-alpine-dev` / `…-apache-alpine-prod` |

PHP extensions, Apache modules and OS packages are configured with plain-text list files,
and everything is built with the `build-php-image` script.

---

## Contents

- [Repository layout](#repository-layout)
- [How the image works](#how-the-image-works)
- [Running a container](#running-a-container)
- [Security defaults](#security-defaults)
- [Debian vs Alpine](#debian-vs-alpine)

---

## Repository layout

```
.
├── modules
│   ├── apache-modules.dev.txt
│   ├── apache-modules.txt
│   ├── apt-packages.alpine.dev.txt
│   ├── apt-packages.alpine.txt
│   ├── apt-packages.dev.txt
│   ├── apt-packages.txt
│   ├── php-extensions-extra.dev.txt
│   ├── php-extensions-extra.txt
│   ├── php-extensions-optional.dev.txt        # PHP dev extensions installed best-effort
│   ├── php-extensions-optional.txt
│   └── php-extensions-required.txt            # PHP extensions that must install
├── Dockerfile                                 # regular (Debian) variant
├── Dockerfile.alpine                          # alpine variant
├── README.md
└── build-php-image                            # build + manifest script (Docker or Podman)
```

---

## How the image works

### Process model

```
container-entrypoint        proxy + CA setup, then exec ->
└─ supervisord              runs as www-data
   ├─ php-fpm               127.0.0.1:9000  (loopback only)
   └─ start-apache          generates vhosts, validates config, runs Apache
        ├─ :8080  HTTP
        └─ :8443  HTTPS  (only when a certificate and key are present)
```

- Everything runs as the unprivileged `www-data` user, hence the high ports.
- Apache serves static files itself and hands `*.php` to PHP-FPM over FastCGI.
- `AllowOverride All` is enabled on the document root, so `.htaccess` files work
  (`rewrite` is in the default module list).
- All logs (Apache, PHP-FPM, supervisord programs) go to stdout/stderr.

### Multi-stage build

| Stage | Purpose |
|---|---|
| `ext-installer` | Source of the `install-php-extensions` helper (image overridable with `EXT_INSTALLER_IMAGE`). |
| `php-ext-build` | Installs required / extra / optional extensions, then records the shared-library packages they need. Discarded afterwards. |
| `base` | Apache, supervisor, CA certificates, timezone and your OS package list. Independent of `php-ext-build`, so it caches separately. |
| `runtime` | Copies the finished extensions into `base`, installs the libraries they link against, verifies PHP starts cleanly, then applies configuration. |

Build a single stage for debugging with `--target php-ext-build` or `--target base`.

Build-time checks that fail the build:

- a **required** or **extra** PHP extension cannot be installed (optional ones only warn);
- PHP prints a startup warning after the extensions are copied (e.g. a missing shared library);
- an Apache module is unknown or unavailable;
- `apache2 -t` / `httpd -t` rejects the final configuration.

---

### Naming

`-v` picks the Dockerfile and `-b` picks the environment. `regular` has no variant in the
tag; any other variant name is added to it.

| Command | Dockerfile | Per-arch image | Manifest |
|---|---|---|---|
| `-v regular -b dev` | `Dockerfile` | `nmrony/php:8.4-apache-arm64-dev` | `nmrony/php:8.4-apache-dev` |
| `-v regular -b prod` | `Dockerfile` | `nmrony/php:8.4-apache-arm64-prod` | `nmrony/php:8.4-apache-prod` |
| `-v alpine -b dev` | `Dockerfile.alpine` | `nmrony/php:8.4-apache-alpine-arm64-dev` | `nmrony/php:8.4-apache-alpine-dev` |
| `-v alpine -b prod` | `Dockerfile.alpine` | `nmrony/php:8.4-apache-alpine-arm64-prod` | `nmrony/php:8.4-apache-alpine-prod` |

`-b dev` sets `BUILD_ENV=development` and `-b prod` sets `BUILD_ENV=production`
(which selects PHP's `php.ini-development` / `php.ini-production`).

---

## Running a container

```bash
docker run -d --name app \
  -p 8080:8080 \
  -v "$PWD/public":/var/www/html \
  nmrony/php:8.4-apache-prod
```

> HTTPS is enabled automatically when a certificate **and** key exist:

```bash
docker run -d --name app -p 8080:8080 -p 8443:8443 \
  -v "$PWD/public":/var/www/html \
  -v "$PWD/certs":/etc/apache2/ssl:ro \
  nmrony/php:8.4-apache-prod            # expects server.crt and server.key
```

If only one of certificate/key is supplied, startup fails with *"Incomplete SSL configuration"*;
if neither is present, Apache starts with HTTP only.

### Running with Compose file

```yaml
services:
  app:
    image: nmrony/php:8.4-apache-dev
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "8443:8443"
    volumes:
      - ./webroot:/var/www/html:rw
```

### Runtime environment variables

| Variable | Default | Purpose |
|---|---|---|
| `APACHE_DOCUMENT_ROOT` | `/var/www/html` | Document root (absolute path; letters, digits, `_ . / -`) |
| `APACHE_SERVER_NAME` | `localhost` | Apache `ServerName` |
| `APACHE_SSL_CERT` | `/etc/apache2/ssl/server.crt` | TLS certificate |
| `APACHE_SSL_KEY` | `/etc/apache2/ssl/server.key` | TLS private key |
| `APACHE_SSL_CHAIN` | *(empty)* | Optional certificate chain file |
| `CUSTOM_CA_BUNDLE` | *(empty)* | PEM file of extra CAs, appended to the system bundle |
| `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` | *(empty)* | Proxy settings; upper- and lower-case variants are kept in sync and passed to PHP-FPM workers |

With `CUSTOM_CA_BUNDLE` set, the entrypoint validates the PEM, builds `/tmp/combined-ca-bundle.crt`
and exports `SSL_CERT_FILE`, `CURL_CA_BUNDLE`, `REQUESTS_CA_BUNDLE`, `GIT_SSL_CAINFO` and
`NODE_EXTRA_CA_CERTS` so PHP, curl and other tools trust it.

### Customising a running image

| Mount into | Effect |
|---|---|
| `/usr/local/etc/php/conf.d/custom/*.ini` | Extra PHP settings. Scanned **after** the built-in files, so they override the defaults. |
| `/etc/supervisor/conf.d/custom/*.conf` | Extra supervisor programs (queue workers, schedulers, …). |
| `/etc/apache2/ssl/` | TLS certificate and key. |
| `/var/www/html` | Your application. |

> **File ownership:** `www-data` is UID **33** on the Debian image and UID **82** on Alpine.
> Bind-mounted files must be readable by that UID.

---

## Security defaults

| Area | Setting |
|---|---|
| Process | Runs as `www-data`; unprivileged ports 8080 / 8443 |
| PHP-FPM | Listens on `127.0.0.1:9000` only; the base image's `zz-docker.conf` (`listen = 9000`) is rewritten to loopback |
| PHP | `expose_php`, `display_errors`, `display_startup_errors`, `allow_url_fopen`, `allow_url_include` off; `session.cookie_httponly=1`, `session.cookie_secure=1`, `session.use_strict_mode=1`; `disable_functions` = `exec, passthru, shell_exec, system, proc_open, popen, parse_ini_file, show_source` |
| OPcache | Enabled, 256 MB, `validate_timestamps=1`, `revalidate_freq=0` |
| Apache | `ServerTokens Prod`, `ServerSignature Off`, `TraceEnable Off`; `X-Content-Type-Options`, `X-Frame-Options: SAMEORIGIN`, `X-XSS-Protection`, `Referrer-Policy` headers |
| TLS | SSLv3, TLS 1.0 and TLS 1.1 disabled; compression off |

These apply to both `dev` and `prod`; `BUILD_ENV` only chooses which `php.ini-*` template is used.
Override PHP settings by mounting an `.ini` into `conf.d/custom`.

---

## Debian vs Alpine

| | Regular (`Dockerfile`) | Alpine (`Dockerfile.alpine`) |
|---|---|---|
| Base | `php:<ver>-fpm` | `php:<ver>-fpm-alpine` |
| OS packages | `apt-get` — `APT_PACKAGES` holds Debian names | `apk` — `APT_PACKAGES` holds Alpine names |
| Apache binary / layout | `apache2`, `/etc/apache2/{mods,conf,sites}-*` | `httpd`, `/etc/apache2/conf.d` |
| Module loading | `a2enmod` | `LoadModule` lines in `conf.d/00-custom-modules.conf` |
| Extension library detection | `ldd` + `dpkg-query` | `scanelf` |
| System CA bundle | `/etc/ssl/certs/ca-certificates.crt` | `/etc/ssl/cert.pem` |
| `www-data` UID | 33 | 82 |
| Apache runtime files | `/tmp/apache2` | `/tmp/apache2.pid` |

Maintainer: [Nur Rony](https://nurrony.info);
