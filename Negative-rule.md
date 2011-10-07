Check if the number is negative
## Basic Usage
```php
<?php
use Respect\Validation\Validator as v;

$result =  v::negative()->validate(-5);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result =  v::negative()->validate(5);
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result =  v::negative()->validate(a);
var_dump($result); //bool(false)
```

## [[Validation Messages]]

### Default

 * `{{name}} must be negative`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be negative`
