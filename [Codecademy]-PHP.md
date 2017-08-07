## Introduction to PHP - PHP in Action

PHP is a programming language that can do all sorts of things: evaluate form data sent from a browser, build custom web content to serve the browser, talk to a database, and even send and receive cookies (little packets of data that your browser uses to remember things, like if you are logged into a website.

A lot of PHP is actually regular old HTML. The PHP code is written in the `<?php` and `?>`.

***
## Introduction to PHP - Why Learn PHP?

You might say that you can do all this in JavaScript, which is true, but JavaScript's knowlege can be limited.

JavaScript generally runs in the browser, or client. This means it only really knows what's going on in your browser, plus whatever information it gets from the website(s) you're connecting to.

PHP runs on the same computer as the website you're visiting, which is known as the server. This means that it has access to all the information and files on that machine, which allows it to construct custom HTML pages to send to your browser, handle cookies, and run tasks or perform calculations with data from that website.

***
## Introduction to PHP - PHP and HTML

PHP code can be written right into your HTML, like this:

```
<body>
 <p>
  <?php
   echo "I'm learning PHP!";
  ?>
 </p>
</body>
```

The PHP code inside the `<?php` and `?>` delimiter. Here we use the function echo to output "I'm learning PHP!". We also end the line with a semicolon.

***
## Introduction to PHP - PHP Files

You might have noticed that our main file is now index.php instead of index.html. This is important! It tells the PHP interpreter that there's PHP code in the file to evaluate.

***
## Introduction to PHP - Echo

The echo function outputs strings. If you type:
```
<?php
 echo "Hello!";
?>
```

PHP will output Hello!. Make sure to end the line of code with a semicolon.

***
## Introduction to PHP - Strings

A string is a word or phrase between quotes, like so: `"Hello, world!"`.

You can type a string all at once, like this:
```
<?php
 echo "Hello, world!";
?>
```

Or use the concatenation operator, which glues several strings together:
```
<?php
 echo "Hello," . " " . "world" . "!";
?>
```

The concatenation operator is just a dot (.). If you are coming to PHP from JavaScript, the dot does the same thing for strings that + does in JavaScript.

***
## Introduction to PHP - Arithmetic

In addition to outputting strings, PHP can also do math:
```
<?php
 echo 5 * 7;
?>
```

Here we use the echo to multiply 5 and 7, and we end our line of code with a semicolon. PHP will output 35.

***
## Introduction to PHP - Variables

To do more complex coding, we need a way to "save" these values. We can do this using variables. A variable can store a string or a number, and gives it a specific case-sensitive name.
- `$myName = "Sam";`
- `$myAge = 23;`

All variable names in PHP start with a dollar sign ($).

***
## Introduction to PHP - Semicolons

Lines of PHP code end in semicolons (;). PHP requires semicolons at the end of each statement, which is the shorted unit of standalone code. For example, `echo "Hello!";` or `2 + 2;`

You can think of a statement as a complete PHP thought. 19 + or echo aren't complete thoughts, so you wouldn't put semicolons at the end of them.

***
## Introduction to PHP - Comments

Just like we sometimes put comments in our CSS `using /* this syntax */` or in our HTML `<!-- this syntax -->`, we can also put comments in our PHP code. We do that using two forward slashes `//`, like so:
```
<php
 echo "I get printed";
 // I don't, I'm a comment.
?>
```

***
## Introduction to PHP - Creating a Variable

`$myName = "Sam";`

***
## Introduction to PHP - Let the Machine Do the Math

`$myAge = 23;`

***
## Introduction to PHP - Echo it!

```
echo $myName;
echo $myAge;
```

***
## Conditionals and Control Flow - Comparisons

List of comparison operators:
- [>] Greater than
- [<] Less than
- [<=] Less than or equal to
- [>=] Greater than or equal to
- [==] Equal to
- [!=] Not equal to

***
## Conditionals and Control Flow - If Statements

An if statement is made up of the if keyword, a condition like we've seen before, and a pair of curly braces {}. If the answer to the condition is yes, the code inside the curly braces will run.

```
<?php
 $age = 17;
 if ($age > 16) {
  echo "You can drive!";
 }
?>
```

***
## Conditionals and Control Flow - Adding an Else

In addition to doing something when the condition is true, we can do something else if the condition is false. We can do this using an if / else statement:
```
<?php
 $name = "Sam";
 if ($name == "Simon") {
  print "I know you!";
 } else {
  print "Who are you?";
 }
?>
```

Just like before, if the condition is true, then only the code inside the pair of curly will run. Otherwise, the condition is false, so only the code inside the second pair of curly braces after the else keybord will run.

In the example above the condition `$name == "Simon"` evaluates to false since $name is Sam. Since the condition is false, only the code inside the curly braces after the else keywords runs, and prints out Who are you?

***
## Conditionals and Control Flow - All Together Now!

No new code.

***
## Control Flow: Switch - Glance at the Past!

No new code.

***
## Control Flow: Switch - Dipping Your Toe into Switch statements

A switch statement comes in handy when you have a series of if/elseif/else statements with multiple expressions that depend on the same value. The switch statement also provides a bit of efficiency and readability. Switches work like if statements, if a condition is true, it executes a block of code.

```
switch ($myNum) {
 case 0:
  echo "The value is 0";
  break;
 case 1:
  echo "The value is 1";
  break;
 case 2:
  echo "The value is 2";
  break;
 default:
  echo "The value isn't 0, 1, or 2";
}
```

***
## Control Flow: Switch - Switch Syntax

A switch statement is made up of the switch keyword, a variable to check, and a pair of curly braces {}.

Then we have a case block for each comparison. For example, `case 1: echo "The value is 1"; break;` checks whether  $myNum is equal to 1. If yes, it echos "The value is 1", and uses break to exit the switch statement.

Otherwise, the next case block runs.

If all cases return false, the default case gets executed.

***
## Control Flow: Switch - Multiple Cases. Falling through!

You sometimes want to make multiple expressions, all of which have the same result. Consider the follow if statement:
```
if ($i == 1 || $i == 2 || $i == 3) {
 echo "$i is somewhere between 1 and 3.";
}
```

With a switch statement, you can do this by adding cases right after another without a break. This is called falling through. The follow code works exactly like the above if statement.

```
case 1:
case 2:
case 3:
 echo "$i is somewhere between 1 and 3";
 break;
```

***
## Control Flow: Switch - Using "Endswitch". Syntactic Sugar!

There are two ways of creating a switch:
```
switch ($i) {

}
```

and
```
switch ($i):

endswitch;
```

The second switch is called alternative syntax. It exists to provide syntactic sugar (syntax within a programming language that is designed to make things easier to read or to express).

There is no difference when using either the curly brace syntax (first example) or alternative syntax (second example), it only provides readability, thus it's usually used when mixing HTML and PHP code in the same file.

***
## Control Flow: Switch - All On Your Own!

No new code.

***
## Arrays - What's an Array?

An array is a list of items, a bit like a shopping list. It allows you to store more than one item in only one variable.

`$array = array("Egg", "Tomato", "Beans");`

***
## Arrays - Array Syntax

Arrays start the same way as variables, with the $ sign, and then a name, followed by = .

However, this is when things start to get different. When declaring an array, we have to use array(). This tells PHP that $array is an array and not something else, such as a regular old variable.

You can add any type of information to an array, and you do it in much the same way as when declaring variables. Use "" when adding strings, and just enter the number when adding integers.

You must always remember, however, that each item in an array must be separated by a comma: , .

***
## Arrays - Creating Your First Array

`$friends = array("Katlynn", "Murphy", "Frank");`

***
## Arrays - Access by Offset with [ ]

Each item in an array is numbered starting from 0. For example, when we create an array:
```
<?php
 $myArray = array("do", "re", "mi");
?>
```

Each item is numbered starting from 0. The item "do" is in position 0, and the item "re" is in position 1, and so on. Therefore, we can access a particular item of the array using its position, like this:
```
<?php
 $myArray = array("do", "re", "mi");
 echo $myArray[0]; // outputs "do"
?>
```

First we create an array named $myArray.

Then we use echo to output the first item in $myArray. Since items are numbered starting from 0, "do" is at position 0.

***
## Arrays - Access by Offset with { }

PHP is a very flexible language. When accessing arrays by offset, you can actually use two different types of syntax: the [] syntax we've covered, or you can use curly braces {}. You can use the curly braces just like you use the square brackets:
```
<?php
 $myArray = array("do", "re", "mi");
 print $myArray{2}; // prints "mi"
?>
```

Both forms are equivalent, and using one or the other is totally up to you!

***
## Arrays - Modifying Array Elements

An item in an array can be changed by specifying its position and providing a new value, like this:
```
<?php
 $myArray = array("red", "blue", "yellow");
 echo $myArray[1]; // outputs "blue"
 $myArray[1] = "green";
 echo $myArray[1]; // outputs "green"
?>
```

First we create a new array $myArray with a list of colours.

Then we output the item at position 1. Since items are numbered starting from 0, "blue" is at position 1.

Next we change the item at position 1 to "green".

Now when we output the item at position 1, we get "green".

***
## Arrays - Deleting Array Elements

Finally, you can remove elements using unset:
```
<?php
 $array = array("red", "blue", "green");
 unset($array[2]);
?>
```

You can even delete the whole array: `unset($array);`

***
## For Loops in PHP - What's a Loop?

Programming can be tough work, and sometimes it's made tougher by having to do the same code over and over. Let's say we want to echo a list of leap years in the editor. You might think we'd have to type:
```
<?php
 echo 2004;
 echo 2008;
 echo 2012;
 // and so on...
?>
```

But there's a better way! A loop is a useful bit of code that repeats a series of instructions for you. For instance, instead of typing echo many times like we did above, we can simply use this code:
```
<?php
 for ($leap = 2004; $leap < 2050; $leap = $leap + 4) {
  echo "<p>$leap</p>;
 }
?>
```

***
## For Loops in PHP - 'For' Loop Syntax

Here's an example that just echo's the numbers 0 to 9:
```
<?php
 for ($i = 0; $i < 10; $i++) {
  echo $i;
 }
// echo's 0123456789
?>
```

A for loop starts with the for keyword. This tells PHP to get ready to loop!

Next comes a set of parentheses (). Inside the parentheses, we tell PHP three things, separated by semicolons ; : where to start the loop, where to end the loop, and what to do to get to the next iteration of the loop (for instance, count up by one).

After the part in parentheses, the part in curly braces {} tells PHP what code to run for each iteration of the loop.

So the above example says: "Start looping with $i and 0, stop the loop before $i gets to 10, count up by 1 each time, and for each iteration, echo the current value of $i.

$i++ is shorthand for $i = $i + 1;

***
## For Loops in PHP - Writing Your First 'For' Loop

Write a for loop that counts up by 10, all the way to 100. Inside the for loop, echo the current value of $i, just like in the examples above.

```
<?php
 for ($i = 10; $i < 110; $i = $i + 10) {
  echo $i;
 }
?>
```

***
## For Loops in PHP - When to Use 'For'

For loops are great for running the same code over and over, especially when you know ahead of time how many times you'll need to loop.

There are other kinds, such as while and do/while loops, that we can use when we don't know ahead of time how many times we'll need to loop.

There's also a special kind of loop called a foreach loop that we can use to update or print out every element in a list - for example, an array.

***
## For Loops in PHP - Loops + Arrays = ForEach

The foreach loop is used to iterate over each element of an object - which makes it perfect for use with arrays.

You can think of foreach as jumping from element to element in the array and running the code between {}s for each of those elements.

```
$langs = array("JavaScript", "HTML/CSS", "PHP", "Python", "Ruby");
foreach ($langs as $lang) {
 echo "<li>$lang</li>";
}
```

See how the $lang variable takes on the value of each of the elements in $langs, one by one, then echos that element to the page.

***
## For Loops in PHP - Practicing with ForEach

Let's walk through the foreach syntax step-by-step. First, here's a foreach loop that iterates over an array and prints out each element it finds:
```
<?php
 $numbers = array(1, 2, 3);
 foreach ($numbers as $item) {
  echo $item;
 }
?>
```

First, we create our array using the array() syntax.

Next, we use the foreach keyword to start the loop, followed by parentheses. This is very similar to what we've done with for loops.

Between the parentheses, we use the $numbers as $item syntax to tell PHP: For each thing in $numbers, assign that thing temporarily to the variable $item. We dont have to use the name $item - just as with for loops, we can call our temporary variable anything we want.

Finally, we put the code we want to execute between the curly braces. In this case, we just echo each element in turn.

***
## For Loops in PHP - All On Your Own!

No new code.

***
## While Loops in PHP - Looping the Loop

A loop is a structure that tells a computer to execute a set of statements multiple times. If you have a process that you want repeated hundreds of times, it pays to put it in a loop for you don't need to write hundreds of lines of code.

A for loop can allow for a set number of loop iterations. But what about a situation where (due to randomness, perhaps) you don't know how many times the loop should repeat? In that case, you can use a while loop.

A while loop will execute as long as a certain condition is true.

***
## While Loops in PHP - While Loop Syntax

The while loop uses this syntax:
```
while(condition is true) {
 // looped statements go here
}
```

Where the statements inside the curly braces { and } are executed as long as the condition is evaluated as true.

It is important when writing loops to make sure that the loop will exit at some point. This loop:
```
while (2 > 1) {
 // code
}
```

Will never exit and is an example of an infinite loop. Avoid infinite loops like the plague!

***
## While Loops in PHP - Your First While Loop

No new code.

***
## While Loops in PHP - Using Endwhile

PHP offers the following alternative syntax for while loops:
```
while(cond):
 // looped statements go here
endwhile;
```

Note the colon after the end parentheses and the semicolon after the endwhile statement.

When they are embedded in HTML, loops that use this endwhile syntax can be more readable than the equivalent syntax involving curly braces.

***
## While Loops in PHP - How Do You Do-While?

You may have noticed that a while loop checks the loop condition before each iteration of the code inside. A logical alternative is to check the condition after each iteration before looping back. A do/while loop does just that. One consequence of this difference is that the code inside a while loop can be bypassed entirely whereas the code inside a do/while loop will execute at least once.

This means that the loop condition can depend exclusively on the code within the loop's body.

***
## While Loops in PHP - Completing the Loop

This do/while loop only runs once and then exits:
```
<?php
 $i = 0;
 do {
  echo $i;
 } while ($i > 0);
?>
```

This do/while loop only runs once and then exits.

First we set $i equal to 0.

Second, the loop runs once and outputs $i, which is 0.

Then the condition while ($i > 0) is checked. Since $i is not greater than 0, the condition evaluates to false, and the do/while loop stops.

***
## While Loops in PHP - All On Your Own!

No new code.

***
## Functions, Part I - Introducing Functions

Functions are reusable pieces of code that you can use throughout an application, saving you lots of copying and pasting. 

strlen() is one of the most common String functions in PHP. You pass it a string, or variable containing a string, and it returns the number of characters in that string. An example might be:
```
<?php
 $length = strlen("Sam");
 print $length;
?>
```

***
## Functions, Part I - String Functions I

Another very common string function is substr(). This function allows you to return a substring (piece of) your string.

You pass this function the string you want to get a substring of, the character in your string to start at, and how many characters you want after your starting point. An example might be:
```
$myName = "Sam";
$partial = substr($myName, 0, 2);
print $partial; // prints "Sa"
```

Note: The second parameter (starting character) is based on a zero-indexed array (the first character in your string is number 0, not number 1).

Two other very useful string functions are strtoupper() and strtolower(), which make your entire string UPPERCASE or lowercase. Here is an example of each:
```
$myName = "Sam";
$upperCase = strtoupper($myName);
print $upperCase; // prints "SAM"

$lowerCase = strtolower($myName);
print $lowerCase; // prints "sam"
```

You can also call these functions on a string directly, like so: `print strtolower("Sam");`

***
## Functions, Part I - String Functions II

strpos() finds the position of the first occurrence of a substring in a string: `strpos("sam", "s"); // 0`

These parameters passed to strpos() are the haystack and the needle. The function tries to find the needle in the haystack.

It returns either the index of the first character, or false is the needle cannot be found:
```
if (strpos("david", "h") === false) {
 print "Sorry, no 'h' in 'david'"; // print the sorry message
}
```

***
## Functions, Part I - Math Functions I

The most common Math function you'll use is round(). This function rounds floating point numbers (numbers with decimal points in them) up or down.

You can use round() to round your number to an integer, or to round off complex floating point numbers to a specific number of decimal places. This is accomplished by passing a second, optional parameter to round(), telling it how many decimal places you want the number rounded to.

```
// round pi down from 3.141592654...
$round = round(M_PI);
print $round; // prints 3

// This time, round pi to 4 decimal places
$round_decimal = round(M_PI, 4);
print $round_decimal; // prints 3.1416
```

Note: M_PI is a PHP constant that is equal to pi.

***
## Functions, Part I - Math Functions II

A very common and useful function is rand(). This function returns a random number between two numbers. Optionally, you can provide your min and max numbers as parameters, like this:
```
// prints a number between 0 and 32767
print rand();

// prints a number between 1 and 10
print rand(1, 10);
```

A snippet of code that prints a random character from my name:
```
$name = "Sam";
$nameRandom = rand(0, (strlen($name) - 1));
$result = substr($name, $nameRandom, 1);
print $result;
```

***
## Functions, Part I - Array Functions I

Arrays are a very common thing to use in programming. In fact, array() is actually a function!

Aside from the array() function itself, array_push() is arguably the most common and useful function for manipulating arrays.

array_push() takes two arguments: an array, and an element to add to the end of that array.

Another cool array function is count(). Passing an array to count() will return the number of elements in that array.

```
$myArray = array();
array_push($myArray, "Sam");
array_push($myArray, "Katlynn");
array_push($myArray, "Murphy");
array_push($myArray, "Frank");
array_push($myArray, "Beans");
print count($myArray);
```

***
## Functions, Part I - Array Functions II

Another common thing to do with array is sort them. Handily enough, PHP has a sort() function for just such an occasion!

```
$array = array(5, 3, 7, 1);
sort($array);
print join(", ", $array); // prints "1, 3, 5, 7"
```

PHP also has the opposite function: rsort();
```
$array = array(5, 3, 7, 1);
rsort($array);
print join(":", $array); // prints "7:5:3:1"
```

Lastly, we use join(glue, array) so we can easily print out the representations of our sorted arrays. We use a comma , or colon : as the glue.

***
## Functions, Part I - Show What You Know!

Make a list of friends and faily and have a lottery. We will "spin the wheel" and randomly select one from the list, and because winning is a big deal, display the winner in ALL CAPS:
```
<?php
 $myArray = array();
 array_push($myArray, "Sam");
 array_push($myArray, "Katlynn");
 array_push($myArray, "Catherine");
 array_push($myArray, "Ed");
 array_push($myArray, "LeeAnn");
 sort($myArray);
 $myArrayCount = count($myArray);
 $nameRandom = rand(0, $myArrayCount-1);
 print strtoupper($myArray[$nameRandom]);
?>
```

***
## Functions, Part II - Function Refresher

No new code.

***
## Functions, Part II - Function Syntax

The typical structure of a function is as follows:
```
function name(parameters) {
 statement;
}
```

The keyword function indicates that the code following it will be a user-defined function.

name indicates the name of a function, which is case insensitive. The name of a function can contain numbers, letters, underscores or dashes.

The arguments, or parameters, will be the optional input a function uses to perform calculations.

And of course, the statements themselves will be the code the function executes when it is called.

***
## Functions, Part II - Your First Function

```
function displayName() {
 echo "Sam";
}
```

***
## Functions, Part II - Calling Your Function

Defining our function makes it available for us to use, but aren't using it until we call it. To call a function, simply type the name of the function followed by the parameters: `displayName();`

***
## Functions, Part II - The Return Keyword

Instead of printing something to the screen, what if you want to make it the value that the function outputs so it can be used elsewhere in your program? In PHP, the return keyword does just that. It returns to us a value that we can work with. The difference between this and echo or print is that it doesn't actually display the value.

Think of it like a calculator solving a mathematical problem that takes several steps to complete. The value from each step is computer, but we don't see the result until we get the final answer. In other words, each value is returned and the final answer is echoed on screen for us.

```
function returnName() {
 return "Sam";
}
```

***
## Functions, Part II - Parameters and Arguments

Functions wouldn't be nearly as useful if they weren't able to take in some input. This is where parameters or arguments come in. These are the variables or inputs that a function uses to perform calculations.

```
function squareValue($number) {
 echo $number * $number;
}
$n = 6;
squareValue($n); // echos 36
```

The function squareValue, above, takes one parameter, which it multiplies by itself and then echos the result. The names of the parameters themselves are used internally within the function, so they should be named something helpful.

You can also use multiple parameters as long as they are separated by commas.

```
function greetings($name) {
 echo "Greetings, " . $name . "!";
}
greetings("Sam");
```

***
## Functions, Part II - Practice Makes Perfect

```
function aboutMe($name, $age) {
 echo "Hello! My name is " . $name . " , and I am " . $age . " years old.";
}
aboutMe("Katlynn", 22);
```

***
## Objects in PHP - What's Object-Oriented Programming?

PHP is an object-oriented programming language, which means that you can create objects, which can contain variables and functions.

When talking about objects, you refer to variables belonging to these objects as properties (or attributes or fields), and functions are called methods.

These objects are essential when dealing with PHP, as almost everything is an object: for example, functions or arrays are objects, too! And this shows why we use objects: we can bundle our functions and data in one place, we can create objects easily using classes (object constructors), so we can create lots of instances (objects, which have been constructed via a class), which contain mostly the same data, except some little nuances.


***
## Objects in PHP - Objects in Real Life

How object-oriented programming is used in real life can be shown with a forum as an example:

Every forum user (object) has the same rights: they can log in and write (methods), can contain some settings (properties), but every user has a different name (another property).

Every user is created easily, as you create a new instance of a User class when you sign up. And as we've seen, there are some properties and methods that every instance has in common (such as logging in and writing), and there are some which are unique (such as each user's name).

