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
## Use Bracket Notation to Find the Nth Character in a String

Remember that computers start counting at 0, so the first character is actually the zeroth character.

```
var myName = "Sam";
myName[2]; // is "m"
```

***
## Use Bracket Notation to Find the Last Character in a String

To get the last letter of a string, you can subtract one from the string's length: `myStr[myStr.length-1]`

***
## Use Bracket Notation to Find the NthtoLast Character in a String

This will provide you with the 3rd to last letter, for example: `myStr[myStr.length-3]`

***
## Word Blanks

```
function wordBlanks(myNoun, myAdjective, myVerb, myAdverb) {
 var result = "The " + myAdjective + " and " + myNoun + " and " + myVerb + " and " + myAdverb + ".";
 return result
}
wordBlanks("dog", "big", "ran", "quickly");
```

***
## Store Multiple Values in one Variable using JavaScript Arrays

`var sandwich = ["peanut butter", "jelly", "bread"];`

***
## Nest one Array within Another Array

A multi-dimensional Array: `var myArray = [["Bulls", 23], ["White Sox", 45]];`

***
## Access Array Data with Indexes

Same as access characters in a string, they are zero-based indexing.

```
var array = [1,2,3];
array[0]; // Equals 1
var data = array[2]; // Equals 2
```

***
## Modify Array Data With Indexes

Unlike strings, the entries of arrays are mutable and can ben changed.

```
var ourArray = [3,2,1];
ourArray[0] = 1; //Equals [1,2,1]
```

***
## Access MultiDimensional Arrays with Indexes

They are array of arrays.

```
var arr = [
 [1,2,3],
 [4,5,6],
 [7,8,9],
 [[10,11,12], 13, 14],
];
arr[3]; // Equals [[10,11,12], 13, 14]
arr[3][0]; // Equals [10,11,12]
arr[3][0][1]; // Equals 11
```

***
## Manipulate Arrays with push

Use the .push() function to append data to the end of an array.

```
var arr = [1,2,3];
arr.push(4); // arr is now [1,2,3,4]
```

***
## Manipulate Arrays with pop

Use the .pop to change the data in an array, it's used to "pop" a value of the end of an array. Any type of entry can be "popped" of an array - numbers, strings, even nested arrays: `var oneDown = [1,4,6].pop() // The variable oneDown now holds the value 6, and the array becomes [1,4]`

***
## Manipulate Arrays with shift

Use the .shift() function to remove the first element, as .pop() removed the last element in an array.

```
var ourArray = ["Sam", "J", ["dog"]];
removedfromOurArray = ourArray.shift(); // removedfromOurArray is now "Sam", and ourArray is now ["J", ["dog"]]
```

***
## Manipulate Arrays with unshift

Use .unshift() to add elements to the beginning of an array.

```
var ourArray = ["Some", "Sample", "Text"];
ourArray.Shift(); // ourArray now equals ["Sample", "Text"]
ourArray.unshift("Cool"); // ourArray now equals ["Cool", "Sample", "Text"]
```

***
## Shopping List

Example: `var shoppingList = [["Milk",1], ["Eggs",12], ["Bread",2]];`

***
## Write Reusable JavaScript with Functions

We can divide our code into reusable functions.

```
function functionName() {
 console.log("Hello world"); // This function will print out the message "Hello world" on the dev console
}
```

You can call or invoke this function by using its name followed by parenthesis, like this: `functionName();`

***
## Passing Values to Functions with Arguments

Parameters are variables that act as placeholders for the values that are to be input into a function when it's called.

```
function functionName(param1, param2) {
 console.log(param1, param2);
}
```

***
## Global Scope and Functions

In JavaScript, the scope refers to the visibility of variables. Variables which are defined outside of a function block have Global scope. This means they can be used everywhere in your JavaScript code. If you declare a variable without the var before, this creates a global variable with unintended consequences, avoid this.

```
var myGlobal = 12; // Example of a global scope

function myFunction(para1) {
}
```

