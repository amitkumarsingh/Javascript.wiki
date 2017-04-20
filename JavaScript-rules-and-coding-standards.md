## Table of contents

1. [Overview](#overview)
2. [Variables](#variables)
3. [Operators](#operators)
4. [Objects](#objects)
5. [Functions](#functions)
6. [Lexical Scoping](#lexical-scoping)
7. [JSDocs](#jsdocs)

## Overview

Coding conventions are style guidelines for programming. They typically cover:

Naming and declaration rules for variables and functions.
Rules for the use of white space, indentation, and comments.
Programming practices and principles
Coding conventions secure quality:

Improves code readability
Make code maintenance easier

## Variables

#### Naming
* All names start with a letter.
* Names should accurately describe what has or will be assigned to a variable in less than 50 characters (eslint: [`id-length`](http://eslint.org/docs/rules/id-length)). If you need more than 50 characters to describe a variable, add [JSDocs comments](#jsdocs).

```javascript
// bad
var superCalaFragilisticExpialidociousIsTooLongForAName = '51 characters';
```

* Names, except those for constants and those that include acronyms, should be written in camel case (eslint: [`camelcase`](http://eslint.org/docs/rules/camelcase)).

```javascript
// bad

var firstname = "John";
var lastname = "Doe";


var fullprice = price + (price * tax);


// good
var firstName = "John";
var lastName = "Doe";

var fullPrice = price + (price * tax);

```

* Those that include acronyms should have the acronym capitalised if each of its letters is pronounced when spoken, and it is not at the beginning of the name.

```javascript
// bad
var ID = '123-456';
var skuId = '567-890';
var CMSContent = '<div class="content"></div>';
var hasCmsContent = true;
var isDOMReady = true;
var renderHtml = false;

// good
var id = '123-456';
var skuID = '567-890';
var cmsContent = '<div class="content"></div>';
var hasCMSContent = true;
var isDomReady = true;
var renderHTML = false;
```

* Those for constants should be written in capitals in snake case.

```javascript
// bad
var invalidConstantName = 'invalid';
var invalid_constant_name = 'invalid';

// good
var VALID_CONSTANT_NAME = 'valid';
```

* Names should only be prefixed with an underscore to denote a local reference to a function parameter, since they cannot be reassigned (eslint: [`no-param-reassign`](http://eslint.org/docs/rules/no-param-reassign)).

```javascript
// bad
function () {
  var _className = 'tesco';

  ...
}

function (args) {
  var _name = args.className;

  ...
}

// good
function (className) {
  var _className = className;

  if (someCondition) {
    _className += ' invalid';
  }

  ...
}

```

* In the same vein, local references to `this` should always be `_this` (eslint: [`consistent-this`](http://eslint.org/docs/rules/consistent-this)).

```javascript
// bad
var self = this;

// good
var _this = this;
```

* To distinguish the names of variables assigned to boolean values, if required, the names should start with 'is', 'has', 'to', etc.

```javascript
// bad
var values = true;
var name = false;

// good
var hasValues = true;
var isName = false;
var available = true;
var subscribable = false;
```

* Names must not match reserved words (eslint: [`id-blacklist`](http://eslint.org/docs/rules/id-blacklist)). The full list of blacklisted words are in the [eslint config](https://github.dev.global.tesco.org/43GMO/GMO/blob/master/build/Hybrid-UI/Grunt/.eslintrc).

#### Declaration

* Variables should always be assigned to a value on declaration. If a variable does not have a value on declaration, it should be assigned to the empty/falsy type of which it will be reassigned to later (eslint: [`init-declarations`](http://eslint.org/docs/rules/init-declarations)). If the variables could be reassigned to multiple types, it should be assigned to `undefined` on declaration.

```javascript
// bad
var id;
...
id = '123-4567';

var name = null;
...
name = 'alfa';

// good
var id = '';
...
id = '123-4567';

var names = [];
...
names = ['alfa', 'bravo', 'charlie'];
```

* Variables should always be declared together at the top of a function with just one `var` (eslint: [`one-var`](http://eslint.org/docs/rules/one-var)).

```javascript
// bad
function () {
  var alfa = '';
  var bravo = 0;
  var charlie = [];

  ...
}

// good
function () {
  var alfa = '',
    bravo = 0,
    charlie = [];

  ...
}
```

* There should always be an empty line after a variable declaration (eslint: [`newline-after-var`](http://eslint.org/docs/rules/newline-after-var)).

```javascript
// bad
function () {
  var alfa = '';
  if (someCondition) {
    doSomething();
  }

  ...
}

// good
function () {
  var alfa = '';

  if (someCondition) {
    doSomething();
  }

  ...
}
```

[Back to top](#table-of-contents)

## Operators

#### Stylistic issues

* Always put spaces around operators ( = + - * / ), and after commas;
* Always use 4 spaces for indentation of code blocks;
* Always end a simple statement with a semicolon.
* For readability, avoid lines longer than 80 characters. If a JavaScript statement does not fit on one line, the best place to break it, is after an operator or a comma.
* General rules for complex (compound) statements:

	Put the opening bracket at the end of the first line.
	Use one space before the opening bracket.
	Put the closing bracket on a new line, without leading spaces.
	Do not end a complex statement with a semicolon.

* When conditions with operators span more than one line, each new line should start with an operator (eslint: [`operator-linebreak`](http://eslint.org/docs/rules/operator-linebreak)).

```javascript
// bad
var a = 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. In quis lectus condimentum, ' +
  'lobortis felis vel, tincidunt nunc. Maecenas sit amet lectus id lectus pretium malesuada at ' +
  'sed dolor. Curabitur ac vulputate tellus, in pretium nisi. Cum sociis natoque penatibus et magnis ' +
  'dis parturient montes, nascetur ridiculus mus. Sed dictum justo ac magna placerat, et scelerisque';

var b = typeof a === 'string' ?
  'This is a string' : 'This is not a string';

if (someCondition ||
    anotherCondition) {
  doSomething();
}

// good
var a = 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. In quis lectus condimentum, '
  + 'lobortis felis vel, tincidunt nunc. Maecenas sit amet lectus id lectus pretium malesuada at '
  + 'sed dolor. Curabitur ac vulputate tellus, in pretium nisi. Cum sociis natoque penatibus et magnis '
  + 'dis parturient montes, nascetur ridiculus mus. Sed dictum justo ac magna placerat, et scelerisque';

var b = typeof a === 'string'
  ? 'This is a string' : 'This is not a string';

var x = y + z;
var values = ["Volvo", "Saab", "Fiat"];

if (someCondition
    || anotherCondition) {
  doSomething();
}

//code indentation

function toCelsius(fahrenheit) {
    return (5 / 9) * (fahrenheit - 32);
}

//statement rules

var values = ["Volvo", "Saab", "Fiat"];

var person = {
    firstName: "John",
    lastName: "Doe",
    age: 50,
    eyeColor: "blue"
};
```

[Back to top](#table-of-contents)

## Objects

#### Private properties/methods
* Although javascript does not support the concept of private, any 'private' properties or methods should be prefixed with an underscore and should not be directly accessed from outside an object.
* General rules for object definitions:

	Place the opening bracket on the same line as the object name.
	Use colon plus one space between each property and its value.
	Use quotes around string values, not around numeric values.
	Do not add a comma after the last property-value pair.
	Place the closing bracket on a new line, without leading spaces.
	Always end an object definition with a semicolon.

```javascript
var person = {
    firstName: "John",
    lastName: "Doe",
    age: 50,
    eyeColor: "blue"
};
//Short objects can be written compressed, on one line, using spaces only between properties, like this:

var person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};
```

#### Lexical scoping

* If you must query an reference to a object with a large number of levels multiple times. Lexical scope lookups are expensive for the JavaScript VM to perform, so store a local reference to query.

```javascript
// bad
if (window.appController.pageController.mc.model.sku.id === null) {
  if (window.appController.pageController.mc.model.product.id === null) {
    doSomething();
  }
}

// good
var appModelRef = window.appController.pageController.mc.model;

if (appModelRef.sku.id === null) {
  if (appModelRef.product.id === null) {
    doSomething();
  }
}
```

[Back to top](#table-of-contents)

## Functions

#### Stylistic issues

* A method chain should not be longer than three on one line. If a chain is longer than three, then each call should be on a new line (eslint: [`newline-per-chained-call`](http://eslint.org/docs/rules/newline-per-chained-call)).

```javascript
// bad
$('#a').find('.b').first().val('c');

// good
$('#a')
  .find('.b')
  .first()
  .val('c');
```

[Back to top](#table-of-contents)

## JSDocs

We use [JSDocs](http://usejsdoc.org/) to document code. All functions, including those declared on the prototype, should be accompanied by valid JSDocs (eslint: [`valid-jsdoc`](http://eslint.org/docs/rules/valid-jsdoc) and [`require-jsdoc`](http://eslint.org/docs/rules/require-jsdoc)). Descriptions are optional. This documentation is a valuable reference for developers, provides data to code intelligence tools and helps break up code to make it more readable.

[Back to top](#table-of-contents)