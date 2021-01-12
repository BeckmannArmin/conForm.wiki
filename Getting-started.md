This documentation describes how to use conForm and configure it using the Vue Cli and Laravel.

# Quick start
### Requirements
+ [PHP 7.x.x](https://www.php.net/releases/7_4_8.php)
+ [Node 12.xx + NPM 6.xx](https://nodejs.org/en/)
+ [Docker](https://www.docker.com/) for easy setup

It may work with older versions, but it was never tested with any other versions.

### How to Run

#### Setup with Docker

+ Setup Docker on your machine and run these commands:
	+ `cd docker/deploy`
	+ `docker-compose build`
	+ `docker-compose up -d`

#### Setup without Docker

+ Create the MySQL database with the provided Script [here](./resources/database.sql)
+ Install Node-Dependencies

```terminal
cd ..\conForm
npm install
composer install/update
php artisan migrate
php artisan passport:install
php artisan storage:link
php artisan serve & npm run watch
```

+ `npm install`: Host of Database. Most likely `localhost`
+ `composer install/update`: Name of your Database. If you use our Docker-Image, this will be `conform`
+ `php artisan migrate`, Passport's service provider registers its own database migration directory, so you should migrate your database after installing the package. The Passport migrations will create the tables your application needs to store OAuth2 clients and access tokens.
+ `php artisan passport:install`: Next, you should execute the passport:install Artisan command. This command will create the encryption keys needed to generate secure access tokens.
+ `php artisan storage:link`: To make your uploaded files accessible from the web, you should create a symbolic link from public/storage to storage/app/public with the artisan command
+ `php artisan serve & npm run watch`: Typically, you may use a web server such as Apache or Nginx to serve your Laravel applications. If you are on PHP 5.4+ and would like to use PHP's built-in development server, you may use the serve Artisan command

Laravel documentation is available [here](https://laravel.com/docs/8.x)

## Edit Configuration-Files:
  ## .env
  ### mysql database
Laravel makes connecting with databases and running queries extremely simple. The database configuration file is `app/config/database.php`.
In this file you may define all of your database connections, as well as specify which connection should be used by default.
Laravel supports four database systems: MySQL, Postgres, SQLite, and SQL Server.
```DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=<the name of your database>
DB_USERNAME=root
DB_PASSWORD=
```
+ `DB_HOST`: Host of Database. Most likely `localhost`
+ `DB_NAME`: Name of your Database. If you use our Docker-Image, this will be `conform`
+ `DB_USERNAME`, `DB_PASSWORD`: Username & Password of the Database
+ `DB_PORT`: Port the Database is running on. `3306` is the default mysql-port.

### Mail service
This example covers the usage with **mailtrap.io**. If you want to use gmail as your main driver you have to update the `.env` file to match your credentials:
```
MAIL_USERNAME = your-gmail-username
MAIL_PASSWORD = your-application-specific-password`
```

```
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=<your username>
MAIL_PASSWORD=<your password>
MAIL_ENCRYPTION=tls
```

```
## Visual Studio Code
### Package manager:
*  Package Manager: [NPM and NodeJS](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

### VS Code:
* [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)
