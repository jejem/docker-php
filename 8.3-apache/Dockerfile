FROM php:8.3-apache
LABEL maintainer="Jérémy \"Jejem\" Desvages <jejem@phyrexia.org>"

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        $PHPIZE_DEPS \
        libtool \
        elinks \
        git \
        libcurl4-openssl-dev \
        libfreetype6-dev \
        libicu-dev \
        libjpeg62-turbo-dev \
        libmagickwand-dev \
        libmemcached-dev \
        libpng-dev \
        libssl-dev \
        libzip-dev \
        libzstd-dev \
        locales \
        unzip \
        zlib1g-dev \
    ; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    echo "en_GB ISO-8859-1" > /etc/locale.gen; \
    echo "en_GB.ISO-8859-15 ISO-8859-15" >> /etc/locale.gen; \
    echo "en_GB.UTF-8 UTF-8" >> /etc/locale.gen; \
    echo "fr_FR ISO-8859-1" >> /etc/locale.gen; \
    echo "fr_FR@euro ISO-8859-15" >> /etc/locale.gen; \
    echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen; \
    echo "LANG=\"fr_FR.UTF-8\"" > /etc/default/locale; \
    DEBIAN_FRONTEND=noninteractive dpkg-reconfigure locales

RUN set -eux; \
    rm -f /etc/localtime; \
    cp -f /usr/share/zoneinfo/Europe/Paris /etc/localtime; \
    echo "Europe/Paris" > /etc/timezone; \
    DEBIAN_FRONTEND=noninteractive dpkg-reconfigure tzdata

RUN set -eux; \
    echo "RemoteIPHeader X-Forwarded-For" > /etc/apache2/conf-available/remoteip.conf; \
    echo "RemoteIPTrustedProxy 10.0.0.0/8" >> /etc/apache2/conf-available/remoteip.conf; \
    echo "RemoteIPTrustedProxy 172.16.0.0/12" >> /etc/apache2/conf-available/remoteip.conf; \
    echo "RemoteIPTrustedProxy 192.168.0.0/16" >> /etc/apache2/conf-available/remoteip.conf; \
    echo "LogFormat \"%v:%p %a %l %u %t \\\"%r\\\" %>s %O \\\"%{Referer}i\\\" \\\"%{User-Agent}i\\\"\" vhost_combined" >> /etc/apache2/conf-available/remoteip.conf; \
    echo "LogFormat \"%a %l %u %t \\\"%r\\\" %>s %O \\\"%{Referer}i\\\" \\\"%{User-Agent}i\\\"\" combined" >> /etc/apache2/conf-available/remoteip.conf; \
    echo "LogFormat \"%a %l %u %t \\\"%r\\\" %>s %O\" common" >> /etc/apache2/conf-available/remoteip.conf

RUN set -eux; \
    a2enconf \
        remoteip \
    ; \
    a2enmod \
        expires \
        headers \
        http2 \
        remoteip \
        rewrite \
    ; \
    a2dismod -f \
        deflate \
    ;

RUN set -eux; \
    ln -s /usr/local/bin/php /usr/bin/php; \
    ln -s php.ini-production "$PHP_INI_DIR/php.ini"; \
    echo 'variables_order = "EGPCS"' > "$PHP_INI_DIR/conf.d/99-env.ini"; \
    docker-php-ext-enable opcache

RUN set -eux; \
    docker-php-ext-configure gd --with-freetype --with-jpeg; \
    docker-php-ext-install -j"$(nproc)" \
        curl \
        gd \
        gettext \
        intl \
        mysqli \
        pdo_mysql \
        sysvsem \
        zip \
    ;

COPY --from=ghcr.io/php/pie:bin /pie /usr/local/bin/pie

RUN set -eux; \
    pie install igbinary/igbinary:@RC; \
    pie install msgpack/msgpack-php; \
    mv "$PHP_INI_DIR/conf.d/docker-php-ext-igbinary.ini" "$PHP_INI_DIR/conf.d/10-docker-php-ext-igbinary.ini"; \
    mv "$PHP_INI_DIR/conf.d/docker-php-ext-msgpack.ini" "$PHP_INI_DIR/conf.d/10-docker-php-ext-msgpack.ini"; \
    pie install apcu/apcu; \
    pie install imagick/imagick; \
    pie install --enable-memcached-igbinary --enable-memcached-json --enable-memcached-msgpack --with-zstd php-memcached/php-memcached; \
    pie install google/protobuf-ext; \
    pie install open-telemetry/ext-opentelemetry; \
    pie install --enable-redis-igbinary --enable-redis-msgpack --enable-redis-zstd phpredis/phpredis; \
    pie install xdebug/xdebug; \
    rm -f "$PHP_INI_DIR/conf.d/docker-php-ext-xdebug.ini"

RUN set -eux; \
    echo "opentelemetry.attr_hooks_enabled = On" >> "$PHP_INI_DIR/conf.d/docker-php-ext-opentelemetry.ini"

COPY --from=composer /usr/bin/composer /usr/local/bin/composer
