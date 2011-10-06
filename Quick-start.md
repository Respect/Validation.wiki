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

Installation
------------

**Work in progress, needs better installation instructions**

---------------------------------------------------------------------------------------------------
Please check our [full documentation](https://github.com/Respect/Validation/wiki) for more samples!
