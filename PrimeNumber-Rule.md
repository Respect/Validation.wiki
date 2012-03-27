Verify and validate if a number is a prime number.

Basic Usage
-----------
```php
<?php
use Respect\Validation\Validator as v;

$result = v::primeNumber()->validate(13);
var_dump($result); //bool(true)
```