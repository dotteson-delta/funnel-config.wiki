### Data migrations (db)
* In the command line ~/Sites/funnel-configurator is where you will set up your database migrations and configurations.

**Steps**  
1. If not already created, dedicate a file in /database to database.mysql(or whatever db struct you are using) terminal: ```touch database/database.mysql```  
2. In terminal:   
```php artisan make:migration 'what_you_are_doing' --create='name of table' ```  

**warning**  
```php artisan migrate:refresh``` will 'update' your migration after making changes BUT will also delete any seeded data in that migration.
  
**note**  
In order to configure db with homestead. The following files need to match:   
config/database.php > 'mysql' && root file /.env  
```php artisan migrate``` (to complete migration--will reflect in db)  
  
**Deleting migrations**  
1. Delete the file from /databases/migrations/whatever_migration.php  
2. terminal: ```composer dump-autoload```  
3. Delete row from migration table in Mysql.    

**Eloquent framework (MVC)**
* in progress...

**Seeding**
* Until we are able to share db's over the web, we will use seeding to have some data to work with when pulling code.
* Commands:  
```php artisan make:seeder UsersTableSeeder```  
```php artisan db:seed --class=FunnelTableSeeder```  

**Relationships**  
* hasMany (keyword)-- referencing Model classes




