# Nested routing

Routing for example.com/test/abc

```php
$router->addNested(
   [
     "test"  =>  [
       "abc"=>"abc.php"
     ]
   ]
);
```