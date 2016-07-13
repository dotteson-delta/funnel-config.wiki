### Data migrations (db)
* In the command line ~/Sites/funnel-configurator is where you will set up your database migrations and configurations.
* Steps:
1. If not already created, dedicate a file in /database to database.mysql(or whatever db struct you are using)
2. In terminal: ```php artisan make:migration 'what_you_are_doing' --create='name of table' ```
**NOTE**
* In order to configure db with homestead. The following files need to mirror the code below.
* In **database.php** >`'mysql' => [  
            'driver' => 'mysql',  
            'host' => env('DB_HOST', '127.0.0.1'),  
            'port' => env('DB_PORT', '33060'),  
            'database' => env('DB_DATABASE', 'homestead'),  
            'username' => env('DB_USERNAME', 'homestead'),  
            'password' => env('DB_PASSWORD', 'secret'),  
            'charset' => 'utf8',  
            'collation' => 'utf8_unicode_ci',  
            'prefix' => '',  
            'strict' => false,  
            'engine' => null,  
        ],`

