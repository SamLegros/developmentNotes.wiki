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
## 