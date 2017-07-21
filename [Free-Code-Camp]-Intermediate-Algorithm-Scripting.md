## Sum All Numbers in a Range

We'll pass you an array of two numbers. Return the sum of those two numbers and all numbers between them. The lowest number will not always come first.

```
function sumAll(arr) {
 var myMax = Math.max(arr[0], arr[1]);
 var myMin = Math.min(arr[0], arr[1]);
 var myTemp = 0;
 for (var i = myMin; i <= myMax; i++) {
  myTemp += i;
 }
 return (myTemp);
}

sumAll([1, 4]); // returns 10
```

***
## Diff Two Arrays

Compare two arrays and return a new array with any items only found in one of the two given arrays, but not both. In other words, return the symmetric difference of the two arrays.

```
function diffArray(arr1, arr2) {
 var newArr = [];

 function verifyFirst(first, second) {
  for (var i = 0; 0 < first.length; i++) {
   if (second.indexOf(first[i]) === -1) {
    newArr.push(first[i]);
   }
  }
 }
 verifyFirst(arr1, arr2);
 verifyFirst(arr2, arr1);
 return newArr;
}
```

***
## Roman Numeral Converter

Convert the given number into a roman numeral. All roman numerals answers should be provided in upper-case.

```
function convertToRoman(num) {
 var decimalValues = [1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1];
 var romanNumerals = ['M', 'CM', 'D', 'CD', 'C', 'XC', 'L', 'XL', 'X', 'IX', 'V', 'IV', 'I'];
 var converted = '';

 for (var i = 0; i < decimalValues.length; i++) {
  while (decimalValues[i] <= num) {
   converted += romanNumerals[i];
   num -= decimalValues[i];
  }
 }
 return converted;
}
convertToRoman(83); // returns LXXXIII
```

***
## Wherefore art thou

Make a function that looks through an array of objects (first argument) and returns an array of all objects that have matching property and value pairs (second argument). Each property and value pair of the source object has to be present in the object from the collection if it is to be included in the returned array.

```
function whatIsInAName(collection, source) {
 var srcKeys = Object.keys(source);
 return collection.filter(function(obj) {
  for (var i = 0; i < srcKeys.length; i++) {
   if(!obj.hasOwnProperty(srcKeys[i]) || obj[srcKeys[i]] !== source[srcKeys[i]]) {
    return false;
   }
  }
  return true;
 }
}
whatIsInAName([{ first: "Romeo", last: "Montague" }, { first: "Mercutio", last: null }, { first: "Tybalt", last: "Capulet" }], { last: "Capulet" }); // returns [{ first: "Tybalt", last: "Capulet" }]
```

***
## Search and Replace

Perform a search and replace on the sentence using the arguments provided and return the new sentence.

First argument is the sentence to perform the search and replace on. Second argument is the word that you will be replacing (before). Third argument is what you will be replacing the second argument with (after).

Note: Preserve the case of the original word when you are replacing it. For example if you mean to replace the word "Book" with the word "dog", it should be replaced as "Dog".

```
function myReplace(str, before, after) {
 var index = str.indexOf(before);
 if (str[index] === str[index].toUpperCase()) {
  after = after.charAt(0).toUpperCase() + after.slice(1);
 }
 str = str.replace(before, after);
 return str;
}
myReplace("A quick brown fox jumped over the lazy dog", "jumped", "leaped"); // jumped is replaced with leaped
```

***
## Pig Latin

Translate the provided string to pig latin. Pig latin takes the first consonant (or consonant cluster) of an English word, moves it to the end of the word and suffixes an "ay". If a word begins with a vowel you just add "way" to the end.

```
function translatePigLatin(str) {
 var pigLatin = "";
 var regex = /[aeiou]/gi;
 if (str[0].match(regex)) {
  pigLatin = str + "way";
 } else {
  var vowelIndice = str.indexOf(str.match(regex)[0]);
  pigLatin = str.substr(vowelIndice) + str.substr(0, vowelIndice) + "ay";
 }
 return pigLatin;
}
```

**
## DNA Pairing

The DNA strand is missing the pairing element. Take each character, get its pair, and return the results as a 2D array.

Base pairs are a pair of AT and CG. Match the missing element to the provided character. Return the provided character as the first element in each array.

For example, for the input GCG, return: `[["G", "C"], ["C","G"],["G", "C"]]`

The character and its pair are paired up in an array, and all the arrays are grouped into one encapsulating array.

