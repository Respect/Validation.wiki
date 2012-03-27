Check if a number or numeric character /string is a perfect square (a number that is a product of a whole number multiplied by itself and whose square root is that original whole number).

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;
$result = v::perfectSquare()->validate(16);
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::perfectSquare()->validate('16');
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::perfectSquare()->validate(5);
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::perfectSquare()->validate('a');
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::perfectSquare()->validate('25');
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::perfectSquare()->validate(-16);
var_dump($result); //bool(false)
```
[[Validation Messages]]
-----------------------

### Default
 * `{{name}} must be a valid perfect square`


### Negative (see the [[Not Rule]])
 * `{{name}} must not be a valid perfect square`