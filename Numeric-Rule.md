Check numeric values (integers, floats, etc.)

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::numeric()->validate(123456);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::numeric()->validate(123.456);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::numeric()->validate('123 456');
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::numeric()->validate('Respect 123');
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::numeric()->validate(1.56e-5);
var_dump($result); //bool(true)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be numeric`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be numeric`
