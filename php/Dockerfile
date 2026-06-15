FROM php:8.4-fpm

RUN apt-get update && apt-get install -y \
    git \
    curl \
    unzip \
    libpq-dev \
    libzip-dev \
    zip \
    libicu-dev \
    libxml2-dev \
    && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-install \
    pdo \
    pdo_pgsql \
    pgsql \
    pdo_mysql \
    zip \
    intl \
    bcmath \
    opcache

ARG UID=1000
ARG GID=1000

RUN groupadd -g ${GID} app && useradd -u ${UID} -g ${GID} -m app

RUN sed -i 's/www-data/app/g' /usr/local/etc/php-fpm.d/www.conf

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

USER app

# Установка Mimo под app
RUN curl -fsSL https://mimo.xiaomi.com/install | bash

ENV PATH="/home/app/.mimocode/bin:${PATH}"

WORKDIR /var/www