```
function pairElements(str) {
 var paired = [];

 var search = function(char) {
  switch (char) {
   case 'A':
    paired.push(['A', 'T']);
    break;
   case 'T':
    paired.push(['T', 'A']);
    break;
   case 'C':
    paired.push(['C', 'G']);
    break;
   case 'G':
    paired.push(['G', 'C']);
    break;
  } 
 };
 for (var i = 0; i < str.length; i++) {
  search(str[i]);
 }
 return paired;
}
```

***
## Missing Letters

Find the missing letter in the passed letter range and return it. If all letters are present in the range, return undefined.

```
function fearNotLetter(str) {
 for (var i = 0; i < str.length; i++) {
  var code = str.charCodeAt(i);
  if (code !== str.charCodeAt(0) + i) {
   return String.fromCharCode(code - 1);
  }
 }
 return undefined;
}
fearNotLetter("abce"); // returns d
```

***
## Boo Who

Check if a value is classified as a boolean primitive. Return true or false. Boolean primitives are true and false.

```
function booWho(bool) {
 return typeof bool === "boolean";
}
booWhoo(false); // returns true
// booWho(true), booWho(false) both return true
// booWho([1,2,3]),booWho([].slice), booWho({"a": 1}), booWho(1), booWho(NaN), booWho("a"), booWho("true"), booWho("false") all return false
```

***
## Sorted Union

Write a function that takes two or more arrays and returns a new array of unique values in the order of the original provided arrays.

In other words, all values present from all arrays should be included in their original order, but with no duplicates in the final array.

The unique numbers should be sorted by their original order, but the final array should not be sorted in numerical order.

```
function uniteUnique(arr) {
 var finalArray = [];

 for (var i = 0; i < arguments.length; i++) {
  var arrayArguments = arguments[i];
  for (var j = 0; j < arguments.length; j++) {
   var indexValue = arrayArguments[j];
    if (finalArray.indexOf(indexValue) < 0) {
    finalArray.push(indexValue);
   }
  }
 }
 return finalArray;
}
uniteUnique([1, 3, 2], [5, 2, 1, 4], [2, 1]); // returns [1, 3, 2, 5, 4]
```

***
## Convert HTML Entities

Convert the characters &, <, >, " (double quote), and ' (apostrophe), in a string to their corresponding HTML entities.

```
function convertHTML(str) {
 var temp = str.split("");
  
 for (var i = 0; i < temp.length; i++) {
   switch (temp[i]) {
     case "<":
       temp[i] = "&lt;";
       break;
     case "&": 
       temp[i] = "&amp;";
       break;
     case ">": 
       temp[i] = "&gt;";
       break;
     case '"': 
       temp[i] = "&quot;";
       break;
     case "'": 
       temp[i] = "&apos;";
       break;
   }
 }
 temp = temp.join("");
 return temp;
}
```

***
## Spinal Tap Case

Convert a string to spinal case. Spinal case is all-lowercase-words-joined-by-dashes.

```
function spinalCase(str) {
 var regex = /\s+|_+/g;
 str = str.replace(/([a-z])([A-Z])/g, "$1 $2");
 return str.replace(regex, "-").toLowerCase();
}
```

***
## Sum All Odd Fibonacci Numbers

Given a positive integer num, return the sum of all odd Fibonacci numbers that are less than or equal to the num.

The first two numbers in the Fibonacci sequence are 1 and 1. Every additional number in the sequence is the sum of the two previous numbers. The first six numbers of the Fibonacci sequence are 1, 1, 2, 3, 5 and 8.

For example, sumFibs(10) should return 10 because all odd Fibonacci numbers less than 10 are 1, 1, 3 and 5.

```
function sumFibs(num) {
 var prevNumber = 0;
 var currNumber = 1;
 var result = 0;
 while (currNumber <= num) {
   if (currNumber % 2 !== 0) {
     result += currNumber;
   }
   currNumber += prevNumber;
   prevNumber = currNumber - prevNumber;
 }
 return result;
}
```

***
## Sum All Primes

Sum all the prime numbers up to and including the provided number.

A prime number is defined as a number greater than one and having only two divisors, one and itself. For example, 2 is a prime number because it's only divisible by one and two.

The provided number may not be prime.

```
function sumPrimes(num) {
 var res = 0;
 
 function getPrimes(max) {
   var sieve = [];
   var i;
   var j;
   var primes = [];
   for (i = 2; i <= max; ++i) {
     if (!sieve[i]) {
       primes.push(i);
       for (j = i << 1; j <= max; j += i) {
         sieve[j] = true;
       }
     }
   }
   return primes;
 }
 var primes = getPrimes(num);
 for (var p = 0; p < primes.length; p++) {
   res += primes[p];
 }
 return res;
}
```

