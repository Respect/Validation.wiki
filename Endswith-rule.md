Checks if the string ends with the characters set (case insensitive).

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::endsWith('Validator')->validate('Respect Validator');
var_dump($result); //bool(true)
```

Combination
-------------------
This rule is far more useful if you combine it with type-checking rules like the [[Length Rule]], [[NoWhitespace Rule]], [[String Rule]] or [[Alpha Rule]].
```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->endsWith('Validator')->validate('Respect Validator');
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->length(5,20)->endsWith('Validator')->validate('Respect Validator');
var_dump($result); //bool(true)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must end with ({{endValue}})`

### Negative (see the [[Not Rule]])

 * `{{name}} must not end with ({{endValue}})`