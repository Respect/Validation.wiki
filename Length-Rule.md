Check the lenght of string, arrays or everything countable
***

```php
<?php
use Respect\Validation\Validator as v;

$result = v::length(1, 20)->validate('Respect Validator');
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::length(1, 15)->validate('Respect Validator');
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::length(3, 20)->validate('Hi!');
var_dump($result); //bool(true)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::length(5, 20)->validate('Hi!');
var_dump($result); //bool(false)
```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::length(5, 10)->validate(array(1, 2, 3, 4, 5));
var_dump($result); //bool(true)
```
## Validating per type
It's important not using this rule alone, check per type, like the exemples bellow:
```php
<?php
use Respect\Validation\Validator as v;

$result = v::arr()->length(5, 10)->validate(array(1, 2, 3, 4, 5)); //validates array using Arr Rule
var_dump($result); //bool(true)
```

```php
<?php
use Respect\Validation\Validator as v;

$result = v::string()->length(5, 10)->validate('Respect Validator'); //Validates string using String Rule
var_dump($result); //bool(true)
```

## [[Validation Messages]]

### Default

 * `{{name}} must have a length between {{minValue}} and {{maxValue}}`
 * `{{name}} must have a length greater than {{minValue}}`
 * `{{name}} must have a length lower than {{maxValue}}`

### Negative (see the [[Not Rule]])

 * `{{name}} must not have a length between {{minValue}} and {{maxValue}}`
 * `{{name}} must not have a length greater than {{minValue}}`
 * `{{name}} must not have a length lower than {{maxValue}}`

        
        
        