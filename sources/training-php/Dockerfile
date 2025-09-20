FROM php:7.4-apache

# Cài đặt extension kết nối MySQL
RUN docker-php-ext-install mysqli pdo pdo_mysql


# Bật mod_rewrite (nếu cần routing)
RUN a2enmod rewrite

WORKDIR /var/www/html

# Copy code vào container (khi build)
COPY . /var/www/html/

RUN chown -R www-data:www-data /var/www/html
