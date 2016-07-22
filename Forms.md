Laravel 5 offers short cuts and snippets for creating forms. I suggest we use them.

**Prereq:**
* In composer.json add to the require:  
```"laravelcollective/html": "~5.1"```
* running "composer update"  
* In app.php providers:
```Collective\Html\HtmlServiceProvider::class,```
```"Collective\Html\HtmlServiceProvider::class,"```  
* In the aliases:
```'Form' => Collective\Html\FormFacade::class,  
'Html' => Collective\Html\HtmlFacade::class,```