***
## Local Scope and Functions

Variables that are declared within a function, as well as the function parameters have Local scope. That means, they are only visible within that function.

```
function myTest() {
 var myVar = "Local variable"; // Example of a local variable, calling this outside the function will produce "undefined"
}
```

***
## Global vs Local Scope in Functions

You can have both local and global variables with the same name. However the local variable takes precedence over the global variable.

```
var someVar = "Hat";
function myFunction() {
 var someVar = "Head";
 return someVar; // This will return "Head", as it is the local variable in this function
}
```

***
## Return a Value from a Function with Return

We can pass values into a function with arguments. You can use a return statement to send a value back out of a function.

```
function plusThree(num) {
 return num + 3;
}
var answer = plusThree(5); // 8
```

***
## Assignment with a Returned Value

We can take the return value of a function and assign it to a variable.

```
function addNums(num1, num2) {
 var addedNums = num1 + num 2;
 return addedNums;
}
ourSum = addNums(5, 12); // Will call addNums function, which returns a value of 17 and assigns it to ourSum variable
```

***
## Stand in Line

In Computer Science a queue is an abstract Data Structure where items are kept in order. This function add the number to the end of the array, then remove the first element.
```
function nextInLine(arr, item) {
 arr.push(item);
 return arr.shift();
}
```

***
## Understanding Boolean Values

Booleans may only be one of two values, true (on) or false (off). Booleans are never written with quotes: `return true;`

***
## Use Conditional Logic with If Statements

If statements are known as Boolean conditions because they may only be true or false.

```
function test(myCondition) {
 if (myCondition) {
  return "It was true";
 }
 return "It was false";
}
test(true); // Returns "It was true"
test(false); // Returns "It was false"
```

***
## Comparison with the Equality Operator

The equality operator is ==. It is different from =, as this one assigns the value at the right of the operator to a variable to the left.

```
function equalityTest(myVal) {
 if (myVal == 10) {
 return "Equal";
 }
 return "Not equal";
}
```

***
## Comparison with the Strict Equality Operator

Strict equality === tests both the data type and the value of the compared elements.

```
3 === 3 // True, both are numbers
3 === "3" // False, one is a number and one is a string
```

***
## Comparison with the Inequality Operator

This is the opposite of the equality operator. It means "not equal" and returns false where equality would return true, and vice versa.

```
1 != 2 // true
1 != "1" // false
1 != '1' // false
1 != true // false
0 != false // false
```

***
## Comparison with the Strict Inequality Operator

This operator !== is means "strictly not equal" and returns false where strict equality would return true, and vice versa.

```
3 !== 3 // false
3 !== '3' // true
4 !== 3 // true
```

***
## Comparison with the Greater Than Operator

If the number to the left is greater than the number to the right with >, it returns true.

```
5 > 3 // true
7 > '3' // true
2 > 3 // false
'1' > 9 // false
```

***
## Comparison with the Greater Than or Equal To Operator

If the number to the left is greater than or equal to the number on the right, it returns true.

```
6 >= 6 // true
7 >= '3' // true
2 <= 9 // false
'7' >= 9 // false
```

***
## Comparison with the Less Than Operator

If the number to the left is less than the number to the right, it returns true.

```
2 < 5 // true
'3' > 7 // true
5 < 5 // false
3 < 2 // false
'8' < 4 // false
```

***
## Comparison with the Less Than Or Equal To Operator

If the number to the left is less than or equal to the number to the right, it returns true.

```
4 <= 5 // true
'7' <= 7 // true
5 <= 5 // true
3 <= 2 // false
'8' <= 4 // false
```

***
## Comparisons with the Logical And Operator

The && operator returns true if and only if the operands to the left and right of it are true. The if statement below will return "Yes" only for numbers 6, 7, 8, and 9.

```
if (num > 5 && num < 10) {
 return "Yes";
}
return "No";
```

***
## Comparisons with the Logical Or Operator

