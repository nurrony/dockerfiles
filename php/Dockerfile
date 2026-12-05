# syntax=docker/dockerfile:1

# ============================================================
# PHP-FPM + Apache runtime (Debian) - multi-stage
#
#   ext-installer  source of the install-php-extensions helper
#        |
#   php-ext-build  compiles the PHP extensions (toolchain stays here)
#        |  extensions + conf.d + runtime-package list
#        v
#   base           OS packages, timezone, CA certificates   (independent of
#        |         php-ext-build, so it caches / builds separately)
#        v
#   runtime        base + extensions + PHP/Apache/supervisor config  [default]
#
# Build args (all optional; normally supplied by ./build-php-image):
#   PHP_VERSION              PHP version                       (8.4)
#   BUILD_ENV                development | production         (production)
#   PHP_EXTENSIONS_REQUIRED  must install; build fails otherwise
#   PHP_EXTENSIONS_OPTIONAL  best effort; failures only warn
#   PHP_EXTENSIONS_EXTRA     ad-hoc extras, treated as required
#   APACHE_MODULES           extra Apache modules to enable    (rewrite deflate)
#   APT_PACKAGES             extra Debian packages (installed with apt-get)
#   IMAGE_VERSION / IMAGE_BUILD_DATE   image labels
# Debug a single stage with:  --target php-ext-build | base
# ============================================================

ARG PHP_VERSION=8.4
ARG TZ=UTC
ARG EXT_INSTALLER_IMAGE=ghcr.io/mlocati/php-extension-installer:latest

# ============================================================
# Stage: ext-installer
# ============================================================
FROM ${EXT_INSTALLER_IMAGE} AS ext-installer

# ============================================================
# Stage: php-ext-build
# Everything compiled here is discarded; only the finished
# extensions are copied into the runtime stage.
# ============================================================
FROM php:${PHP_VERSION}-fpm AS php-ext-build

ARG \
  HTTP_PROXY \
  HTTPS_PROXY \
  NO_PROXY \
  http_proxy \
  https_proxy \
  no_proxy \
  PHP_EXTENSIONS_REQUIRED="" \
  PHP_EXTENSIONS_OPTIONAL="" \
  PHP_EXTENSIONS_EXTRA=""

COPY --from=ext-installer \
    /usr/bin/install-php-extensions \
    /usr/local/bin/install-php-extensions

RUN set -eux; \
  export HTTP_PROXY="${HTTP_PROXY:-${http_proxy:-}}"; \
  export HTTPS_PROXY="${HTTPS_PROXY:-${https_proxy:-}}"; \
  export NO_PROXY="${NO_PROXY:-${no_proxy:-}}"; \
  export http_proxy="${http_proxy:-${HTTP_PROXY:-}}"; \
  export https_proxy="${https_proxy:-${HTTPS_PROXY:-}}"; \
  export no_proxy="${no_proxy:-${NO_PROXY:-}}"; \
  \
  if [ -n "$PHP_EXTENSIONS_REQUIRED" ]; then \
    install-php-extensions $PHP_EXTENSIONS_REQUIRED; \
  fi; \
  if [ -n "$PHP_EXTENSIONS_EXTRA" ]; then \
    install-php-extensions $PHP_EXTENSIONS_EXTRA; \
  fi; \
  for ext in $PHP_EXTENSIONS_OPTIONAL; do \
    install-php-extensions "$ext" \
      || echo "WARNING: optional PHP extension '${ext}' could not be installed - skipping" >&2; \
  done; \
  \
  mkdir -p /opt; \
  find /usr/local/lib/php/extensions -type f -name '*.so' -exec ldd '{}' + \
    | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' \
    | sort -u \
    | xargs -r dpkg-query --search \
    | cut -d: -f1 \
    | sort -u \
    > /opt/php-ext-rundeps

# ============================================================
# Stage: base
# OS packages, timezone and CA certificates
# ============================================================
FROM php:${PHP_VERSION}-fpm AS base

