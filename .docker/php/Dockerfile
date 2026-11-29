FROM php:8.5-fpm AS build

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer
COPY . /app

RUN apt update \
    && apt install unzip \
    && cd /app \
    && cp .env.dist .env \
    && composer install --no-dev

FROM php:8.5-fpm

COPY bin /app/bin
COPY composer.json /app/composer.json
COPY config /app/config
COPY LICENSE /app/LICENSE
COPY public /app/public
COPY src /app/src
COPY templates /app/templates

COPY --from=build /app/vendor /app/vendor

RUN mkdir -p /app/var/cache \
    && chown www-data: /app/var/cache \
    && mkdir -p /app/var/log \
    && chown www-data: /app/var/log \
    && mkdir -p /app/var/sessions \
    && chown www-data: /app/var/sessions \
    && apt update \
    && apt install -y libpq-dev \
    && docker-php-ext-install pdo pdo_pgsql \
    && apt clean \
    && echo "opcache.enable=1" > /usr/local/etc/php/conf.d/opcache.ini \
    && echo "opcache.memory_consumption=256" >> /usr/local/etc/php/conf.d/opcache.ini \
    && echo "opcache.max_accelerated_files=10000" >> /usr/local/etc/php/conf.d/opcache.ini

WORKDIR /app
