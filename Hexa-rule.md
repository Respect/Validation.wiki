Checks if the characters are hexadecimal digits.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::hexa()->validate('FFF152');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::hexa()->validate('FHW152');
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be a hexadecimal number`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be a hexadecimal number`

