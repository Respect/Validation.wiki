Checks if a value is inside a set.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::in(array(1, 1, 2, 3, 5, 8))->validate(5);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::in(array(1, 1, 2, 3, 5, 8))->validate(10);
var_dump($result); //bool(false)
```

Same type
-----------
The 'identical' parameter check if the strings/value are of the same type.
```php
<?php
use Respect\Validation\Validator as v;

$result = v::in(array(0, 1, 2, 3), 'identical')->validate(true);
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::in(array(0, 1, 2, 3))->validate(false);
var_dump($result); //bool(true)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be in ({{haystack}})`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be in ({{haystack}})`