ARG \
  TZ \
  HTTP_PROXY \
  HTTPS_PROXY \
  NO_PROXY \
  http_proxy \
  https_proxy \
  no_proxy \
  APT_PACKAGES=""

ENV \
  TZ=${TZ} \
  CURL_HOME=/tmp \
  APACHE_DOCUMENT_ROOT=/var/www/html \
  APACHE_SERVER_NAME=localhost \
  APACHE_RUN_USER=www-data \
  APACHE_RUN_GROUP=www-data \
  APACHE_RUN_DIR=/tmp/apache2 \
  APACHE_LOCK_DIR=/tmp/apache2/lock \
  APACHE_PID_FILE=/tmp/apache2/apache2.pid \
  APACHE_LOG_DIR=/var/log/apache2 \
  SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
  CURL_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt \
  PHP_INI_SCAN_DIR="/usr/local/etc/php/conf.d:/usr/local/etc/php/conf.d/custom"

RUN \
  set -eux; \
  export HTTP_PROXY="${HTTP_PROXY:-${http_proxy:-}}"; \
  export HTTPS_PROXY="${HTTPS_PROXY:-${https_proxy:-}}"; \
  export NO_PROXY="${NO_PROXY:-${no_proxy:-}}"; \
  export http_proxy="${http_proxy:-${HTTP_PROXY:-}}"; \
  export https_proxy="${https_proxy:-${HTTPS_PROXY:-}}"; \
  export no_proxy="${no_proxy:-${NO_PROXY:-}}"; \
  export DEBIAN_FRONTEND=noninteractive; \
  apt-get update; \
  apt-get install -y --no-install-recommends \
    apache2 \
    supervisor \
    ca-certificates \
    tzdata \
    openssl \
    ${APT_PACKAGES}; \
  test -f "/usr/share/zoneinfo/${TZ}"; \
  ln -snf "/usr/share/zoneinfo/${TZ}" /etc/localtime; \
  echo "${TZ}" > /etc/timezone; \
  update-ca-certificates; \
  apt-get clean -y; \
  apt-get autoclean -y; \
  apt purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; \
  rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# ============================================================
# Stage: runtime (default target)
# ============================================================
FROM base AS runtime

ARG \
  PHP_VERSION \
  HTTP_PROXY \
  HTTPS_PROXY \
  NO_PROXY \
  http_proxy \
  https_proxy \
  no_proxy \
  BUILD_ENV=production \
  APACHE_MODULES="rewrite deflate"

# ============================================================
# PHP extensions (built in php-ext-build)
# ============================================================
COPY --from=php-ext-build /usr/local/lib/php/extensions/ /usr/local/lib/php/extensions/
COPY --from=php-ext-build /usr/local/etc/php/conf.d/ /usr/local/etc/php/conf.d/
COPY --from=php-ext-build /opt/php-ext-rundeps /opt/php-ext-rundeps

# Install the shared-library packages the extensions link against, then make
# sure PHP starts without any "Unable to load dynamic library" warning.
RUN set -eux; \
  export HTTP_PROXY="${HTTP_PROXY:-${http_proxy:-}}"; \
  export HTTPS_PROXY="${HTTPS_PROXY:-${https_proxy:-}}"; \
  export NO_PROXY="${NO_PROXY:-${no_proxy:-}}"; \
  export http_proxy="${http_proxy:-${HTTP_PROXY:-}}"; \
  export https_proxy="${https_proxy:-${HTTPS_PROXY:-}}"; \
  export no_proxy="${no_proxy:-${NO_PROXY:-}}"; \
  export DEBIAN_FRONTEND=noninteractive; \
  if [ -s /opt/php-ext-rundeps ]; then \
    apt-get update; \
    apt-get install -y --no-install-recommends $(cat /opt/php-ext-rundeps); \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*; \
  fi; \
  rm -f /opt/php-ext-rundeps; \
  out="$(php -d display_errors=stderr -d display_startup_errors=1 -r 'echo "ok";' 2>&1)"; \
  if [ "$out" != "ok" ]; then \
    echo "ERROR: PHP does not start cleanly with the installed extensions:" >&2; \
    echo "$out" >&2; \
    exit 1; \
  fi; \
  echo "PHP modules: $(php -m | grep -v '^\[' | tr '\n' ' ')"

