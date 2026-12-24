FROM php:8.4-fpm-alpine

# Install system dependencies for Drupal extensions and Drush
RUN apk add --no-cache \
    bash \
    git \
    unzip \
    icu-dev \
    libpng-dev \
    libjpeg-turbo-dev \
    libwebp-dev \
    freetype-dev \
    libzip-dev \
    mariadb-client

# Configure and install PHP extensions required by Drupal 11
RUN docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install -j$(nproc) \
        gd \
        intl \
        opcache \
        pdo_mysql \
        zip

# Install Composer 2
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Keep Composer cache writable regardless of container UID
ENV COMPOSER_HOME=/tmp/composer

WORKDIR /var/www/html
