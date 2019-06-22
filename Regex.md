```
_The Devermrouter has got regex support since version 2_
```

# Regex

Using RegEx is very simple! 
```php
$route = [
   "/regexsupport/([a-z]*)" => "customtest.php"
];
```

Getting the input:
```php
echo $_ROUTEVAR[1]; // It starts with 1
```

## Multible

Using RegEx is very simple! 
```php
$route = [
   "/regexsupport/([a-z]*)/([a-z]*)" => "customtest.php"
];
```

Getting the input:
```php
echo $_ROUTEVAR[1];
echo $_ROUTEVAR[2];
```