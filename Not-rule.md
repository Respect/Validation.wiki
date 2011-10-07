Useful to negate rules.

Basic Usage
-----------

```php
<?php
use Respect\Validation\Validator as v;

$result = v::not(v::between(10,20))->validate(30);
var_dump($result); //bool(true)

```
```php
<?php
use Respect\Validation\Validator as v;

$result = v::not(v::between(10,20))->validate(15);
var_dump($result); //bool(false)
```
[[Validation Messages]]
-------------------

This rule actually doesn't have its own messages. Instead, all other rules have negative messages that the Validation engine uses when they're combined with this.