## Trigger Click Events with jQuery

APIs - Application Programming Interfaces

This function runs such that all of the code inside of it executes only once our page has finished loading: `$(document).ready()`

`$("#getMessage").on("click", function() {

});`

***
## Change Text with Click Events

When a user clicks the "Get Message" button, we change the text of the element with the class message to say "Here is the message".

```
$("#getMessage").on("click", function() {
 $(".message").html("Here is the message");
});
'''

***
## 