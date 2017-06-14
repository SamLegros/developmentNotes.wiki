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