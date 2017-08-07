## Hello World

Write out a program that prints the text "HELLO WORLD" to the console (stdout).

To make a Node.js program, create a new file with a .js extension and start writing JavaScript! Execute your program by running it with the node command. e.g.: `$ node program.js`

You can write to the console in the same way as in the browser: `console.log("text")`

***
## Baby Steps

Write a program that accepts one or more numbers as command-line arguments and prints the sum of those numbers to the console (stdout).

You can access command-line arguments via the global process object. The process object has an argv property which is an array containing the complete command-line. i.e. process.argv.

To get started, write a program that simply contains: `console.log(process.argv)`

Run it with node program.js and some numbers as arguments. e.g: `$ node program.js 1 2 3`

In which case the output would be an array looking something like: `[ 'node', '/path/to/your/program.js', '1', '2', '3' ]`

You'll need to think about how to loop through the number arguments so you can output just their sum. The first element of the process.argv array is always 'node', and the second element is always the path to your program.js file, so you need to start at the 3rd element (index 2), adding each item to the total until you reach the end of the array.

Also be aware that all elements of process.argv are strings and you may need to coerce them into numbers. You can do this by prefixing the property with + or passing it to Number(). e.g. +process.argv[2] or Number(process.argv[2]).

My solution:
```
var myArray = process.argv;
var newArray = [];

for (var i = 2; i < myArray.length; i++) {
    newArray.push(Number(myArray[i]));
}

var sum = newArray.reduce(add, 0);

function add(a, b) {
    return a + b;
}

console.log(sum);
```

Their solution:
```
var result = 0
    
    for (var i = 2; i < process.argv.length; i++) {
      result += Number(process.argv[i])
    }
    
    console.log(result)
```

***
## My First I/0!