# ============================================================
# Directories
# ============================================================
RUN set -eux; \
    mkdir -p \
      /var/www/html \
      /var/www/.composer \
      /var/www/.cache \
      /tmp/apache2/lock \
      /var/log/apache2 \
      /tmp/supervisor \
      /etc/apache2/runtime-conf \
      /etc/apache2/ssl \
      /etc/supervisor/conf.d/custom \
      /usr/local/etc/php/conf.d/custom; \
    rm -f /var/www/html/index.html

# ============================================================
# PHP Configuration
# ============================================================
RUN set -eux; \
    case "${BUILD_ENV}" in \
        production|development) ;; \
        *) echo "ERROR: Invalid BUILD_ENV: ${BUILD_ENV}"; exit 1 ;; \
    esac; \
    mv "$PHP_INI_DIR/php.ini-${BUILD_ENV}" "$PHP_INI_DIR/php.ini"

RUN set -eux; \
    { \
        echo 'expose_php = Off'; \
        echo 'display_errors = Off'; \
        echo 'display_startup_errors = Off'; \
        echo 'allow_url_fopen = Off'; \
        echo 'allow_url_include = Off'; \
        echo 'session.cookie_httponly = 1'; \
        echo 'session.cookie_secure = 1'; \
        echo 'session.use_strict_mode = 1'; \
        echo 'session.upload_progress.enabled = 0'; \
        echo 'disable_functions = exec,passthru,shell_exec,system,proc_open,popen,parse_ini_file,show_source'; \
    } > "$PHP_INI_DIR/conf.d/99-security.ini"; \
    { \
        echo 'opcache.enable=1'; \
        echo 'opcache.memory_consumption=256'; \
        echo 'opcache.interned_strings_buffer=16'; \
        echo 'opcache.max_accelerated_files=100000'; \
        echo 'opcache.validate_timestamps=1'; \
        echo 'opcache.revalidate_freq=0'; \
        echo 'opcache.max_wasted_percentage=10'; \
        echo 'opcache.save_comments=1'; \
    } > "$PHP_INI_DIR/conf.d/99-opcache.ini"

# ============================================================
# PHP-FPM Configuration
# ============================================================
RUN cat > /usr/local/etc/php-fpm.d/www.conf <<'EOF'
[www]

user = www-data
group = www-data

listen = 127.0.0.1:9000
listen.backlog = 511

pm = dynamic
pm.max_children = 30
pm.start_servers = 4
pm.min_spare_servers = 2
pm.max_spare_servers = 8
pm.max_requests = 500

clear_env = no

catch_workers_output = yes
decorate_workers_output = no

security.limit_extensions = .php

access.log = /proc/self/fd/2
slowlog = /proc/self/fd/2
request_slowlog_timeout = 5s
request_terminate_timeout = 300s

php_admin_flag[log_errors] = on
php_admin_value[error_log] = /proc/self/fd/2

env[HTTP_PROXY] = $HTTP_PROXY
env[HTTPS_PROXY] = $HTTPS_PROXY
env[NO_PROXY] = $NO_PROXY

env[http_proxy] = $http_proxy
env[https_proxy] = $https_proxy
env[no_proxy] = $no_proxy

env[SSL_CERT_FILE] = $SSL_CERT_FILE
env[CURL_CA_BUNDLE] = $CURL_CA_BUNDLE
env[REQUESTS_CA_BUNDLE] = $REQUESTS_CA_BUNDLE

EOF

# The base image's zz-docker.conf is read after www.conf and sets "listen = 9000",
# which would expose FastCGI on every interface. Keep it on loopback.
RUN set -eux; \
    if [ -f /usr/local/etc/php-fpm.d/zz-docker.conf ]; then \
        sed -i -E 's/^listen[[:space:]]*=.*/listen = 127.0.0.1:9000/' \
            /usr/local/etc/php-fpm.d/zz-docker.conf; \
    fi

