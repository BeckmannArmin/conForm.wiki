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

#### Setup with Docker (only Database)

Setup Docker on your machine and run these commands:

+ `cd docker/development`
+ `docker-compose up -d`

This will only setup the needed database and expose it on port`5432`.

It may be beneficial if you want to run Front- and Backend directly from your terminal without going through the hassle of setting up postgres.

#### Setup without Docker

+ Create the Postgres-DB with the provided Script [here](./resources/database.sql)
+ Install Node-Dependencies

```shell
cd backend/
npm install
npm start

cd ../frontend/
npm install
npm start
```
Swagger API Documentation is available under http://localhost:BackendPort/api-docs/

+ Edit Configuration-Files:

  + Backend:
    Copy `.env.bkup` to `.env` in the same folder and change its contents to match your configuration
  + Frontend:
    Edit `.env.development` & `.env.production` to match your Configuration
    + `.env.development` is used, when the app is started via `npm start`
    + `.env.production` is used, when the app is built using `npm run-script build`

  Our [Documentation](./Documentation) explains every used parameter, if you have any questions regarding them.

+ Start Dev-Version:
  Run `npm start` in the directories for backend and frontend in two separate Terminals. When you get Errors with MacOS see this [Known-Issues](https://github.com/BuchholzTim/6-3-5-Brainwriter/wiki/Known-Issues).

+ Optimized Production Build:

  + Frontend:

    Run  `npm run-script build` & `npx serve build -l PORT`, where PORT is the Port you want your Application to be run on

  + Backend:

    Run `npm run-script babel-node`

+ <u>**Note:**</u> In Linux you can use `screen` to run the project, without killing the process, when leaving the terminal


```shell
screen
cd ./...../frontend
npx serve build -l PORT

ctrl+a, ctrl+d (to detach from screen)

screen
cd ./...../backend
npm start

ctrl+a, ctrl+d (to detach from screen)
```

## Visual Studio Code
### Package manager:
* Package Manager: [NPM and NodeJS](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

### VS Code:
* [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)
