Checks if is a boolean.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::Bool()->validate(true);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::Bool()->validate(1);
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be a boolean`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be a boolean`