# ============================================================
# Apache Configuration
# ============================================================
# Listen on the unprivileged ports 8080 / 8443, log errors to stderr, and drop
# Debian's default site and access-log / security snippets (replaced below and
# by the runtime vhosts generated in start-apache).
RUN set -eux; \
    printf '%s\n' \
        'Listen 8080' \
        'Listen 8443' \
        > /etc/apache2/ports.conf; \
    \
    sed -i -E 's|^ErrorLog .*|ErrorLog /dev/stderr|' /etc/apache2/apache2.conf; \
    \
    printf '%s\n' \
        'ServerName localhost' \
        'IncludeOptional /etc/apache2/runtime-conf/*.conf' \
        >> /etc/apache2/apache2.conf; \
    \
    a2dissite 000-default default-ssl; \
    a2disconf other-vhosts-access-log serve-cgi-bin security

# ==================================================================================
# Apache Modules
# rewrite, proxy, proxy_fcgi, headers and ssl are always enabled (PHP-FPM handler,
# security headers, HTTPS vhost). APACHE_MODULES adds more; "mod_x" and
# "x_module" spellings are accepted. An unknown module fails the build - add
# the Debian package that provides it (e.g. libapache2-mod-*) to APT_PACKAGES.
# ==================================================================================
RUN set -eux; \
  a2dismod mpm_prefork || true; \
  a2dismod mpm_worker || true; \
  a2enmod mpm_event || true; \
  \
  for module in rewrite proxy proxy_fcgi headers ssl ${APACHE_MODULES}; do \
    module="${module#mod_}"; \
    module="${module%_module}"; \
    \
    case "$module" in \
      ""|*[!a-z0-9_]*) \
        echo "ERROR: Invalid Apache module name: ${module}" >&2; \
        exit 1 ;; \
    esac; \
    \
    a2enmod "$module" || { \
      echo "ERROR: Apache module '${module}' is not available (add the package that provides it to APT_PACKAGES)" >&2; \
      exit 1; \
    }; \
  done

# ==================================================================================
# Apache Security
# ==================================================================================
RUN cat > /etc/apache2/conf-available/99-security.conf <<'EOF'
ServerTokens Prod
ServerSignature Off
TraceEnable Off

Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-XSS-Protection "1; mode=block"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
EOF

RUN a2enconf 99-security

# Fail the build early if the module / security configuration is invalid.
RUN /usr/sbin/apache2 -t

# ==================================================================================
# Container Entrypoint
# Proxy + Custom CA Initialization
# ==================================================================================
RUN cat > /usr/local/bin/container-entrypoint <<'EOF'
#!/bin/sh
# ==============================================================================
# WARNING: This file is autogenerated. Do not edit it manually.
# Any manual changes will be overwritten the next time this file is generated.
# ==============================================================================
set -eu

# Runtime directories live under /tmp, which may be a fresh tmpfs
mkdir -p /tmp/supervisor

# ============================================================
# Proxy Configuration
# ============================================================
export HTTP_PROXY="${HTTP_PROXY:-${http_proxy:-}}"
export HTTPS_PROXY="${HTTPS_PROXY:-${https_proxy:-}}"
export NO_PROXY="${NO_PROXY:-${no_proxy:-}}"

export http_proxy="${http_proxy:-$HTTP_PROXY}"
export https_proxy="${https_proxy:-$HTTPS_PROXY}"
export no_proxy="${no_proxy:-$NO_PROXY}"

# ============================================================
# CA Configuration
# ============================================================
SYSTEM_CA="/etc/ssl/certs/ca-certificates.crt"
CUSTOM_CA="${CUSTOM_CA_BUNDLE:-}"

if [ ! -s "$SYSTEM_CA" ] || [ ! -r "$SYSTEM_CA" ]; then
    echo "ERROR: System CA bundle is missing or unreadable: $SYSTEM_CA"
    exit 1
fi