The || operator returns true if either of the operands is true. The if statement below will return "Yes" for numbers 5, 6, 7, 8, 9, and 10.

```
if (num > 10 || num < 5) {
 return "No";
}
return "Yes";
```

***
## Introducing Else Statements

This alternative statement will run if the condition is not met for the if statement.

```
if (num > 10) {
 return "Bigger than 10";
} else {
 return "10 or less";
}
```

***
## Introducing Else If Statements

You can chain if statements together with else if statements.

```
if (num > 15) {
 return "Bigger than 15";
} else if (num < 5) {
 return "Smaller than 5";
} else {
 return "Between 5 and 15";
}
```

***
## Logical Order in If Else Statements

The loop is executed from top to bottom so you will want to be careful of what statement comes first.

```
function foo(x) {
 if (x < 1) {
 return "Less than one";
 } else if (x < 2) {
 return "Less than two";
 } else {
  return "Greater than or equal to 2";
 }
}
function bar(x) {
 if (x < 2) {
  return "Less than two";
 } else if (x < 1) {
  return "Less than one";
 } else {
  return "Greater than or equal to 2";
 }
}
foo(0) // "Less than one"
bar(0) // "Less than two"
```

***
## Chaining If Else Statements

No new code.

***
## Golf Code

```
function golfScore(par, strokes) {
 if (strokes == 1 ) {
  return "Hole-in-one!";
 } else if (strokes <= par-2) {
  return "Eagle";
 } else if (strokes == par-1) {
  return "Birdie";
 } else if (strokes == par) {
  return "Par";
 } else if (strokes == par+1) {
  return "Bogey";
 } else if (strokes == par+2) {
  return "Double Bogey";
 } else {
  return "Go Home!"
 }
}
```

***
## Selecting from many options with Switch Statements

A switch statement tests a value and can have many case statements which defines various possible values.

```
switch (val) {
 case 1:
  return "alpha";
  break;
 case 2:
  return "beta";
  break;
 case 3:
  return "gamma";
  break;
}
```

***
## Adding a default option in Switch statements

You can add the default statement which will be executed if no matching case statements are found.

```
switch (val) {
 case 1:
  return "alpha";
  break;
 case 2:
  return "beta";
  break;
 case 3:
  return "gamma";
  break;
 default:
  return "default";
}
```

***
## Multiple Identical Options in Switch Statements

If the break statement is omitted from a switch statement's case, the follow case will be executed.

```
switch(val) {
 case 1:
 case 2:
 case 3:
  result = "1, 2, or 3";
  break;
 case 4:
  result = "4 alone";
}
```

***
## Replacing If Else Chains with Switch

```
if (val === 1) {
 answer = "a";
} else if (val === 2) {
 answer = "b";
} else {
 answer = "c";
}
// Can be replaced with:
switch (val) {
 case 1:
  answer = "a";
  break;
 case 2:
  answer = "b";
  break;
 default:
  answer = "c";
}
```

***
## Returning Boolean Values from Functions

Since === returns true or false, we can return the result of the comparison.

```
function isEqual(a, b) P
 if (a == b) {
  return true;
 } else {
  return false;
 }
}
// Can be replaced with:
function isEqual(a, b) {
 return a === b;
}
```

***
## Return Early Pattern for Functions

When a return statement is reached, the execution of the current function stops and control returns to the calling location.

```
function myFun() {
 console.log("Hello");
 return "World";
 console.log("Bye");
}
myFun(); // This outputs "Hello" to the console, returns "World", but "Bye" is never output
```

***
## Counting Cards

```
var count = 0;
function cc(card) {
 if (card >= 2 && card <= 6) {
  count++;
  if (count >= 1) {
   return count + " Bet";
  } else {
   return count + " Hold";
  }
 } else if (card == 10 || card == 'J' || card == 'Q' || card = 'K' || card == 'A') {
  count--;
  if (count >= 1) {
   return count + " Bet";
  } else {
   return count + " Hold";
  }
 } else {
  if (count >= 1) {
   return count + " Bet";
  } else {
   return count + " Hold";
  }
 }
 return "Change Me";
}
cc(2); cc(3); cc(7); cc('K'); cc('A');
```