And without object-oriented programming - OOP for short - this could not be done that easily.

Another example: below, there is a Person class, so every new Person has some properties, like $isAlive or $firstname, and a method greet().

Right now there is only one instance of the Person class: $me.

```
<?php
 class Person {
  // creating some properties (variables tied to an object)
  public $isAlive = true;
  public $firstname;
  public $lastname;
  public $age;

  // assigning the values
  public function __construct($firstname, $lastname, $age) {
   $this->firstname = $firstname;
   $this->lastname = $lastname;
   $this->age = $age;
  }

  // creating a method (function tied to an object)
  public function greet() {
   return "Hello, my name is " . $this->firstname . " " . $this->lastname . ". Nice to meet you! :-)";
  }
 }
// creating a new person called "Sam Legros", which is 23 years old
$me = new Person("Sam", "Legros", 23);

// printing out, what the greet method returns
echo $me->greet();
?>
```

***
## Objects in PHP - Building Your First Class

The basic class syntax looks like the following:
```
class Classname {

}
```

The class keyword means that you create a new class; the syntax is quite similar to the function syntax.

And you can create new instances of this class using the follow syntax: `$obj1 = new Classname();`

The new keyword means that you create a new object and ensures that your arguments are added as properties, so it initializes the constructor.

***
## Objects in PHP - Property Panic (1)

