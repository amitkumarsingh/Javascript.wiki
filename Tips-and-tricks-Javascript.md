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

### 4 - Be careful when using `typeof`, `instanceof` and `constructor`.

`typeof` : a JavaScript unary operator used to  return a string that represents the primitive type of a variable,  don’t forget that typeof null will return “object”, and for the majority of object types (Array, Date, and others) will return also “object”.    
`constructor` : is a property of the internal prototype property, which could be overridden by code.   
`instanceof` : is another JavaScript operator that check in all the prototypes chain the constructor it returns true if it’s found and false if not.   

````
var arr = ["a", "b", "c"];
typeof arr;   // return "object" 
arr  instanceof Array // true
arr.constructor();  //[]
````

### 5 – Create a Self-calling Function

This is often called a Self-Invoked Anonymous Function or Immediately Invoked Function Expression (IIFE). It is a function that executes automatically when you create it, and has the following form:

````
(function(){
    // some private code that will be executed automatically
})();  
(function(a,b){
    var result = a+b;
    return result;
})(10,20)
````

### 6 - Avoid declaring variables in conditional loops

````
\\ bad
for(var i = 0; i < 10; i++ )

\\good
var i = 0;
for(; i < 10; i++ )
````

### 7 - Keep in mind that primitive operations can be faster than function calls. Use VanillaJS.

For example, instead of using…
````
var min = Math.min(a,b); 
A.push(v);
````

…use…

````
var min = a < b ? a : b; 
A[A.length] = v;
````

### 8 – Use a switch/case statement instead of a series of if/else

Using switch/case is faster when there are more than 2 cases, and it is more elegant (better organized code). Avoid using it when you have more than 10 cases.

### 9 – Floating point problems

````
0.1 + 0.2 === 0.3 // is false 
9007199254740992 + 1 // is equal to 9007199254740992  
9007199254740992 + 2 // is equal to 9007199254740994
Why does this happen? 0.1 +0.2 is equal to 0.30000000000000004. 
````

What you need to know is that all JavaScript numbers are floating points represented internally in 64 bit binary according to the IEEE 754 standard.   
You can use toFixed() and toPrecision() to resolve this problem.

### 10 -  Check the properties of an object when using a for-in loop

This code snippet could be useful in order to avoid iterating through the properties from the object’s prototype.

````
for (var name in object) {  
    if (object.hasOwnProperty(name)) { 
        // do something with name                    
    }  
}
````

### 11 – Comma operator

````
var a = 0; 
var b = ( a++, 99 ); 
console.log(a);  // a will be equal to 1 
console.log(b);  // b is equal to 99
```` 

### 12 – Cache variables that need calculation or querying

In the case of a jQuery selector, we could cache the DOM element.

````
var navright = document.querySelector('#right'); 
var navleft = document.querySelector('#left'); 
var navup = document.querySelector('#up'); 
var navdown = document.querySelector('#down');
````

### 13 – Don’t use delete to remove an item from array

Use splice instead of using delete to delete an item from an array. Using delete replaces the item with undefined instead of the removing it from the array.

Instead of…

````
var items = [12, 548 ,'a' , 2 , 5478 , 'foo' , 8852, , 'Doe' ,2154 , 119 ]; 
items.length; // return 11 
delete items[3]; // return true 
items.length; // return 11 
/* items will be equal to [12, 548, "a", undefined × 1, 5478, "foo", 8852, undefined × 1, "Doe", 2154,       119]   *
````

### 14 – Empty an array

````
var myArray = [12 , 222 , 1000 ];  
myArray.length = 0; // myArray will be equal to [].
````

### 15 – Verify that a given argument is a number

````
function isNumber(n){
    return !isNaN(parseFloat(n)) && isFinite(n);
}
````