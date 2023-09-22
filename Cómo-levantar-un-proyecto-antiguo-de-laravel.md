En este caso estaremos levantando un proyecto en Laravel 5.7, en mi caso levante un proyecto bastante grande, con muchos módulos y tenancy, Asi que les doy fe de que si funciona.

# Creación de la Image to Laravel 5.7
Se crea un directorio ./Docker-config dentro del proyecto de Laravel que quieran dockerizar ó clonan este repo y agregan este diorectorio dentro del proyecto

## Creamos un Dockerfile
        FROM php:7.4-apache

        ARG UID
        ARG APP_XDEBUG_HOST
        ARG APP_XDEBUG_PORT=9000

        RUN adduser -u ${UID} --disabled-password --gecos "" appuser || echo "User already exists."

        RUN apt-get update && apt-get install -y unzip git \
            && apt-get autoremove -y \
            && rm -r /var/lib/apt/lists/*

        COPY --from=mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/bin/
        RUN install-php-extensions pdo_mysql xdebug gd zip

        RUN ln -s $PHP_INI_DIR/php.ini-development $PHP_INI_DIR/php.ini

        RUN echo "xdebug.mode=debug" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
            && echo "xdebug.start_with_request = yes" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
            && echo "xdebug.client_port=${APP_XDEBUG_PORT}" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
            && echo "xdebug.client_host=${APP_XDEBUG_HOST}" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini

        COPY ./000-default.conf /etc/apache2/sites-enabled/000-default.conf
        COPY ./app.conf /etc/apache2/conf-enabled/z-app.conf
        COPY ./app.ini $PHP_INI_DIR/conf.d/app.ini

        COPY --from=composer:2.1 /usr/bin/composer /usr/bin/composer

        RUN a2enmod headers rewrite

        USER $UID

        WORKDIR /var/www/app

## Creamos un app.conf
    ServerTokens Prod
    ServerSignature Off
    FileETag None
    TraceEnable off

    LogFormat "%!404,401,403,405{X-Forwarded-For}i %!404,401,403,405h %!404,401,403,405l %!404,401,403,405u %!404,401,403,405t \"%!404,401,403,405r\" %!404,401,403,405>s %!404,401,403,405O \"%!404,401,403,405{Referer}i\" \"%!404,401,403,405{User-Agent}i\"" combined
    LogFormat "%!404,401,403,405{X-Forwarded-For}i %!404,401,403,405h %!404,401,403,405l %!404,401,403,405u %!404,401,403,405t \"%!404,401,403,405r\" %!404,401,403,405>s %!404,401,403,405O" common

## Creamos un app.ini
    date.timezone = America/Guayaquil
    max_execution_time = 120
    memory_limit = 256M
    post_max_size = 32M
    upload_max_filesize = 8M
    expose_php = off
    display_errors = Off
    display_startup_errors = Off
    track_errors = Off
    html_errors = Off
    session.cookie_secure  = 1
    session.cookie_httponly = 1
    session.cookie_samesite = Strict

## Creamos un docker-compose.yml
    version: '3.4'  

    services:  
      php-apache:  
        container_name: lv_facturatec  
        build:  
          context: .  
          dockerfile: Dockerfile  
        # env_file:  
        #   - ./docker/api.env  
        ports:  
          - "8001:80"  
        working_dir: /var/www/app  
        volumes:  
          - ../:/var/www/app  
      database:  
          image: mysql:5.7  
          # image: mysql:8.0.27  
          restart: no #always  
          container_name: lv_facturatec_db  
          environment:  
            MYSQL_USER: gnuxdar  
            MYSQL_PASSWORD: example  
            MYSQL_ROOT_PASSWORD: example  
            MYSQL_DATABASE: facturatec_laravel_db  
          # command: mysqld --sql-mode='NO_ZERO_IN_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION' # to image: mysql:5.7  
          # command: sh -c "mysql -h localhost -u gnuxdar -pexample -e 'CREATE DATABASE IF NOT EXISTS laravel_db'"  
          ports:  
            - '3306:3306'  
          volumes:  
            - db-data:/var/lib/mysql  
    volumes:  
      db-data:  

## Creamos un 000-default.conf
	<VirtualHost *:80>
		DocumentRoot /var/www/app/public
		ErrorLog ${APACHE_LOG_DIR}/error.log
		CustomLog ${APACHE_LOG_DIR}/access.log combined
	</VirtualHost>

# Especificaciónes
Aca se describe es STACK con el que trabajara el proyecto.

## Version PHP
PHP 7.4.33 (cli) (built: Nov 15 2022 06:03:30) ( NTS )
Copyright (c) The PHP Group
Zend Engine v3.4.0, Copyright (c) Zend Technologies
    with Xdebug v3.1.6, Copyright (c) 2002-2022, by Derick Rethans


## Version mysql
mysql  Ver 14.14 Distrib 5.7.43, for Linux (x86_64) using  EditLine wrapper


## Run
```
docker compose up -d
docker exec -ti lv_facturatec bash
docker exec -ti lv_facturatec_db bash
```