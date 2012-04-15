Checks if the input is a MAC Address.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$validMac = '00:11:22:33:44:55';

$result = v::macaddress()->validate($validMac);
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$invalidMac = '90-bc-nk:1a-dd-cc';

$result = v::macaddress()->validate($invalidMac);
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `{{name}} must be a valid mac address`

### Negative (see the [[Not Rule]])

 * `{{name}} must not be a valid mac address`