# SETUP WITH DOCKER
**Before you start: Docker is utilizing port 3307 for the MySQL database. If the port is already in use you have to change the port to something else.**
1. Unzip the Project in  the path of your choose.
2. Cd to the folder path of the unzipped project (where the docker-compose.yml file is).
3. Lets deploy the Project now  with:

`docker-compose up -d`

4.1.	Giving permissions to storage/logs and storage/framework for Ubuntu users

`chmod 777 -R  storage/logs`
`chmod 777 -R  storage/framework`

4.2.	Giving permissions to storage/logs and storage/framework for Window users

If you want to achieve something alike CHMOD (which is a UNIX/Linux command only, used to change file permissions), you need to right-click the 
file/folder you want to change permissions for, go to _Properties _and then _Security_.
There you’ll see all users having permissions on that file/folder and what their permissions are. These folders should be granted everything for 
everyone. It should be under _\laravel-conForm\storage_


5. `Now we have to wait for all containers and packages to install. This takes a while. You can check the status of your installation in the container logs`

![composer_logs](https://user-images.githubusercontent.com/40383183/105344403-29af7300-5be3-11eb-86c8-55fbe701e3f1.png)


9. Go to http://127.0.0.1/or http://PUBLIC_SERVER_IP_ADDRESS

![conForm landing](https://user-images.githubusercontent.com/40383183/105009306-9b988880-5a3a-11eb-9da0-e673674a33b7.png)
