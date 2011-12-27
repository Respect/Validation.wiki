Checks if is an object.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;
  
$result = v::Object()->validate(new \stdClass);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::Object()->validate(array());
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be an object`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be an object`