Properties are pieces of data bound to an object, and you can imagine an object as a bundle of information and actions.

```
class Fruit {
 public $count = 3;
 public $type;
}

$apple = new Fruit();
$apple->type = "apple";
print $apple->count; // 3
print $apple->type; // apple
```

In the example above, we first create a new class called Fruit.

Then we add a property, $count, and set its value to 3.

Next, we add a property, $type, but don't store anything in it yet.

After the class definition, we create new instance of Fruit and store it in $apple.

Then we set the $type property of $apple to the string "apple".

Finally, we print out the two properties of $apple.

***
## Objects in PHP - Property Panic (2)

We will code a constructor to create different objects. This constructor is also a method.

```
public function __construct($prop1, $prop2) {
 $this->prop1 = $prop1;
 $this->prop2 = $prop2;
}
```

You should remember the public keyword and the arrow notation.

You're creating a function bound to a class (a method).

The constructor method has to be called __construct().

Finally, the weird way to assign the values: $this->prop1 = $prop1 means that the value you pass in the __construct() function via the new keyword is assigned to $this, which represents the object you are dealing with, and ->prop1 is the actual property of the object.

By creating a new instance using the new keyword, you actually call this __construct() method, which constructs the object. And that's why we have to pass in some arguments when we create an instance of a class, since this is how the properties get set.

