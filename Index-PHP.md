The Index.php have to be like this!

```php
<?php
require "../app/route.php";
require "../devermrouter/route.php";
$router = new router($templates_dir, $views_dir);
$router->set($route);
$router->route();
```