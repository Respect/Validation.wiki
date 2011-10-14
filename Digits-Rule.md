Check if string contains **only** numbers and whitespace. Useful in combination with other rules to check for simple numbers like barcodes and phone numbers.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::digits()->validate('11 9999 9999');
var_dump($result); //bool(true)

```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::digits()->validate('+55 11 9999 9999');
var_dump($result); //bool(false)
```

Adding Custom Valid Characters
------------------------------

You can add extra chars on this rule construtor.

```php
<?php
use Respect\Validation\Validator as v;

$additionalChars = "+";
$result = v::digits($additionalChars)->validate('+55 11 9999 9999');
var_dump($result); //bool(true)
```

Handling Whitespace
-------------------

By default, Digits allows whitespace. You can change that by chaining the [[NoWhitespace Rule]] to the validator.

```php
<?php
use Respect\Validation\Validator as v;

$result = v::digits()->noWhitespace()->validate('12 34');
var_dump($result); //bool(false)
```
[[Validation Messages]]
-------------------
###Default
  * `{{name}} must contain only digits (0-9)`
  * `{{name}} must contain only digits (0-9) and "{{additionalChars}}"`

###Negative (see the [[Not Rule]])
  * `{{name}} must not contain digits (0-9)`
  * `{{name}} must not contain digits (0-9) or "{{additionalChars}}"`