***
## Objects in PHP - A Method to the Madness

As we've seen, methods - functions bundled to objects - have the following syntax:
```
public function functionName($optionalParameter) {
 // do something
}
```

And now we know the __construct() function is a special one, which is called when a new object is created using a new keyword.

Furthermore, we've learnt we have to use the $this keyword, if we want to access some properties in a class.

So if we want a method to return a sentence containing the firstname, we would have to use $this->firstname. As you see, there is no $ when you access a property in a class.

Calling a method is similar to accessing a property, you just have to add the parentheses: `$obj1 = method1();`

```
<?php
 class Person {
  public $isAlive = true;
  public $firstname;
  public $lastname;
  public $age;
                
  public function __construct($firstname, $lastname, $age) {
   $this->firstname = $firstname;
   $this->lastname = $lastname;
   $this->age = $age;
  }
                
  public function greet() {
   return "Hello, my name is " . $this->firstname . " " . $this->lastname . ". Nice to meet you :)";
  }
 }
            
 $teacher = new Person("boring", "12345", 12345);
 $student = new Person("Sam", "Legros", 23);
            
 echo $teacher->greet();
 echo $student->greet();
?>
```

***
## Objects in PHP - Putting It All Together, Part I

No new code.

***
## Objects in PHP - Putting It All Together, Part II

