## Trigger Click Events with jQuery

APIs - Application Programming Interfaces

This function runs such that all of the code inside of it executes only once our page has finished loading: `$(document).ready()`

```
$("#getMessage").on("click", function() {

});
```

***
## Change Text with Click Events

When a user clicks the "Get Message" button, we change the text of the element with the class message to say "Here is the message".

```
$("#getMessage").on("click", function() {
 $(".message").html("Here is the message");
});
```

***
## Get JSON with the jQuery getJSON Method

JSON - JavaScript Object Notation.

JSON is the same as creating a JavaScript object. These properties and their values are often referred to as "key-value pairs".

```
$.getJSON("/json/url.json", function(json) {
 $(".message").html(JSON.stringify(json));
});
```

***
## Convert JSON Data to HTML

We can use the .forEach method to loop through our data and modify our HTML elements.

```
var html = "";
json.forEach(function(val) {
 var keys = Object.keys(val);
 html += "<div class = 'dog'>";
 keys.forEach(function(key) {
  html += "<strong>" + key + "</strong>: " + val[key] + "<br>";
 });
 html += "</div><br>";
});
```

***
## Render Images from Data Sources

JSON arrays can contain imageLinks keys with values that are the URL of an image: `html += "<img src= '" + val.imageLink + "' " + "alt='" + val.altText + "'>";`

***
## Prefilter JSON

Example of filtering out the value whose "id" key has a value of 1.

```
json = json.filter(function(val) {
 return (val.id !== 1);
});
```

***
## Get Geolocation Data

Every browser has a built in navigator that can give us this information.

```
if (navigator.geolocation) {
 nagivator.geolocation.getCurrentPosition(function(position) {
  $("#data").html("latitude: " + position.coords.latitude + "<br>longitude: " + position.coords.longitude);
 });
}
```

***
## [Back to top](https://github.com/SamLegros/developmentnotes/wiki/%5BFree-Code-Camp%5D-JSON-APIs-and-Ajax#trigger-click-events-with-jquery)

***
## Test

`<div>Hi</div>`

```
var myfunction() {
 hi;
}
```