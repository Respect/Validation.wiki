Checks if the string is a valid domain.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;
  
$result = v::Domain()->validate('exemple.com');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::Domain()->validate('-exemple-invalid.com');
 var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be a valid domain`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be a valid domain`