Just set the minimum age and provide the birthday date, and is returned 'true' if age is greater than the value defined.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;
                
$result = v::MinimumAge(18, 'Y-m-d')->validate('1990-03-28');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;
                
$result = v::MinimumAge(18, 'd-m-Y')->validate('28-03-1990');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;
                
$result = v::MinimumAge(18, 'd-m-Y')->validate('28-03-1995');
var_dump($result); //bool(false)
```

[[Validation Messages]]
-----------------------

### Default

 * `The age must be {{age}} years or more.`

### Negative (see the [[Not Rule]])

 * `The age must not be {{age}} years or more.`