The Index.php have to be like this!

```php
<?php
require "../app/route.php";
require "../devermrouter/Router.php";
$router = new Router($templates_dir, $views_dir);
$router->set($route);
$router->route();
```