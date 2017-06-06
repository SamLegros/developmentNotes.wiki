## Comment your JavaScript Code

`// This is an in-line comment.`

```
/* This is a
   multi-line comment */
```

***
## Declare JavaScript Variables

JavaScript provides seven different data types: undefined, null, boolean, string, symbol, number, and object. Variables allow computers to store and manipulate data in a dynamic fashion: `var ourName;`

***
## Storing Values with the Assignment Operator

Assignments always goes from right to left. Everything to the right of the = operator is resolved before the value is assigned to the variable to the left of the operator: `myVar = 5;`

***
## Initializing Variables with the Assignment Operator

It's common to initialize a variable to an initial value in the same line as it's declared: `var myVar = 0;`

***
## Understanding Uninitialized Variables

When JavaScript variables are declared, they have an initial value of undefined. If you do a mathematical operation on an undefined variable, your result will be NaN which mean "Not a Number". If you concatenate a string with an undefined variable, you will get a literal string of "undefined".

***
## Understanding Case Sensitivity In Variables

The best practice is to write variable names in JavaScript in camelCase. Where several words are joined together, with every word beginning with a capital letter, except the first word.

***
## Add Two Numbers with JavaScript

Use the + operation to add numbers: `myVar = 5+10; // assigned 15`

***
## Subtract One Number from Another with JavaScript

Use the - operation for subtraction: `myVar = 12-6; // assigned 6`

***
## Multiply Two Numbers with JavaScript

Use the * operation for multiplication of two numbers: `myVar = 13*13; // assigned 169`

***
## Divide One Number by Another with JavaScript

Use the / operation for division: `myVar = 16/2; // assigned 8`

***
## Increment a Number with JavaScript

Use the ++ operation to increment a value: `i++;` is the equivalent of `i = i+1;`

***
## Decrement a Number with JavaScript

Use the -- operation to decrement a value: `i--;` is equivalent of `i = i-1;`

***
## Create Decimal Numbers with JavaScript

Decimal numbers are sometimes referred to as floating point numbers or floats: `myVar = 5.7;`

***
## Multiply Two Decimals with JavaScript

`var myVar = 2.0 * 2.5; // assigned 5`

***
## Divide One Decimal by Another with JavaScript

`var myVar = 4.4 / 2.0; // assigned 2,2`

***
## Finding the Remainder in JavaScript

The % operation gives the remainder of the division of two numbers. The remainder operation is something incorrectly referred to as the "modulus" operator. It's very similar to modulus, but does not work properly with negative numbers

```
17 % 2 = 1 // 17 is odd
48 % 2 = 0 // 48 is even
```

***
## Compound Assignment with Augmented Addition

The += operation adds a number to a variable: `myVar += 5;` is equivalent of `myVar = myVar + 5;`

***
## Compound Assignment with Augmented Subtraction

The -= operation subtracts a number from a variable: `myVar -= 5;` is equivalent of `myVar = myVar - 5;`

***
## Compound Assignment with Augmented Multiplication

The *= operation multiplies a variable by a number: `myVar *= 5` is equivalent of `myVar = myVar * 5;`

***
## Compound Assignment with Augmented Division

The /= operation divides a variable by another number: `myVar /= 5;` is equivalent of `myVar = myVar / 5;`

***
## Convert Celsius to Fahrenheit

The algorithm to convert Celsius to Fahrenheit is the temperature in Celsius time 9/5, plus 32.

```
function convertToF(celsius) {
 var fahrenheit;
 fahrenheit = (celsius * (9/5) + 32);
 return fahrenheit;
}
```

***
## Declare String Variables

`var myString = "Some text";`

***
## Escaping Literal Quotes in Strings

If you need literal quotes inside a string (" or '), place a backslash (\) in front of the quote: `var myString = "Some \"Quoted\" text";`

***
## Quoting Strings with Single Quotes

String values in JavaScript can be written with single or double quotes, as long as the start and end match. If you use one type, you don't need to escape the other: `var myString = 'Some "Quoted" text`

***
## Escape Sequences in Strings

\' single quote, \" double quote, \\ backslash, \n newline, \r carriage return, \t tab, \b backspace, \f form feed.

***
## Concatenating Strings with Plus Operator

Use the + operator to build new strings out of other strings by concatenating them together: `"My name is Sam," + " I concatenate."`

Watch our for spaces. Concatenation does not add spaces between concatenated strings, so you need to add them yourself.

***
## Concatenating Strings with the Plus Equals Operator

Use the += operation to concatenate a string onto the end of an existing string variable.

```
var myStr = "This is the first sentence. ";
myStr += "This is the second sentence.";
```

***
## Constructing Strings with Variables

```
var myName = "Sam";
var myStr = "My name is " + myName + " and I am cool.";
```

***
## Appending Variables to Strings

We can append variables to a string using the += operator.

```
var someAdjective = "awesome!";
var myStr = "Learning to code is ";
myStr += someAdjective;
```

***
## Find the length of a String

Use .length after the string variable or string literal: `some text.length; // 9`

***
## Use Bracket Notation to Find the First Character in a String

Bracket notation is a way to get a character at a specific index within a string. They are zero-based indexing, meaning they start at 0.

```
var myName = "Sam";
myName[0]; // is "S"
```

***
## Understand String Immutability

In JavaScript, String values are immutable, which means they cannot be altered once created.

```
var myStr = "Bob";
myStr[0] = "J"; // This action cannot be done

var myStr = "Bob";
myStr = "Job"; // This can, because we're assigning a new string to the same value
```

***
## 