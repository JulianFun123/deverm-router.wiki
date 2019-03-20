_Min. Deverm-Router 1.2_

```php
class myClass {
   public static function functionInClass() {
     echo "test";
   }
}

$route = [
  "/functionInClass" => '!myClass@functionInClass'
];

```

example.com/functionInClass
Out: test

## You can also use namespaces

```php

// Example file
namespace myNameSpace;
class myClass {
   public static function functionInClass() {
     echo "test";
   }
}

// Index file

$route = [
  "/functionInClass" => '!myNameSpace\myClass@functionInClass'
];

```