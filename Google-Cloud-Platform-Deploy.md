The application was deployed on a GCP instance.

To run the project at the root of the instance, we defined a specific `Dockerfile` to build a custom image for the application. 

Here is the `Dockerfile` used:

```Dockerfile
FROM php:8.3.11-apache
RUN apt-get update -y && apt-get install -y openssl zip unzip git
RUN docker-php-ext-install pdo_mysql
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
COPY . /var/www/html
RUN sed -i 's|/var/www/html|/var/www/html/public|g' /etc/apache2/sites-available/000-default.conf
COPY ./public/.htaccess /var/www/html/public/.htaccess
WORKDIR /var/www/html
RUN composer install \
    --ignore-platform-reqs \
    --no-interaction \
    --no-plugins \
    --no-scripts \
    --prefer-dist

RUN php artisan key:generate
RUN php artisan migrate
RUN chmod -R 777 storage
RUN a2enmod rewrite
RUN service apache2 restart
```

> A free subdomain was acquired using NO-IP, called **pawtopia.sytes.net**, and an SSL certificate was generated to enable HTTPS via Certbot. You can find instructions for setting up the SSL certificate here: [Certbot Instructions](https://certbot.eff.org/instructions?ws=apache&os=pip&tab=standard).

Currently, we do not have an automated script for updating dependencies or applying repository changes, so these steps need to be done manually.