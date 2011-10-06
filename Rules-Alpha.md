Check if string only contains Alpha characters.

##Basic usage

Importing...   

` <?php use Respect\Validation\Validator as v; `

Verify if 'Respect' only have Alpha chars:   

`v::alpha()->assert('Respect');  //true`

Allow certain chars in the validator:   

`v::alpha('.')->assert('Respect.is.awesome'); //true`    

`v::alpha('13407')->assert('R3sp3c7.1s.4w3s0m3'); //true`

## Properties

**$stringFormat**   
Visibility: _Public_  
Type: _String_    
Default Value: `'/^\s*[a-zA-Z]+([a-zA-Z]|\s)*$**/'`   
Description: _Regex Pattern_   

**$additionalChars**   
Visibility: _Public_   
Type: _String_   
Default Value: `''`   
Description: _Additional Characters_    

## Methods

**__construct** `( string $additionalChars='') : void`  
Sets $AdditionalChars
   
**validate** `( mixed $input) : boolean`    
Return true if $input contains only valid chars