***
## Build JavaScript Objects

Objects are similar to arrays, except that instead of using indexes to access and modify their data, you access the data in objects through properties.

```
var dog = {
 "name": "Murphy",
 "legs": 4,
 "tails": 1,
 "enemies": ["Water", "Dogs"]
};
```

***
## Accessing Objects Properties with the Dot Operator

There are 2 ways to access the properties of an object: The dot operator . and bracket notation [], similar to an array. The dot . operator is what you use when you know the name of the property you're trying to access ahead of time.

```
var myObj = {
 prop1: "val1",
 prop2: "val2"
};
var prop1val = myObj.prop1; // val1
var prop2val = myObj.prop2; // val2
```

***
## Accessing Objects Properties with Bracket Notation

If the property of the object you are trying to access has a space in it, you will need to use bracket notation.

```
var myObj = {
 "Space Name": "Kirk",
 "More Space": "Spock"
};
myObj["Space Name"]; // Kirk
myObj["More Space"]; // Spock
```

***
## Accessing Objects Properties with Variables

```
var someProp = "propName";
var myObj = {
 propName: "Some Value"
};
myObj[someProp]; // "Some Value"
```

***
## Updating Object Properties

```
var myDog = {
 "name": "Camper"
};
ourDog.name = "Happy Camper"; // or
ourDog.["name"] = "Happy Camper";
```

***
## Add New Properties to a JavaScript Object

```
var myDog = {
 "name": "Camper"
};
myDog.bark = "Bow wow"; // or
myDog.["bark"] = "Bow wow";
```

***
## Delete Properties from a JavaScript Object

```
var myDog = {
 "name": "Camper",
 "bark": "Bow wow"
};
delete myDog.bark; // or
delete myDog["bark"];
```

***
## Using Objects for Lookups

```
var alpha = {
 1: "Z",
 2: "Y",
 3: "X",
};
alpha[1]; // "Z"
var value = 2;
alpha[value]; // "Y"
```

***
## Testing Objects for Properties

We can use the .hasOwnProperty(propName) method of objects to determine if that object has the given property name. This returns true or false.

```
var myObj = {
 top: "hat",
 bottom: "pants"
};
myObj.hasOwnProperty("top"); // true
myObj.hasOwnProperty("middle"); // false
```

***
## Manipulating Complex Objects

JavaScript Object Notation or JSON is a related data interchange format used to store data. Objects hold data in a property array, which has a key-value format. Every object needs a comma after it, unless it's the last object in the array.

```
 var myMusic = [{
 "artist": "Billy Joel",
 "title": "Piano Man",
 "release_year": 1973,
 "formats": [
  "CS",
  "8T",
  "LP"],
 "gold": true
},
 {
  "artist": "Billy Joel",
  "title": "Piano Man",
  "release_year": 1973,
  "formats": [
   "CS",
   "8T",
   "LP"],
  "gold": true
 }
];
```

***
## Accessing Nested Objects

```
var ourStorage = {
 "desk": {
  "drawer": "stapler"
 },
 "cabinet": {
  "top drawer": {
   "folder1": "a file",
   "folder2": "secrets"
  },
  "bottom drawer": "soda"
 }
};
ourStorage.cabinet["top drawer"].folder2; // "secrets"
ourStorage.desk.drawer; // "stapler"
```

***
## Accessing Nested Arrays

```
var ourPets = [
 {
  animalType: "cat",
  names: [
   "Meowzer",
   "Fluffy",
   "Kit Kat"
  ]
 },
 {
  animalType: "dog",
  names: [
   "Spot",
   "Bowser",
   "Frankie"
  ]
 }
];
ourPets[0].names[1]; // Fluffy
ourPets[1].names[0]; // Spot
```

***
## Iterate with JavaScript For Loops

