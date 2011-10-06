Check if string only contains **only** letters (from A to Z, lowercase or uppercase) and whitespace.

Basic Usage
-----------
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->validate('Respect is awesome');
var_dump($result); //bool(true)

```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->validate('Hi 5!');
var_dump($result); //bool(false)
```
Adding Custom Valid Characters
------------------------------
You can add extra chars on this rule constructor. Please not that other rules such as [[Digits Rule]] or [[Alnum Rule]] may provide a better approach than adding extra chars.
```php
<?php
use Respect\Validation\Validator as v;

$additionalChars = '-';
$result = v::alpha($additionalChars)->validate('respect-is-awesome');
var_dump($result); //bool(true)
```
Whitespace Treatment
--------------------
By default, Alpha accept whitespace (spaces, line breaks and tabs). You can combine Alpha with the **noWhitespace** rule to check for strings with no whitespace:
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->noWhitespace()->validate('Respect is awesome');
var_dump($result); //bool(false)
```
[[Validation Messages]]
-------------------
###Default
  * `{{name}} must contain only letters (a-z)`
  * `{{name}} must contain only letters (a-z) and "{{additionalChars}}"`

###Negative (see the [[Not Rule]])
  * `{{name}} must not contain letters (a-z)`
  * `{{name}} must not contain letters (a-z) or "{{additionalChars}}"`