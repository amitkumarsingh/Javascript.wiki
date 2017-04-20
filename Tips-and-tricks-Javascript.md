## Few tips and tricks Javascript

### 1 – Don’t forget `var` keyword when assigning a variable’s value for the first time.
Assignment to an undeclared variable automatically results in a global variable being created. Avoid global variables.

````
//example

firstName = 'Amit'; //declares firstName as global variable
````
### 2 – use `===` instead of `==`

The == (or !=) operator performs an automatic type conversion if needed. The === (or !==) operator will not perform any conversion. It compares the value and the type, which could be considered faster than ==.

````
[10] === 10    // is false
[10]  == 10    // is true
'10' == 10     // is true
'10' === 10    // is false
 []   == 0     // is true
 [] ===  0     // is false
 '' == false   // is true but true == "a" is false
 '' ===   false // is false 
````

### 3 – `undefined`, `null`, `0`, `false`, `NaN`, `''` (empty string) are all falsy.

To check for any falsy always use `!!` which will always return false for any of the above type.

````
if(!!undefined) { // evaluates to false
  //do something
}
````

### 4 Be careful when using `typeof`, `instanceof` and `constructor`.

`typeof` : a JavaScript unary operator used to  return a string that represents the primitive type of a variable,  don’t forget that typeof null will return “object”, and for the majority of object types (Array, Date, and others) will return also “object”.    
`constructor` : is a property of the internal prototype property, which could be overridden by code.   
`instanceof` : is another JavaScript operator that check in all the prototypes chain the constructor it returns true if it’s found and false if not.   

````
var arr = ["a", "b", "c"];
typeof arr;   // return "object" 
arr  instanceof Array // true
arr.constructor();  //[]
````