```
<?php
 class Dog {
  public $numLegs = 4;
  public $name;

  public function __construct($name) {
   $this->name = $name;
  }

  public function bark() {
   return "Woof!";
  }

  public function greet() {
   return "Hello! My name is " . $this->name . ". Pleased to meet you!";
  }
 }

 $dog1 = new Dog("Barker");
 $dog2 = new Dog("Amigo");

 echo $dog1->bark();
 echo $dog2->greet();
?>
```

***
## Objects in PHP - Challenge Time

```
<?php
 class Cat {
  public $isAlive = true;
  public $numLegs = 4;

  public function __construct() {
   $this->name = $name;
  }

  public function meow() {
   return "meow meow";
  }
 }

 $myCat1 = new Cat("CodeCat");
 echo $myCat1->meow();
?>
```

***
## Object-Oriented PHP - Class and Object Refresher

Object-Oriented PHP helps code stay flexible by allowing it to be only defined once by used in many places.

```
class ClassName {

}
$className = new ClassName();
```

***
## Object-Oriented PHP - Class and Object Methods

We've covered built-in functions in PHP. We can now combine that idea with our knowledge of classes and objects: that is, there are built-in PHP functions that tell us interesting information about the classes and objects created.

There are three useful built-in methods: is_a(), which we use to find out if a particular object is an instance of a given class; property_exists(), to see if an object has a given property; and method_exists(), to see if an object has a given method.

