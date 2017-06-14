## Reverse a String

Reverse the provided string.

```
function reverseString(str) {
 var strArray = str.split('');
 var reverseArray = strArray.reverse();
 var reverseString = reverseArray.join('');
 return reverseString;
}
reverseString("hello"); // returns olleh
```

***
## Factorialize a Number

Return the factorial of the provided integer.

If the integer is represented with the letter n, a factorial is the product of all positive integers less than or equal to n. Factorials are often represented with the shorthand notation n!. For example: `5! = 1*2*3*4*5 = 120`

```
function factorialize(num) {
 if (num < 0) {
  return -1;
 } else if (num === 0) {
  return 1;
 } else {
  return (num * factorialize(num - 1));
 }
 return num;
}
factorialize(5); // returns 120
```

***
## Check for Palindromes

Return true if the given string is a palindrome. Otherwise, return false.

A palindrome is a word or sentence that's spelled the same way both forward and backward, ignoring punctuation, case, and spacing.

```
function palindrome(str) {
 var lowerStr = str.toLowerCase();
 var justCharacters = lowerStr.replace(/[^0-9a-zA-Z]/g, '');
 if (justCharacters === justCharacters.split('').reverse().join('')) {
  return true;
 } else {
  return false;
 }
}
palindrome("_eye"); // returns True
```

***
## Find the Longest Word in a String

Return the length of the longest word in the provided sentence, the response should be a number.

```
function findLongestWord(str) {
 var myArray = str.split(' ');
 var wordLength = 0;
 for (var i = 0; i < myArray.length; i++) {
  if(myArray[i].length > wordLength) {
   wordLength = myArray[i].length;
  }
 }
 return wordLength;
}
findLongestWord("The quick brown fox jumped over the lazy dog"); // returns 6 (for jumped)
```

***
## Title Case a Sentence

Return the provided string with the first letter of each word capitalized, the rest of the word should be lowercase. For the purpose of this exercise, the words like "the" and "of" should also be capitalized.

```
function titleCase(str) {
 var myArray = str.toLowerCase().split(' ');
 for (var i = 0; i < myArray.length; i++) {
  myArray[i] = myArray[i].charAt(0).toUpperCase() + myArray[i].slice(1);
 }
 return myArray.join(' ');
}
titleCase("I'm a little tea pot"); // returns I'm A Little Tea Pot
```

***
## Return Largest Numbers in Arrays

Return an array consisting of the largest number from each provided sub-array. For simplicity, the provided array will contain exactly 4 sub-arrays.

```
function largestOfFour(arr) {
 var largestNumber = [0, 0, 0, 0];
 for (var i = 0; i < arr.length; i++) {
  for (var j = 0; j < arr[i].length; j++) {
   if (arr[i][j] > largestNumber[i]) {
    largestNumber[i] = arr[i][j];
   }
  }
 }
 return largestNumber;
}
largestofFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]); // returns [27,5,39,1001]
```

***
## Confirm the Ending

Check if a string (first argument, str) ends with the given target string (second argument, target). This exercise can be solved with `.endsWith()`, but we will use the JavaScript substring methods instead.

```
function confirmEnding(str, target) {
 if (str.substr(-target.length) === target) {
  return true;
 } else {
  return false;
 }
}
confirmEnding("Bastian", "n"); // returns true
```

***
## Repeat a string repeat a string

Repeat a given string (first argument) num times (second argument). Return an empty string is num is not a positive number.

```
function repeatStringNumTimes(str, num) {
 if (num >= 0) {
  var resultString = str.repeat(num);
  return resultString;
 } else {
  return '';
 }
}
repeatStringNumTimes("abc", 3); // returns abcabcabc
```

***
## Truncate a string

Truncate a string (first argument) if it is longer than the given maximum string length (second argument). Return the truncated string with a ... ending. Note that inserting the three dots to the end will add to the string length. However, if the given maximum string length num is less than or equal to 3, then the addition of three dots does not add to the string length in determining the truncated string.

```
function truncateString(str, num) {
 if (str.length > num && num > 3) {
  return str.slice(0, (num-3)) + '...';
 } else if (str.length > num && num <= 3) {
  return str.slice(0, num) + '...';
 } else {
  return str;
 }
}
truncateString("A-tisket a-tasket A green and yellow basket", 11); // returns A-tisket...
```