***
## Smallest Common Multiple

Find the smallest common multiple of the provided parameters that can be evenly divided by both, as well as by all sequential numbers in the range between these parameters.

The range will be an array of two numbers that will not necessarily be in numerical order.

Example, for 1 and 3 - find the smallest common multiple of both 1 and 3 that is evenly divisible by all numbers between 1 and 3.

```
function smallestCommons(arr) {
var range = [];
 for (var i = Math.max(arr[0], arr[1]); i >= Math.min(arr[0], arr[1]); i--) {
   range.push(i);
 }
 
 var lcm = range[0];
 for (i = 1; i < range.length; i++) {
   var GCD = gcd(lcm, range[i]);
   lcm = (lcm * range[i]) / GCD;
 }
 return lcm;

 function gcd(x, y) {
   if (y === 0) {
     return x;
   } else {
     
     return gcd(y, x%y);
   }
 }
}
```

***
## Finders Keepers

Create a function that looks through an array (first argument) and returns the first element in the array that passes a truth test (second argument).

```
function findElement(arr, func) {
 var num;
 
 for (var i = 0; i < arr.length; i++) {
   if (func(arr[i])) {
     num = arr[i];
     return num;
   }
 }
 return num;
}

findElement([1, 2, 3, 4], function(num){
 return num % 2 === 0;
}); // returns 8
```

***
## Drop It

Drop the elements of an array (first argument), starting from the front, until the predicate (second argument) returns true.

The second argument, func, is a function you'll use to test the first elements of the array to decide if you should drop it or not.

Return the rest of the array, otherwise return an empty array.

```
function dropElements(arr, func) {
 var times = arr.length;
 
 for (var i = 0; i < times; i++) {
   if (func(arr[0])) {
     break;
   } else {
     arr.shift();
   }
 }
 return arr;
}

dropElements([1, 2, 3], function(n) {
 return n < 3;
});
```

***
## Streamroller

Flatten a nested array. You must account for varying levels of nesting.

```
function steamrollArray(arr) {
 var flattenedArray = [];
 var flatten = function(arg) {
   if (!Array.isArray(arg)) {
   flattenedArray.push(arg);
  } else {
   for (var a in arg) {
    flatten(arg[a]);
   }
  }
 }
 arr.forEach(flatten);
 return flattenedArray;
}
```

***
## Binary Agents

Return an English translated sentence of the passed binary string. The binary string will be space separated.

```
function binaryAgent(str) {
 oneString = str.split(' ');
 twoString = [];

for (i = 0; i < oneString.length; i++) {
  twoString.push(String.fromCharCode(parseInt(oneString[i], 2)));
 }
 return twoString.join('');
}

binaryAgent("01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111"); // returns "Aren't bonfires fun!?"
```

***
## Everything Be True

Check is the predicate (second argument) is truthy on all elements of a collection (first argument).

Remember, you can access object properties through either dot notation or [] notation.

```
function truthCheck(collection, pre) {
 var myCounter = 0;

 for (var i in collection) {
  if (collection[i].hasOwnProperty(pre) && Boolean(collection[i][pre])) {
   myCounter++;
  }
 }
 return myCounter == collection.length;
}
```

***
## Arguments Optional

Create a function that sums two arguments together. If only one argument is provided, then return a function that expects one argument and returns the sum.

For example, addTogether(2, 3) should return 5, and addTogether(2) should return a function.

Calling this returned function with a single argument will then return the sum: `var sumTwoAnd = addTogether(2);`

`sumTwoAnd(3);` returns 5.

If either argument isn't a valid number, return undefined.

```
function addTogether() {
  var checkNum = function(num) {
    if (typeof num !== 'number') {
      return undefined;
    } else
      return num;
  };
  if (arguments.length > 1) {
    var a = checkNum(arguments[0]);
    var b = checkNum(arguments[1]);
    if (a === undefined || b === undefined) {
      return undefined;
    } else {
      return a + b;
    }
  } else {
    var c = arguments[0];
    if (checkNum(c)) {
      return function(arg2) {
        if (c === undefined || checkNum(arg2) === undefined) {
          return undefined;
        } else {
          return c + arg2;
        }
      };
    }
  }
}
```

***
## <a href="https://github.com/SamLegros/developmentNotes/wiki/%5BFree-Code-Camp%5D-Intermediate-Algorithm-Scripting#sum-all-numbers-in-a-range">Back to top</a>