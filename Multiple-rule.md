Check if the first number is multiple of the second number.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::Multiple(10)->validate(1000);
var_dump($result); //bool(true)

```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::Multiple(5)->validate(87);
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be multiple of {{multipleOf}}`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be multiple of {{multipleOf}}`