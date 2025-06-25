FROM composer AS composer_pull_through_cache
FROM dunglas/frankenphp AS base

# Install required PHP extensions
RUN install-php-extensions \
    opcache \
    pcntl \
    pdo_pgsql \
    sockets \
    zip

# Copy application files
COPY . /app

# Install unzip package required by Composer
RUN apt-get update && \
    apt-get install -y libnss3-tools unzip

# Install Composer and application dependencies
COPY --from=composer_pull_through_cache /usr/bin/composer /usr/local/bin/composer
RUN composer install --prefer-dist

# Clean up packages
RUN apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives /tmp/* /var/tmp/*

FROM base AS local

COPY ./docker/frankenphp/Caddyfile.local /etc/caddy/Caddyfile

# Copy PHP INI file optimized for local development
COPY ./docker/frankenphp/php.local.ini $PHP_INI_DIR/php.ini

# Temporarily disable checks to determine if extension can be enabled. Otherwise, the Docker image build will break.
ENV IPE_SKIP_CHECK=1
RUN install-php-extensions xdebug
ENV IPE_SKIP_CHECK=0

FROM base AS remote

ARG USER=1000

# Copy PHP INI file optimized for remote deployments
COPY ./docker/frankenphp/php.remote.ini $PHP_INI_DIR/php.ini

# Run as a non-root user
RUN useradd ${USER} && \
    setcap CAP_NET_BIND_SERVICE=+eip /usr/local/bin/frankenphp && \
    chown -R ${USER}:${USER} /data/caddy && \
    chown -R ${USER}:${USER} /config/caddy && \
    chown -R ${USER}:${USER} /app

# Execute commands as non-root user
USER ${USER}:${USER}

# Cache package manifest
RUN php artisan package:discover

FROM remote AS debug

USER 0:0

# Install valgrind package required to debug segfaults
RUN apt-get update && \
    apt-get install -y gdb valgrind

# Clean up packages
RUN apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives /tmp/* /var/tmp/*

USER ${USER}:${USER}

ENTRYPOINT ["sleep", "infinity"]
