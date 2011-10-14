Check if the value is greater than the value set. Probably used in combination with the [[Numeric Rule]].

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::max(10)->validate(5);
var_dump($result); //bool(true)

```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::max(3)->validate(5);
var_dump($result); //bool(false)

```

Combinations
-------------------
This rule is far more useful if you combine it with [[Numeric Rule]].
```php
<?php
use Respect\Validation\Validator as v;

$result = v::numeric()->max(3)->validate(5);
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::numeric()->max(3)->validate('a');
var_dump($result); //bool(false)
```

[[Validation Messages]]
-------------------
###Default
  * `{{name}} must be lower than {{maxValue}}`
  * `{{name}} must be lower than or equals {{maxValue}}`

###Negative (see the [[Not Rule]])
  * `{{name}} must not be lower than {{maxValue}}`
  * `{{name}} must not be lower than or equals {{maxValue}}`