The for loop runs for a specific number of times. For loops are declared with three optional expressions separated by semicolons: `for ([initialization]; [condition]; [final-expression])`

The condition statement is evaluated at the beginning of every loop iteration and will continue as long as it evaluates to true. The final-expression is executed at the end of each loop iteration, prior to the next condition check and is usually used to increment or decrement your loop counter.

```
var ourArray = [];
for (var i = 0; i < 5; i++) {
 ourArray.push(i);
}
// ourArray now contains [0,1,2,3,4]
```

***
## Iterate Odd Numbers with a For Loop

```
var ourArray = [];
for (var i = 0; i < 10; i += 2) {
 ourArray.push(i);
} // ourArray now contains [0,2,4,6,8]
```

***
## Count Backwards With a For Loop

```
var ourArray = [];
for (var i = 10; i > 0; i -= 2) {
 ourArray.push(i)
} // ourArray now contains [10,8,6,4,2]
```

***
## Iterate Through An Array with a For Loop

```
var arr = [10,9,8,7,6];
for (var i = 0; i < arr.length; i++) {
 console.log(arr[i]);
} // Remember that Arrays have zero-based numbering, so the last index of the array is length-1
```

***
## Nesting For Loops

```
var arr = [
 [1,2], [3,4], [5,6]
];
for (var i = 0; i < arr.length; i++) {
 for (var j = 0; j < arr[i].length; j++) {
  console.log(arr[i][j]);
 }
}
```

***
## Iterate with JavaScript While Loops

```
var ourArray = [];
var i = 0;
while (i < 5) {
 ourArray.push(i);
 i++;
} // ourArray now contains [0,1,2,3,4]
```

***
## Profile Lookup

```
var contacts = [
 {
  "name": "Sam",
  "number": "123"
 },
 {
  "name": "Kat",
  "number": "123",
  "likes": "dogs"
 }
];
function lookUp(firstName, prop) {
 for (var i = 0; i < contacts.length; i++) {
  if (contacts[i].name === firstName) {
   if (contacts[i].hasOwnProperty(prop)) {
    return contacts[i][prop];
   } else {
    return "No such property";
   }
  }
 }
 return "No such contact";
}
```

***
## Generate Random Fractions with JavaScript

JavaScript has a Math.random() function that generates a random decimal number between 0 (inclusive) and not quite up to 1 (exclusive): `var a = Math.random();`

***
## Generate Random Whole Numbers with JavaScript

We are calling the Math.random(), multiplying the result by 20, then passing the value to Math.floor() function to round the value down to the nearest whole number: `Math.floor(Math.random() * 20);`

***
## Generate Random Whole Numbers within a Range

You need to define a minimum and maximum range: `Math.floor(Math.random() * (max - min + 1)) + min`

***
## Sift through Text with Regular Expressions

Regular expressions are used to find certain words or patterns inside of strings. To find the word 'the' in the string 'the dog chased the cats', we could used the regular expression: `/the/gi`
`-` / is the start of the regular expression
`the` is the pattern we want to match
`/` is the end of the regular expression
`g` means global, which causes the pattern to return all matches in the string, not just the first one
`i` means that we want to ignore the case (uppercase or lowercase) when searching for the pattern

***
## Find Numbers with Regular Expressions

The digital selector \d which is used to retrieve one digit (0-9) in a string: `/\d/g`

Appending a plus sign + after the selector allows this regular expression to match one or more digits: `/\d+/g`

***
## Find Whitespace with Regular Expression

We can also use regular expression selectors like \s to find whitespace characters (" " (space), \r (the carriage return), \n (newline), \t (tab), and \f (the form feed). It looks like: `/\s+/g`

***
## Invert Regular Expression Matches with JavaScript

As example, \s will match any whitespace, and \S will match anything that isn't whitespace: `/\S/g`

***
## [Back to top](https://github.com/SamLegros/developmentnotes/wiki/%5BFree-Code-Camp%5D-Basic-JavaScript#comment-your-javascript-code)