Verify and validate if a number or a numeric character is a valid prime number.

Basic Usage
-----------
```php
<?php
use Respect\Validation\Validator as v;

$result = v::primeNumber()->validate(13);
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::primeNumber()->validate(15);
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::primeNumber()->validate('a');
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::primeNumber()->validate(5);
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::primeNumber()->validate(-11);
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::primeNumber()->validate('13');
var_dump($result); //bool(true)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be a valid prime number`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be a valid prime number`