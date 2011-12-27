Checks if the value is not empty.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$foo = 'hello';
            
$result = v::NotEmpty()->validate($foo);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::NotEmpty()->validate('');
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `The value must not be empty`
 * `{{name}} must not be empty`

### Negative (see the [[Not Rule]])

 * `The value must be empty`
 * `{{name}} must be empty`