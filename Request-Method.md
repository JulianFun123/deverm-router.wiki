_Min. Deverm-Router-1.2_

/!\ THIS DOES ONLY WORKS WITHOUT ROUTEVARS ( [routevar] )


```php

$route = [
  "/requestMethodExample" =>  "RMExampleGet.php"
];


$requestMethod = [   
  "/requestMethodExample"=>[
    "post"=>"RMExample.php"
  ]
];

$router->set($route);

$router->setRequestMethods($requestMethod);
```

If you make a request with POST, the user will see _RMExample.php_.