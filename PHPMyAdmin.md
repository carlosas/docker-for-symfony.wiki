# How to add a PHPMyAdmin container

1. Update _docker-compose.yml_ file and add the following lines:

```yml
service:
    # ...
    phpmyadmin:
        image: phpmyadmin/phpmyadmin
        ports:
            - "8080:80"
```

2. Delete, re-build and start the stack:

```sh
$ docker-compose down
$ docker rm $(docker ps -aq)
$ docker-compose build
$ docker-compose up -d
```

PHPMyAdmin will be available at: [symfony.dev:8080](http://symfony.dev:8080)