if [ -n "$CUSTOM_CA" ]; then

    if [ ! -f "$CUSTOM_CA" ] || [ ! -s "$CUSTOM_CA" ] || [ ! -r "$CUSTOM_CA" ]; then
        echo "ERROR: Custom CA bundle is missing or unreadable: $CUSTOM_CA"
        exit 1
    fi

    if ! grep -q -- '-----BEGIN CERTIFICATE-----' "$CUSTOM_CA"; then
        echo "ERROR: Custom CA bundle does not contain PEM certificates."
        exit 1
    fi

    COMBINED_CA="/tmp/combined-ca-bundle.crt"
    TEMP_CA="${COMBINED_CA}.tmp"

    if ! cat "$SYSTEM_CA" "$CUSTOM_CA" > "$TEMP_CA"; then
        echo "ERROR: Failed to combine CA bundles."
        rm -f "$TEMP_CA"
        exit 1
    fi

    if ! openssl crl2pkcs7 -nocrl -certfile "$TEMP_CA" \
        | openssl pkcs7 -print_certs -noout >/dev/null 2>&1; then
        echo "ERROR: Invalid PEM certificates in combined CA bundle."
        rm -f "$TEMP_CA"
        exit 1
    fi

    chmod 0644 "$TEMP_CA"
    mv "$TEMP_CA" "$COMBINED_CA"

    export SSL_CERT_FILE="$COMBINED_CA"
    export CURL_CA_BUNDLE="$COMBINED_CA"
    export REQUESTS_CA_BUNDLE="$COMBINED_CA"
    export GIT_SSL_CAINFO="$COMBINED_CA"
    export NODE_EXTRA_CA_CERTS="$COMBINED_CA"

    echo "Custom CA bundle enabled: $CUSTOM_CA"

else

    export SSL_CERT_FILE="${SSL_CERT_FILE:-$SYSTEM_CA}"
    export CURL_CA_BUNDLE="${CURL_CA_BUNDLE:-$SSL_CERT_FILE}"
    export REQUESTS_CA_BUNDLE="${REQUESTS_CA_BUNDLE:-$SSL_CERT_FILE}"
    export GIT_SSL_CAINFO="${GIT_SSL_CAINFO:-$SSL_CERT_FILE}"

    echo "Using system CA bundle: $SSL_CERT_FILE"

fi

if [ ! -s "$SSL_CERT_FILE" ] || [ ! -r "$SSL_CERT_FILE" ]; then
    echo "ERROR: Active SSL trust bundle is invalid."
    exit 1
fi

# ============================================================
# Diagnostics
# ============================================================
echo "Proxy configuration:"
[ -n "$HTTP_PROXY" ] && echo "HTTP proxy configured"
[ -n "$HTTPS_PROXY" ] && echo "HTTPS proxy configured"
[ -n "$NO_PROXY" ] && echo "NO_PROXY configured"

exec "$@"
EOF

RUN chmod +x /usr/local/bin/container-entrypoint

RUN cat > /usr/local/bin/start-apache <<'EOF'
# ==================================================================================
# WARNING: This file is autogenerated. Do not edit it manually.
# Any manual changes will be overwritten the next time this file is generated.
# ==================================================================================
#!/bin/sh
set -eu

DOCUMENT_ROOT="${APACHE_DOCUMENT_ROOT:-/var/www/html}"
SERVER_NAME="${APACHE_SERVER_NAME:-localhost}"

CERT="${APACHE_SSL_CERT:-/etc/apache2/ssl/server.crt}"
KEY="${APACHE_SSL_KEY:-/etc/apache2/ssl/server.key}"
CHAIN="${APACHE_SSL_CHAIN:-}"

RUNTIME_CONF="/etc/apache2/runtime-conf"

HTTP_CONFIG="${RUNTIME_CONF}/http-vhost.conf"
SSL_CONFIG="${RUNTIME_CONF}/ssl-vhost.conf"

