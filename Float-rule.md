Check floating point numbers (also known as "floats", "doubles", or "real numbers").

## Basic Usage
```php
<?php
use Respect\Validation\Validator as v;

$result =  v::float()->validate(1.25);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result =  v::float()->validate('Respect');
var_dump($result); //bool(false)
```

## [[Validation Messages]]

### Default

 * `{{name}} must be a float number`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be a float number`