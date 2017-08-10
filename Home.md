# Full Docker for Symfony 3

![stack structure](https://github.com/carlosas/full-docker-for-symfony-3/blob/master/doc/schema.png)

:rocket: Setup instructions in the [main readme](https://github.com/carlosas/full-docker-for-symfony-3/blob/master/README.md).

---

## Useful commands

- Docker commands
```sh
$ docker stats $(docker inspect -f "{{ .Name }}" $(docker ps -q)) # Check CPU consumption
$ docker stop $(docker ps -aq) # Stop all containers
$ docker rm $(docker ps -aq) # Delete all containers
$ docker rmi $(docker images -q) # Delete all images
$ docker inspect $(docker ps -f name=nginx -q) | grep IPAddress | grep -o -E '[0-9\.]+' # Retrieve an IP Address (here for the nginx container)
```

- PHP commands
```sh
$ docker-compose exec php bash # Enter PHP bash
/ symfony cache:clear # Clear Symfony's cache
/ sudo chmod -R 777 var/cache var/logs var/sessions # Set cache/logs/sessions permissions
```

- MySQL commands
```sh
$ docker-compose exec db mysql --version # Check MySQL version
$ docker-compose exec db mysql -u root -p # Connect to MySQL command line
```

- Redis commands
```sh
$ docker-compose exec redis redis-cli # Enter Redis Cli
```

---

## Put the stack on steroids!
- [PHPMyAdmin](https://github.com/carlosas/full-docker-for-symfony-3/wiki/PHPMyAdmin)
- RabbitMQ