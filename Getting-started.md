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

### Pusher
First, you will need to change your broadcast driver to pusher in your .env file:
```BROADCAST_DRIVER=pusher```
Next, you should configure your Pusher Channels credentials. An example Pusher Channels configuration is already included in the **config/broadcasting.php** configuration file, allowing you to quickly specify your key, secret, and application ID. Typically, these values should be set via the **PUSHER_APP_KEY**, **PUSHER_APP_SECRET**, and **PUSHER_APP_ID** environment variables:
```
PUSHER_APP_ID=anyid
PUSHER_APP_KEY=anykey
PUSHER_APP_SECRET=anysecret
PUSHER_APP_CLUSTER=mt1
```
## Visual Studio Code
### Package manager:
* Package Manager: [NPM and NodeJS](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

### VS Code:
* [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)
