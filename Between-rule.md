Checks if the value is between the values ​​set.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::between(20, 25)->validate(23);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::between('01/10/2011', '10-10-2011')->validate('05-10-2011');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::between('a', 'f')->validate('d');
var_dump($result); //bool(true)
```
Combinations
-------------------
This rule is far more useful if you combine it with type-checking rules like the [[Numeric Rule]], [[Date Rule]] or [[Alpha Rule]].
```php
<?php
use Respect\Validation\Validator as v;

$result = v::numeric()->between(20, 25)->validate(23);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::date('d-m-Y')->between('01/10/2011', '10-10-2011')->validate('05-10-2011');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->between('a', 'f')->validate('d');
var_dump($result); //bool(true)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be between {{minValue}} and {{maxValue}}`
 * `{{name}} must be greater than {{minValue}}`
 * `{{name}} must be lower than {{maxValue}}`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be between {{minValue}} and {{maxValue}}`
 * `{{name}}  must not be greater than {{minValue}}`
 * `{{name}} must not be lower than {{maxValue}}`
