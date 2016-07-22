For Laravel 5.1 I got it to work by

in composer.json add to the require:
"laravelcollective/html": "~5.1"

running "composer update" and then "composer dump-autoload" on cli

in app.php providers:
Collective\Html\HtmlServiceProvider::class,

and in the aliases :
'Form' => Collective\Html\FormFacade::class,
'Html' => Collective\Html\HtmlFacade::class,
