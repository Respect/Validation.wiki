Check if string only contains only letters (from A to Z, lowercase or uppercase) and whitespace.

Basic Usage
-----------
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->validate('Respect is awesome');
var_dump($result); //bool(true)
```
Adding custom valid chars
-------------------------
You can add extra chars on this rule constructor. Please not that other rules such as [[Digits Rule]] or [[Alnum Rule]] may provide a better approach than adding extra chars.
```php
<?php
use Respect\Validation\Validator as v;

$additionalChars = '.';
$result = v::alpha($additionalChars)->validate('Respect . is . awesome');
var_dump($result); //bool(true)
```
Whitespace treatment
--------------------
By default, Alpha accept whitespace (spaces, line breaks and tabs). You can combine Alpha with the **noWhitespace** rule to check for strings with no whitespace:
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->noWhitespace()->validate('Respect is awesome');
var_dump($result); //bool(false)
```