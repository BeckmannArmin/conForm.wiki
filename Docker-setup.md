# SETUP WITH DOCKER
**Before you start: Docker is utilizing port 3307 for the MySQL database. If the port is already in use you have to change the port to something else.**
1. Unzip the Project in  the path of your choose.
2. Cd to the folder path of the unzipped project (where the docker-compose.yml file is).
3. Lets deploy the Project now  with:

`docker-compose up -d`

4.1	Giving permissions to storage/logs and storage/framework for Ubuntu users

`chmod 777 -R  storage/logs`
`chmod 777 -R  storage/framework`

4.2	Giving permissions to storage/logs and storage/framework for Window users

If you want to achieve something alike CHMOD (which is a UNIX/Linux command only, used to change file permissions), you need to right-click the 
file/folder you want to change permissions for, go to _Properties _and then _Security_.
There you’ll see all users having permissions on that file/folder and what their permissions are. These folders should be granted everything for 
everyone. It should be under _\laravel-conForm\storage_


5. Installing composer dependencies:

`docker exec -it -u 0 laravel composer install`

6. Go to Docker and log into phpmyadmin using the credentials provided in the .env file before running the next command

![phpmyadmin](https://user-images.githubusercontent.com/40383183/105076503-6c5e3780-5a8b-11eb-8e53-25fbd6714fcc.png)

![phpadminlogin](https://user-images.githubusercontent.com/40383183/105076566-7f710780-5a8b-11eb-9e07-a7b2bbb6bd9b.png)

7.	Installing migrations

`docker exec -it -u 0 laravel php artisan migrate:install`

![migrate install](https://user-images.githubusercontent.com/40383183/105009320-9d624c00-5a3a-11eb-8342-acf6104b1f2c.jpg)

`docker exec -it -u 0 laravel php artisan migrate:refresh`

![migrate refresh seed](https://user-images.githubusercontent.com/40383183/105009326-9f2c0f80-5a3a-11eb-9a2e-f689b7fb4fda.png)

8. Installing Passport

`docker exec -it -u 0 laravel php artisan passport:install`


![passport](https://user-images.githubusercontent.com/40383183/105009330-a05d3c80-5a3a-11eb-9889-6578c7e8adb3.png)

9. Go to http://localhost or http://PUBLIC_SERVER_IP_ADDRESS

![conForm landing](https://user-images.githubusercontent.com/40383183/105009306-9b988880-5a3a-11eb-9da0-e673674a33b7.png)

# Troubleshooting

| :exclamation:  Keep in mind that settings in the .env file are only read on start. You may need to restart your docker containers  |
|-----------------------------------------|

* Problem: RuntimeException: No supported encrypter found. The cipher and / or key length are invalid.
Solution:

Run `php artisan key:generate` to update APP_KEY on .env, then restart the container `docker-compose restart`

* Problem: Changes to .env file apparently ignored by laravel
Solution: Restart cluster. Settings in the .env file are only read on start.

`docker-compose restart`

* Restarting the Docker daemon should resolve most of the issues. If it´s not try the following:
Put down XAMPP and everything that is not for Docker, then restart the Docker daemon in your Windows control panel.
After that bring up the containers with `docker-compose up -d`









