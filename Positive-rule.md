Check if the number is positive
## Basic Usage
```php
<?php
use Respect\Validation\Validator as v;

$result =  v::positive()->validate(5);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result =  v::positive()->validate(-5);
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result =  v::positive()->validate(a);
var_dump($result); //bool(false)
```

## [[Validation Messages]]

### Default

 * `{{name}} must be positive`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be positive`
