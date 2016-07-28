**Data migrations (db)**
* In the command line ~/Sites/funnel-configurator is the location where data handling will take place.

**DB connections**
* The situation:   
When interacting with the database from within the application vs terminal the port number needs to be altered when switching between the two. **config/database.php**  
within app: `port => 3306`  
within terminal: `port => 33060`

**Timestamps**
1. First check that $timestamps is set to `true` OR not set to `false`.
2. Must also be declared when using a migration or they will not be displayed.
3. When 'creating' or 'updating' a table from application if timestamps() is declared then it should produce the data to the table.

**Steps**  
1. If not already created, dedicate a file in /database to database.mysql(or whatever db struct you are using) terminal: ```php artisan touch database/database.mysql```  
2. In terminal:   
```php artisan make:migration 'what_you_are_doing' --create='name of table' ```  

**Warning**  
```php artisan migrate:refresh``` will 'update' your migration after making changes BUT will also delete any seeded data in that migration.
  
**Note**  
In order to configure db with homestead. The following files need to match:   
config/database.php > 'mysql' && root file /.env  
```php artisan migrate``` (to complete migration--will reflect in db)  

**Connection troubleshooting**  
* in progress
  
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




