| :exclamation:  Keep in mind that settings in the .env file are only read on start. You may need to restart your docker containers  |
|-----------------------------------------|

1. * Problem: RuntimeException: No supported encrypter found. The cipher and / or key length are invalid.
> Solution:

> > Run `php artisan key:generate` to update APP_KEY on .env, then restart the container `docker-compose restart`

2. * Problem: Changes to .env file apparently ignored by laravel
> Solution: 
> > Restart cluster. Settings in the .env file are only read on start: `docker-compose restart`

3. * Restarting the Docker daemon should resolve most of the issues. If it´s not try the following:
> Put down XAMPP and everything that is not for Docker, then restart the Docker daemon in your Windows control panel.
> After that bring up the containers with `docker-compose up -d`

