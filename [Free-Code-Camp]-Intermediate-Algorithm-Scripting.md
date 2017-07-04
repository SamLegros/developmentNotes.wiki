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
## 