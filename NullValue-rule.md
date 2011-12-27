Checks if is a null value.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::nullValue()->validate(null);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::nullValue()->validate(false);
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be null`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be null`