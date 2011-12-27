Checks if the input is in JSON format.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$foo = array(
    1 => 'one',
    5 => 'five',
    7 => 'seven',
    4 => 'four'
);
        
$json = json_encode($foo);

$result = v::json()->validate($json);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::json()->validate("{foo:bar}");
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be a valid JSON string`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be a valid JSON string`