# ============================================================
# Apache environment (Debian's apache2.conf reads these variables;
# we run the apache2 binary directly instead of apache2ctl/envvars)
# ============================================================
export APACHE_RUN_USER="${APACHE_RUN_USER:-www-data}"
export APACHE_RUN_GROUP="${APACHE_RUN_GROUP:-www-data}"
export APACHE_RUN_DIR="${APACHE_RUN_DIR:-/tmp/apache2}"
export APACHE_LOCK_DIR="${APACHE_LOCK_DIR:-${APACHE_RUN_DIR}/lock}"
export APACHE_PID_FILE="${APACHE_PID_FILE:-${APACHE_RUN_DIR}/apache2.pid}"
export APACHE_LOG_DIR="${APACHE_LOG_DIR:-/var/log/apache2}"

mkdir -p "$APACHE_RUN_DIR" "$APACHE_LOCK_DIR"

# ============================================================
# Validate DocumentRoot
# ============================================================
case "$DOCUMENT_ROOT" in
    /*) ;;
    *)
        echo "ERROR: APACHE_DOCUMENT_ROOT must be absolute."
        exit 1
        ;;
esac

case "$DOCUMENT_ROOT" in
    *[!a-zA-Z0-9_./-]*)
        echo "ERROR: Invalid APACHE_DOCUMENT_ROOT."
        exit 1
        ;;
esac

if [ ! -d "$DOCUMENT_ROOT" ] || \
   [ ! -r "$DOCUMENT_ROOT" ] || \
   [ ! -x "$DOCUMENT_ROOT" ]; then
    echo "ERROR: DocumentRoot missing or inaccessible: $DOCUMENT_ROOT"
    exit 1
fi

# ============================================================
# Validate ServerName
# ============================================================
case "$SERVER_NAME" in
    ""|*[!a-zA-Z0-9.*_-]*)
        echo "ERROR: Invalid APACHE_SERVER_NAME."
        exit 1
        ;;
esac

echo "Apache DocumentRoot: $DOCUMENT_ROOT"
echo "Apache ServerName: $SERVER_NAME"

# ============================================================
# HTTP VirtualHost
# ============================================================
cat > "$HTTP_CONFIG" <<VHOST
<VirtualHost *:8080>

    ServerName ${SERVER_NAME}
    DocumentRoot "${DOCUMENT_ROOT}"

    DirectoryIndex index.php index.html

    <Directory "${DOCUMENT_ROOT}">
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    <FilesMatch "\.php$">
        SetHandler "proxy:fcgi://127.0.0.1:9000"
    </FilesMatch>

    ErrorLog /dev/stderr
    CustomLog /dev/stdout combined

</VirtualHost>
VHOST

# ============================================================
# SSL VirtualHost
# ============================================================
rm -f "$SSL_CONFIG"

CERT_EXISTS=false
KEY_EXISTS=false

[ -f "$CERT" ] && CERT_EXISTS=true
[ -f "$KEY" ] && KEY_EXISTS=true

if [ "$CERT_EXISTS" = true ] && [ "$KEY_EXISTS" = true ]; then

    if [ ! -r "$CERT" ] || [ ! -r "$KEY" ]; then
        echo "ERROR: SSL certificate or private key is unreadable."
        exit 1
    fi

    if [ -n "$CHAIN" ] && [ ! -r "$CHAIN" ]; then
        echo "ERROR: SSL chain file is unreadable: $CHAIN"
        exit 1
    fi

    # Validate certificate and private key.
    openssl x509 -in "$CERT" -noout
    openssl pkey -in "$KEY" -noout

    cat > "$SSL_CONFIG" <<VHOST
<VirtualHost *:8443>

    ServerName ${SERVER_NAME}
    DocumentRoot "${DOCUMENT_ROOT}"

    SSLEngine on

    SSLCertificateFile "${CERT}"
    SSLCertificateKeyFile "${KEY}"

    SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
    SSLHonorCipherOrder on
    SSLCompression off

    DirectoryIndex index.php index.html

    <Directory "${DOCUMENT_ROOT}">
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    <FilesMatch "\.php$">
        SetHandler "proxy:fcgi://127.0.0.1:9000"
    </FilesMatch>

    ErrorLog /dev/stderr
    CustomLog /dev/stdout combined

VHOST

    if [ -n "$CHAIN" ]; then
        echo "    SSLCertificateChainFile \"${CHAIN}\"" >> "$SSL_CONFIG"
    fi

    echo '</VirtualHost>' >> "$SSL_CONFIG"

    echo "HTTPS enabled on port 8443."

elif [ "$CERT_EXISTS" = true ] || \
     [ "$KEY_EXISTS" = true ] || \
     [ -n "$CHAIN" ]; then

    echo "ERROR: Incomplete SSL configuration."
    echo "Provide both certificate and private key."
    exit 1

else
    echo "SSL certificates not found. Starting HTTP only."
fi

# ============================================================
# Apache Validation
# ============================================================
echo "Validating Apache configuration..."

/usr/sbin/apache2 -t

echo "Apache virtual hosts:"
/usr/sbin/apache2 -S

# ============================================================
# Apache Foreground
# ============================================================
rm -f "$APACHE_PID_FILE"
exec /usr/sbin/apache2 -DFOREGROUND
EOF

RUN chmod +x /usr/local/bin/start-apache

# ============================================================
# Supervisor Configuration
# ============================================================
RUN cat > /etc/supervisor/supervisord.conf <<'EOF'
[supervisord]
nodaemon=true
user=www-data

logfile=/dev/null
logfile_maxbytes=0

pidfile=/tmp/supervisor/supervisord.pid
childlogdir=/tmp/supervisor

[include]
files=/etc/supervisor/conf.d/*.conf /etc/supervisor/conf.d/custom/*.conf
EOF

# ============================================================
# PHP-FPM Supervisor Program
# ============================================================
RUN cat > /etc/supervisor/conf.d/00-php-fpm.conf <<'EOF'
[program:php-fpm]

command=/usr/local/sbin/php-fpm --nodaemonize

autostart=true
autorestart=true

startsecs=2
startretries=3

priority=10

stopsignal=QUIT
stopasgroup=true
killasgroup=true
stopwaitsecs=30

redirect_stderr=true
stdout_logfile=/dev/fd/1
stdout_logfile_maxbytes=0
EOF

# ============================================================
# Apache Supervisor Program
# ============================================================
RUN cat > /etc/supervisor/conf.d/10-apache.conf <<'EOF'
[program:apache]

command=/usr/local/bin/start-apache

autostart=true
autorestart=true

startsecs=2
startretries=3

priority=20

stopsignal=TERM
stopasgroup=true
killasgroup=true
stopwaitsecs=30

redirect_stderr=true
stdout_logfile=/dev/fd/1
stdout_logfile_maxbytes=0
EOF

# ============================================================
# Final Permissions
# ============================================================
RUN set -eux; \
  chown -R www-data:www-data \
    /var/www \
    /tmp/apache2 \
    /var/log/apache2 \
    /tmp/supervisor \
    /etc/apache2/runtime-conf \
    /etc/apache2/ssl \
    /etc/supervisor/conf.d/custom \
    /usr/local/etc/php/conf.d/custom; \
  chmod 0755 \
    /usr/local/bin/container-entrypoint \
    /usr/local/bin/start-apache

# ============================================================
# Image metadata
# Declared last: these values change on every build, so keeping them at the
# end means they only invalidate the label layer, not the layers above.
# ============================================================
ARG \
  IMAGE_VERSION=1.0.0.build001 \
  IMAGE_BUILD_DATE="" \
  NODE_VERSION=""

LABEL maintainer="Nur Rony <pro.nmrony@gmail.com>" \
  org.opencontainers.image.version="${IMAGE_VERSION}" \
  org.opencontainers.image.created="${IMAGE_BUILD_DATE}" \
  org.opencontainers.image.title="PHP${PHP_VERSION} Debian Apache FPM for ${BUILD_ENV}" \
  org.opencontainers.image.description="Debian PHP-FPM Apache Application Runtime"

# ============================================================
# Runtime
# ============================================================
USER www-data

EXPOSE 8080 8443

STOPSIGNAL SIGTERM

ENTRYPOINT ["/usr/local/bin/container-entrypoint"]

CMD ["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/supervisord.conf"]
