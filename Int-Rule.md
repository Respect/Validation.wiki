Check integer numbers like product quantities or counter numbers. Probably used in combination with the [[Positive Rule]].

## Basic Usage
```php
<?php
use Respect\Validation\Validator as v;

$result = v::int()->validate(123456);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::int()->validate(123.456);
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::int()->validate('some string');
var_dump($result); //bool(false)
```

## [[Validation Messages]]

### Default

 * `{{name}} must be an integer number`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be an integer number`