Note that the first is the object we're checking, and the second is the class, property, or method name as a "string".

```
<?php
 class Person {
  public $isAlive = true;
          
  function __construct($name) {
   $this->name = $name;
  }
          
  public function dance() {
   return "I'm dancing!";
  }
 }
        
 $me = new Person("Shane");
 if (is_a($me, "Person")) {
  echo "I'm a person, ";
 }
 if (property_exists($me, "name")) {
  echo "I have a name, ";
 }
 if (method_exists($me, "dance")) {
  echo "and I know how to dance!";
 }
?>
```

***
## Object-Oriented PHP - Inheritance

As you've been thinking about classes and objects, you might have realized that one class might actually be a specialized type of another class. For instance, you might have a Vehicle class and a Truck class, and it would probably save you an awful lot of typing if you could somehow specify that Truck instances should automatically have many of the same properties and methods as Vehicle instances.

PHP allows us to accomplish this through a process called inheritance. Inheritance is a way for one class to take on the properties or methods of another class. You could say that one class extends the other. This is used to express an "is-a" relationship - for example, a Truck "is-a" Vehicle, so it could inherit from Vehicle, but a Motorcycle isn't a Truck, so it shouldn't inherit from Truck (though both could inherit from Vehicle).

We can cause one PHP class to inherit from another with the extends keyword.

