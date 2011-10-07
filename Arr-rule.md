Checks if the input is an array (or something that behaves like one). Particularly useful in combination with other rules like [[Length Rule]] and [[Each Rule]] to check a bunch of items at once.

Basic Usage
-----------
```php
<?php
use Respect\Validation\Validator as v;

$numbers = array(
            'one' => 1,
            'two' => 2,
            'three' => 3
            );
$result = v::arr()->validate($numbers);
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::arr()->validate(array());
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::arr()->validate(new \ArrayObject);
var_dump($result); //bool(true)
```

## [[Validation Messages]]

### Default

 * `{{name}} must be an array`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be an array`
