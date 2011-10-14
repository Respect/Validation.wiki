Check if the value is less than the value set. Probably used in combination with the [[Numeric Rule]].

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::min(10)->validate(5);
var_dump($result); //bool(true)

```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::min(3)->validate(5);
var_dump($result); //bool(false)

```

[[Validation Messages]]
-------------------
###Default
  * `{{name}} must be greater than {{minValue}}`
  * `{{name}} must be greater than or equals {{minValue}}`

###Negative (see the [[Not Rule]])
  * `{{name}} must not be greater than {{minValue}}`
  * `{{name}} must not be greater than or equals {{minValue}}`