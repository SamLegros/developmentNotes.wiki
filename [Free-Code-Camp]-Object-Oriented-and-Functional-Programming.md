## Declare JavaScript Objects as Variables

```
var car = {
 "wheels": 4,
 "engines": 1,
 "seats": 5
};
```

***
## Construct JavaScript Objects with Functions

A constructor function is given a capitalized name to make it clear that is it a constructor. In a constructor, the this variable refers to the new object being created by the constructor.

```
var Car = function() {
 this.wheels = 4;
 this.engines = 1;
 this.seats = 5;
};
```

***
## Make Instances of Objects with a Constructor Function

To use a constructor function we call it with the new keyword in front of it: `var myCar = new Car();`

Once the myCar instance is created it can be used like another other object and can have its properties access and modified the same way you would usually: `myCar.turboType = "twin";`

***
## Make Unique Objects by Passing Parameters to our Constructor

```
var Car = function(wheels, seats, engines) {
 this.wheels = wheels;
 this.seats = seats;
 this.engines = engines;
};
var myCar = new Car(4, 7, 1); // Creates a Car object with wheels: 4; seats: 7; engines: 1;
```

***
## Make Object Properties Private

We can create private properties and private methods that can't be accessible from outside the object. To do this, we create the variable inside the constructor using the car keyword, instead of creating it as a property of this.

```
var Car = function() {
 var speed = 10;
 this.accelerate = function(change) { // These functions are public because of the this. method
  speed += change;
 };
 this.decelerate = function() {
  speed -= 5;
 };
 this.getSpeed = function() {
  return speed;
 };
};
```

***
## Iterate over Arrays with map

The map method will iterate through every element of the array, creating a new array with values that have been modified by the callback function, and return in. It does not modify the original array.

```
var oldArray = [1,2,3];
var timesFour = oldArray.map(function(val) {
 return val*4;
});
console.log(timesFour); // returns [4,8,12]
console.log(oldArray); // returns [1,2,3]
```

***
## Condense arrays with reduce

The array method reduce is used to iterate through an array and condense it into one value. To use reduce you pass in a callback whose arguments are an accumulator (in this case, previousVal) and the current value (currentVal).

```
var singleVal = array.reduce(function(previousVal, currentVal) {
 return previousVal - currentVal;
}, 0);
```

```
var array = [4,5,6,7,8];
var singleVal = 0;
singleVal = array.reduce(function(array, singleVal) {
 return array + singleVal
}); // This reduce sums all the values in array, returning 30
```

***
## Filter Arrays with filter

The filter method is used to iterate through an array and filter our elements where a given condition is not true. Filter is passed a callback function which takes the current value as an argument. Any array element for which the callback returns true will be kept and elements that return false will be filtered out. The follow code is an example of using filter to remove array elements that are equal to five.

```
array = array.filter(function(val) {
 return val !== 5;
});
```

***
## Sort arrays with sort

You can use the method sort to easily sort the values in an array alphabetically or numerically. Sort alters the array, unlike previous methods. Sort can be passed a compare function as a callback. This array sorts from largest to smallest.

```
var array = [1,12,21,2];
array.sort(function(a, b) {
 return b - a;
});
```

***
## Reverse Arrays with reverse

```
var myArray = [1,2,3];
myArray.reverse(); // returns [3,2,1]
```

***
## Concatenate Arrays with concat

Concat can be used to merge the contents of two arrays into one. Concat takes an array as an argument and returns a new array with the elements of this array concatenated onto the end. Here is an example of concat being used to concatenate otherArray onto the end of oldArray: `newArray = oldArray.concat(otherArray);`

***
## Split Strings with split

Split uses the argument you pass in as a delimiter to determine which points the string should be split at. Here is an example of split being used to split a string at every s character: `var array = string.split('s');`

***
## Join Strings with join

The follow is an example of using join to join all of the elements of an array into a string with all the elements separated by the word and.

```
var veggies = ["Celery", "Radish", "Carrot", "Potato"];
var salad = veggies.join(" and ");
console.log(salad); // "Celery and Radish and Carrot and Potato"
```

***
## [Back to top](https://github.com/SamLegros/developmentnotes/wiki/%5BFree-Code-Camp%5D-Object-Oriented-and-Functional-Programming#declare-javascript-objects-as-variables)