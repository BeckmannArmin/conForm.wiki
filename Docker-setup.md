# SETUP WITH DOCKER
**Before you start: Docker is utilizing port 3307 for the MySQL database. If the port is already in use you have to change the default port to something else.**
1. Unzip the Project in  the path of your choose.
2. Cd to the folder path of the unzipped project (where the docker-compose.yml file is).
3. Lets deploy the Project now  with:

`docker-compose up -d`

4.	Giving permissions to storage/logs and storage/framework

`chmod 777 -R  storage/logs`
`chmod 777 -R  storage/framework`

5.	Installing composer dependencies:

`docker exec -it -u 0 laravel composer install`

6.	Installing migrations

`docker exec -it -u 0 laravel php artisan migrate:install`

![migrate install](https://user-images.githubusercontent.com/40383183/105009320-9d624c00-5a3a-11eb-8342-acf6104b1f2c.jpg)

`docker exec -it -u 0 laravel php artisan migrate:refresh`

![migrate refresh seed](https://user-images.githubusercontent.com/40383183/105009326-9f2c0f80-5a3a-11eb-9a2e-f689b7fb4fda.png)

7. Installing Passport

`docker exec -it -u 0 laravel php artisan passport:install`


![passport](https://user-images.githubusercontent.com/40383183/105009330-a05d3c80-5a3a-11eb-9889-6578c7e8adb3.png)

8. Go to http://localhost or http://PUBLIC_SERVER_IP_ADDRESS

![conForm landing](https://user-images.githubusercontent.com/40383183/105009306-9b988880-5a3a-11eb-9da0-e673674a33b7.png)






