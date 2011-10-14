Checks if the string is a date.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::date('Y-m-d')->validate('2011-10-05');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::date()->validate('Oct 05 2011');
var_dump($result); //bool(true)
```
Combinations
-------------------
This rule is far more useful if you combine it with type-checking rule like the [[Between Rule]].

```php
<?php
use Respect\Validation\Validator as v;

$result = v::date('d-m-Y')->between('01/10/2011', '10-10-2011')->validate('05-10-2011');
var_dump($result); //bool(true)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be a valid date`
 * `{{name}} must be a valid date. Sample format: {{format}}`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be a valid date`
 * `{{name}} must not be a valid date in the format {{format}}`