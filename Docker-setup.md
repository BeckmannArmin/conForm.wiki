# SETUP WITH DOCKER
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

<blockquote class="imgur-embed-pub" lang="en" data-id="a/LhGDoWY"  ><a href="//imgur.com/a/LhGDoWY">Migration titles</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

`docker exec -it -u 0 laravel php artisan migrate:refresh`

![migrate refresh seed](https://imgur.com/a/gsriEHX)

7. Installing Passport

`docker exec -it -u 0 laravel php artisan passport:install`

![passport](https://imgur.com/a/8Wi7Z8O)

8. Go to http://localhost or http://PUBLIC_SERVER_IP_ADDRESS

![landing page conForm](https://imgur.com/a/03Non3e)






