Check for equality of two strings/values.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::equals('foobar')->validate('foobar');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::equals('foobar')->validate('barfoo');
var_dump($result); //bool(false)
```

Same type.
-----------
The 'identical' parameter check if the strings/value are of the same type.
```php
<?php
use Respect\Validation\Validator as v;

$result = v::equals(false)->validate(0);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::equals(false, 'identical')->validate(0);
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be equals {{compareTo}}`
 * `{{name}} must be identical as {{compareTo}}`


### Negative (see the [[Not Rule]])

 * `{{name}} must not be equals {{compareTo}}`
 * `{{name}} must not be identical as {{compareTo}}`
