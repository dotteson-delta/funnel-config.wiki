**What Laravel offers specific to framework.**

* frequently used synatx
  in blade.php...     
        ```@foreach  
        do something   
        @endforeach```  
* ```compact();``` (php function) used frequently in Controllers when rendering views with certain data - creates an array of variable and their values.

**Handling data**
* Uses REST functionality (object abstractions/interactions with working system)

**Eloquent (MVC)**
* Uses standard MVC model for application interaction. 
* Models > /App/modelclass.php
* Views > /App/resources/views/something.blade.php
* Controllers > /App/Http/Controllers/controllerclass.php

**Suggested file creation (terminal)**
* ```php artisan make:controller <ControllerName>```  
* ```php artisan make:model ```<ModelName>```  
* ```php artisan make:view ```<ViewName>```


  
