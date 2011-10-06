Hey! Look at this:

`v::date('Y-m-d')->minimumAge(18)->validate($userBirthday);`

This is the one-liner validator you'll ever need to check if some user birthday is valid using Respect\Validation. However, if you use pure PHP, you'll end up validating with something [like this](https://gist.github.com/1266395) (do not click, nightmare alert).

Respect\Validation allows you to create reusable, chained, composed awesome validators. It has been described as a jQuery for data validation.

Here are some more awesome one-liners:

* Validator for twitter screen name:
  `v::alnum('_')->noWhitespace()->length(1,15);`
* Validates an array with several integers:
  `v::each(v::int());`
* A valid gmail:
  `v::email()->endsWith('@gmail.com');`

Reuse
-----
Each validator is reusable. Let's say you want to validate a lot of twitter screen names:

```php
<?php

$screenNameValidator = v::alnum('_')->noWhitespace()->length(1,15);
$result1 = $screenNameValidator->validate('alganet'); //bool(true)
$result2 = $screenNameValidator->validate('gaigalas.net'); //bool(false)
$result3 = $screenNameValidator->validate('github_php'); //bool(true)
```

Compose
-------

Each small cell of validation is reusable. You can create new validators from existing ones:

```php
<?php

$arrayOfScreenNamesValidator = v::each($screenNameValidator);
$arrayOfScreenNamesValidator->validate(array('alganet', 'respect', 'github_php')); //bool(true)
$arrayOfScreenNamesValidator->validate(array('gaigalas.net', 'respect')); //bool(false)
```

```php
<?php
$myTwitter = array('screen_name' => 'alganet', 'location' => 'Brazil');
$arrayWithScreenNameValidator = v::key('screen_name', $screenNameValidator);
$arrayWithScreenNameValidator->validate($myTwitter); //bool(true)
```

Please check our [full documentation](https://github.com/Respect/Validation/wiki) for more samples!
