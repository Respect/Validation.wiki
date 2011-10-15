checks if the string starts with the characters set (case insensitive).

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::startsWith('Respect')->validate('Respect Validator');
var_dump($result); //bool(true)
```

Combination
-------------------
This rule is far more useful if you combine it with type-checking rules like the [[Length Rule]], [[NoWhitespace Rule]], [[String Rule]] or [[Alpha Rule]].
```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->startsWith('Respect')->validate('Respect Validator');
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::string()->length(5,20)->startsWith('Respect')->validate('Respect Validator');
var_dump($result); //bool(true)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must start with ({{startValue}})`

### Negative (see the [[Not Rule]])

 * `{{name}} must not start with ({{startValue}})`