Checks if the string is a email.

## Basic Usage
```php
<?php
use Respect\Validation\Validator as v;

$result = v::email()->validate('test@test.com');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::email()->validate('mail@test@test.com');
var_dump($result); //bool(false)

```

## [[Validation Messages]]

### Default

 * `{{name}} must be valid email`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be an email`