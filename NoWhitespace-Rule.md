Check if string does not contain white space, includes linefeed (\n), horizontal tab (\t), carriage return (\r).

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->validate('Respect');
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->validate('Respect Validator');
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->validate("Respect\nValidator");
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default
 * `{{name}} must not contain whitespace`

### Negative (see the [[Not Rule]])
 * `{{name}} must not not contain whitespace`

