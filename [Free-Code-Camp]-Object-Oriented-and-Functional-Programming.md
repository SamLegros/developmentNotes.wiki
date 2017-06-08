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
## 