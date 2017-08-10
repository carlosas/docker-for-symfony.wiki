## How to add PHPMyAdmin

Update _docker-compose.yml_ file and add the following lines:

    ```yml
    service:
        # ...
        phpmyadmin:
            image: phpmyadmin/phpmyadmin
            ports:
                - "8080:80"
    ```

PHPMyAdmin will be available at: [symfony.dev:8080](http://symfony.dev:8080)