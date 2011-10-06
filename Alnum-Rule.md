Check if string contains **only** letters (from A to Z, lowercase or uppercase), numbers and whitespace.

##Basic Usage

```php
<?php
use Respect\Validation\Validator as v;

$result = v::alnum()->validate('Respect 123');
var_dump($result); //bool(true)

```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alnum()->validate('Respect #%?^´~ 123');
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::alnum()->validate('a_bc _1|23');
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::alnum()->validate('#%?^´~');
var_dump($result); //bool(false)
```

## Adding Custom Valid Characters

You can add extra chars on this rule construtor.

```php
<?php
use Respect\Validation\Validator as v;

$additionalChars = "#%?^´~";
$result = v::alnum($additionalChars)->validate('Respect #%?^´~ 123');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$additionalChars = "_|";
$result = v::alnum($additionalChars)->validate('a_bc _1|23');
var_dump($result); //bool(true)
```

## [[Validation Messages]]

### Default

 * `{{name}} must contain only letters (a-z) and digits (0-9)`
 * `{{name}} must contain only letters (a-z), digits (0-9) and "{{additionalChars}}"`

### Negative (see the [[Not Rule]])

 * `{{name}} must not contain letters (a-z) or digits (0-9)`
 * `{{name}} must not contain letters (a-z), digits (0-9) or "{{additionalChars}}"`
