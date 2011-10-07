Check if is a IP number
# Basic Usage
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


## [[Validation Messages]]

### Default

 * `{{name}} must be an IP address`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be an IP address`
