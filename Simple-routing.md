# Simple routing

Routing for example.com/test

```php
$router->set(
   [
    "/test"  =>   "test.php"
   ]
);
```

## Homepath

Routing for example.com/

```php
$router->set(
   [
    "/"  =>   "homepage.php"
   ]
);
```

## Dir routing

Routing for example.com/dir/st

```php
$router->set(
   [
    "/dir/st"  =>   "st.php"
   ]
);
```

## ErrorPages

### 404

```php
$router->set(
   [
    "@__404__@" => "404.php"
   ]
);
```

## Example

### app/route.php
```php
$views_dir = "../views/";
$templates_dir = "../views/templates/";


$route = [
  "/"                      =>   "homepage.php",
  "/about"                 =>   "about.php",
  "/custom/[getit][url]"   =>   "customtest.php",
  "@__404__@"              =>   "404.php"
];
```

### public/index.php

```php
require "../app/route.php";
require "../devermrouter/route.php";

$router = new router($template, $views_dir);
$router->set($route);
$router->route();
```