```
<?php
 class Shape {
  public $hasSides = true
 }

 class Square extends Shape {

 }

 $square = new Square();
 if (property_exists($square, "hasSides")) {
  echo "I have sides!";
 }
?>
```

***
## Object-Oriented PHP - Overriding Parent Methods

Sometimes we want a child class (or subclass) to be able to override a property or method of its parent class (or superclass).

For instance, we might have a Shape class with a $sides property set to true, but we might want Square to override this property and set $sides to 4 (since a square always has four sides). That would look something like this:
```
class Shape {
 $sides = true;
}

class Square extends Shape {
 $sides = 4;
}
```

It's pretty easy - you just create a new property or method in the child class with the same name as the one in the parent class, and the child's version will always take precedence over the inherited version.

```
<?php
 class Vehicle {
  public function honk() {
   return "HONK HONK!";
  }
 }

 class Bicycle extends Vehicle {
  public function honk() {
   return "Beep beep!";
  }
 }
 $bicycle = new Bicycle();
 echo $bicycle->honk();
?>
```

***
## Object-Oriented PHP - The Final Word

In PHP, a parent class can prevent its methods from being overridden by its children with the final keyword.

You'd want to use the final keyword in your code to control what methods can be modified by a class' subclasses. For instance, you might want all Vehicles to have the same drive() method no matter what, so you would prefix its method definition with final, like so:
```
class Vehicle {
 final public function drive() {
   return "I'm drivin' here!";
 }
}
```

***
## Object-Oriented PHP - Class Constants and Scope Resolution

Sometimes we won't want variables to change, these are prefixed with the const keyword (short for constant).

PHP lets us set constants on a class-by-class basis! Each class has its own scope, which is the context in which its variables can be used.

```
class Immortal extends Person {
 const alive = true;
}

if (Immortal::alive) {
 echo "I live forever!";
}
```

In the example above, we use :: to access the alive constant inside the Immortal class. Now that constants do not start with $.