***
## Chunky Monkey

Write a function that splits an array (first argument) into groups the length of size (second argument) and returns them as a two-dimensional array.

```
function chunkArrayInGroups(arr, size) {
 var temp = [];
 var result = [];
 for (var a = 0; a < arr.length; a++) {
  if (a % size !== size - 1) {
   temp.push(arr[a]);
  } else {
   temp.push(arr[a]);
   result.push(temp);
   temp = [];
  }
 }
 if (temp.length !== 0) {
  result.push(temp);
  return result;
 }
}
chunkArrayInGroups(["a", "b", "c", "d"], 2); // returns [["a", "b"], ["c", "d"]]
```

***
## Slasher Flick

Return the remaining elements of an array after chopping off n elements from the head. The head means the beginning of the array, or the zeroth index.

```
function slasher(arr, howMany) {
 arr.splice(0, howMany);
 return arr;
}
slasher([1, 2, 3], 2); // returns 3
```

***
## Mutations

Return true if the string in the first element of the array contains all of the letters of the string in the second element of the array. For example, `["hello", "Hello"]` should return true because all of the letters in the second string are present in the first, ignoring the case. The arguments `["hello", "hey"]` should return false because the string "hello" doesn't contain a "y". Lastly, `["Alien", "line"]` should return true because all of the letters in "line" are present in "Alien".

```
function mutation(arr) {
 var test = arr[1].toLowerCase();
 var target = arr[0].toLowerCase();
 for (i = 0; i < test.length; i++) {
  if (target.indexOf(test[i]) < 0) {
   return false;
  } else {
   return true;
  }
 }
}
mutation(["hello", "hey"]); // returns False
```

***
## Falsy Bouncer

Remove all falsy values from an array. False values in JavaScript are false, null, 0, "", undefined, and NaN.

```
function bouncer(arr) {
 return arr.filter(Boolean);
}
bouncer([7, "ate", "", false, 9]); // returns [7, "ate", 9]
```

***
## Seek and Destroy

You will be provided with an initial array (first argument), followed by one or more arguments. Remove all elements from the initial array that are of the same values as these arguments.

```
function destroyer(arr) {
 var args = Array.prototype.slice.call(arguments);
 for (var i = 0; i < arr.length; i++) {
  for (var j = 0; j < args.length; j++) {
   if (arr[i] === args[j]) {
    delete arr[i];
   }
  }
 }
 return arr.filter(Boolean);
}
destroyer([1, 2, 3, 1, 2, 3], 2, 3); // returns [1, 1]
```

***
## Where do I belong

Return the lowest index at which a value (second argument) should be inserted into an array (first argument) once it has been sorted. The returned value should be a number. For example, `getIndexToIns([1,2,3,4], 1.5)` should return 1 because it is greater than 1 (index 0), but less than 2 (index 1).

```
function getIndexToIns(arr, num) {
 arr.sort(function(a, b) {
  return a-b;
 });
 for (var a = 0; a < arr.length; a++) {
  if (arr[a] >= num) {
   return parseInt(a);
  }
 }
 return arr.length;
}
getIndexToIns([40, 60], 50); // returns 1
```

***
## Caesars Cipher

Also known as shift cipher, where the letters are shifted by some set amount.  A common modern use of the ROT13 cipher, where the values of the letters are shifted by 13 places. Write a function which takes a ROT13 encoded string as input and returns a decoded string. All letters will be uppercase. Do not transform any non-alphabetical characters (i.e. spaces, punctuation), but do pass them on.

```
function rot13(str) {
 return str.split('');
 .map.call(str, function(char) {
  x = char.charCodeAt(0);
  if (x < 65 || x > 90) {
   return String.fromCharCode(x);
  } else if (x < 78) {
   return String.fromCharCode(x + 13);
  }
  return String.fromCharCode(x - 13);
 }).join('');
}
rot13("SERR PBQR PNZC); // returns FREE CODE CAMP
```

***
## [Back to top](https://github.com/SamLegros/developmentnotes/wiki/%5BFree-Code-Camp%5D-Basic-Algorithm-Scripting#reverse-a-string)