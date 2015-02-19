1. First you need a laravel 4.2 project ready to use . 

2.  Add package to require-dev 

    ```json
    {
        "require-dev": {
            "serverfireteam/panel": "1.1.*"
        },
    }
    ```
and run the composer update command, the package and its dependencies will be installed


3.  Add the ServiceProvider of the package to the list of providers in the file config/app.php

    ```php
    'providers' => array(
        'Serverfireteam\Panel\PanelServiceProvider'
    )
    ```

4. Run the following command in order to publishe configs, views and assets.  

    ```bash
    php artisan asset:publish "serverfireteam/panel"
    php artisan asset:publish "serverfireteam/rapyd-laravel"
    php artisan config:publish "serverfireteam/panel"
    ```

5. Go to the root of your project and run this command in order to set up the database

    ```bash
    php artisan migrate --path="vendor/serverfireteam/panel/src/database/migrations"
    ```

6. Go to your domain.com/public/panel and you can login with 

 * user : admin@change.me
 *  password : 12345