```
<?php
 class Person {
 }

 class Ninja extends Person {
  const stealth = "MAXIMUM";
 }

 echo Ninja::stealth;
?>
```

***
## Object-Oriented PHP - The Static Keyword

You can access a class constant without actually creating an instance of the class.

The static keyword lets you use a class' property or method without having to create an instance of that class. It works like this:
```
class Person {
 public static $isAlive = "Yep!";
 public static function greet() {
  echo "Hello there!";
 }
}

echo Person::$isAlive; // echos "Yep!"
Person::greet(); // prints "Hello there!";
```

When combined with the scope resolution operator, this lets us access class information without having to instantiate anything.

***
## Object-Oriented PHP - Putting It All Together

```
<?php
 class Person {
  public static function say() {
   echo "Here are my thoughts!";
  }
 }

 class Blogger extends Person {
  const cats = 50;
 }

 echo Blogger::cats; // echoes 50
 echo Blogger::say() // echoes "Here are my thoughts!"
?>
```

***
## Advanced Arrays - Review of Arrays

Arrays are a useful way to store multiple values, like numbers, strings, and even other arrays: `$myArray = array(1, 2, 3);`

Here we create an array of three numbers. Remember that array positions start from 0, therefore to access the third item in this array, we type: `$myArray[2];`

***
## Advanced Arrays - Associative Arrays

So far, we have been accessing the values of an array using integers. This is all well and good, but if you want to be more descriptive of your data, you can make use of something called an associative array.

An associative array makes use of (key => value) pairs. Some languages may separate arrays from associative arrays, but PHP treats both the same.

```
<?php
 $myArray = array(2012, "blue", 5);
 $myAssocArray = array("year" => 2012, "color" => "blue", "doors" => 5);
 echo $myArray[1]; // echoes blue
 echo $myAssocArray["color"]; // echoes blue
?>
```

***
## Advanced Arrays - Using Arrays as Maps

You can think of an associative array (also called a map) as being the same as a normal array, but instead of using an integer to refer to the value, you use a defined key.

***
## Advanced Arrays - Accessing Associative Arrays

When accessing the values from either type of array, the only difference is whether you use an integer, or a specified key:
```
echo $car[1]; // prints 2012
echo $assocCar["year"]; // prints 2012
```

***
## Advanced Arrays - Iterating Over Associative Arrays

Looping through an associative array is just as easy as looping through a normal array, but you obtain the value from a specified key, not an integer.

If we only need to loop through the values of an array, we can use for. Have a look at the editor to see an example of this being used.

Remember, when using a for loop, calculate the length of the array first.

```
$pizzaToppings = array("cheese" => "mozzarella", "meat" => "pepperoni", "veggie" => "olives");

$myLength = count($pizzaToppings);

echo "This is how I dress my pizza:<br />";

foreach ($pizzaToppings as $topping=>$addTopping) {
 echo $topping . ": " . $addTopping . "<br />";
}
// This is how I dress my pizza:
// cheese: mozzarella
// meat: pepperoni
// veggie: olives
```

***
## Advanced Arrays - Multidimensional Arrays

Not only can you store integers and strings in arrays, you can also store... other arrays! This is called a multidimensional array.

This is just like a normal array with comma-separated values, but you would put comma-separated arrays instead.

$deck is an array that contains 3 rows, each being a playing card. Within each row, is has the name of the card, along with the value.

To retrieve a card, we would first get the row for that card, then get the value we require (either to display the card, or calculate the player's total).

If we access $deck[2], we would get the third row (remember, arrays start from 0 in PHP!).

That will return another array containing 2 values; the first (0) which is a string that has the value "7 of Diamonds", and the second (1) which has an integer that has the value 7.

If we want the "7 of Diamonds" string, we would simply use $deck[2][0];.

```
<?php
 $deck = array(array("2 of Diamonds", 2), array("5 of Diamonds", 5), array("7 of Diamonds", 7));
 echo "You have the " . $deck[2][0] . "!";
?>
```

***
## Advanced Arrays - Putting it All Together

```
$myArray = array("boyfriend" => "Sam", "girlfriend" => "Katlynn", "dog" => "Murphy");

echo $myArray["girlfriend"] . " is the coolest person ever.";

foreach ($myArray as $individual=>$name) {
 echo $name . " is the " . $individual . " in the relationship<br />";
}
```

***
## [Back to top](https://github.com/SamLegros/developmentNotes/wiki/%5BCodecademy%5D-PHP#introduction-to-php---php-in-action)