Check if is a string.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::string()->validate('Respect Validator');
var_dump($result); //bool(true)
```

Validating per type
-------------------
This rule is far more useful if you combine it with type-checking rules like the [[Length Rule]] or [[NoWhitespace Rule]].
```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->length(5, 20)->string()->validate('Respect Validator');
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be a string`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be string`