Check if string contains white space, includes linefeed (\n), horizontal tab (\t), carriage return (\r).

## Basic Usage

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

$result = v::noWhitespace()->validate('123456');
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->validate('123 456');
var_dump($result); //bool(false)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->validate("Respect\nValidator");
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->validate("Respect\tValidator");
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::noWhitespace()->validate("Respect\rValidator");
var_dump($result); //bool(false)
```

***
## Validation Message

### Default
 * `{{name}} must not contain whitespace`

### Negative (see the [[Not Rule]])
 * `{{name}} must not not contain whitespace`

