Check for valid IP addresses.

Basic Usage
-----------
```php
<?php
use Respect\Validation\Validator as v;

$result = v::ip()->validate('127.0.0.1');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::ip()->validate('127.0.1');
var_dump($result); //bool(false)
```
Additional Configuration
------------------------
This validator allows configuring. It uses the same rules as the [PHP filter](http://php.net/manual/en/filter.filters.validate.php).

```php
<?php
use Respect\Validation\Validator as v;

$result = v::ip(FILTER_FLAG_NO_PRIV_RANGE)->validate('127.0.0.1');
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be an IP address`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be an IP address`
