Check if string contains **only** letters (from A to Z, lowercase or uppercase) and whitespace. Useful for validating simple strings such as usernames and identifiers.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->validate('admin user');
var_dump($result); //bool(true)

```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alnum()->validate('admin_user');
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->validate('#admin_user');
var_dump($result); //bool(false)
```

Adding Custom Valid Characters
------------------------------

You can add extra chars on this rule construtor.

```php
<?php
use Respect\Validation\Validator as v;

$additionalChars = "#_";
$result = v::alpha($additionalChars)->validate('#admin_user');
var_dump($result); //bool(true)
```

Handling Whitespace
-------------------

By default, Alpha allows whitespace. You can change that by chaining the [[NoWhitespace Rule]] to the validator.

```php
<?php
use Respect\Validation\Validator as v;

$result = v::alpha()->validate('admin user')->noWhitespace();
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