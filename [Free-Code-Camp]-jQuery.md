## Learn how to Script Tags and Document Ready Work

Add a script element at the top of the HTML code. The browser will run any JavaScript inside a script element, including jQuery. The function below will run as soon as the browser has loaded the page.

```
<script>
 $(document).ready(function() {
 });
</script>
```

***
## Target HTML Elements with Selectors Using jQuery

All jQuery functions start with a $, usually referring to as a dollar sign operator, or as a bling. jQuery often selects an HTML element with a selector, then does something to that element.

Add the animate.css stylesheet to the top of your HTML: `<link rel="stylesheet" href="css/animate.css">`

Make all button elements bounce: `$("button").addClass("animated bounce");`

Link to [animate.css](https://daneden.github.io/animate.css/)

***
## Target Elements by Class Using jQuery

Just like CSS, declarations use a . before the class name. Then use jQuery's .addClass() function.

`$(".text-primary").addClass("animated Shake");`

***
## Target Elements by ID Using jQuery

`$("#target").addClass("animated fadeOut");`

***
## Delete your jQuery Functions

No new code.

***
## Target the same elements with multiple jQuery Selectors

No new code.

***
## Remove Classes from an element with jQuery

`$("#target").removeClass("btn-default")`

***
## Change the CSS of an Element Using jQuery

Using the .css() function allows you to change the CSS of an element: `$("#target").css("color", "blue")`

***
## Disable an Element Using jQuery

Using the .prop() function allows you to adjust the properties of elements: `$("button").prop("disabled", true);`

***
## Change Text Inside an Element Using jQuery

Using the .html() functions allows you to add HTML tags and text within an element. Any content previously within the element will be completely replaced with the content in the function: `$("h3").html("<em>Text</em>");`

Alternatively, jQuery also has a .text() function that only alters text without adding tags.

***
## Remove an Element Using jQuery

Using the .remove() function will remove an HTML element entirely: `$("#target").remove();`

***
## Use appendTo to Move Elements with jQuery

Using the appendTo() function allows you to select HTML elements and append them to another element: `$("#target1").appendTo("#right-well");`

***
## Clone an Element Using jQuery

Using the .clone() function makes a copy of an element. You can also string together multiple functions, this is called function chaining: `$("#target2").clone().appendTo("left-well");`

***
## Target the Parent of an Element Using jQuery

Every HTML element has a parent element from which it inherits properties. jQuery has the parent() function that allows you to access the parent of whichever element you've selected: `$("#left-well").parent().css("background-color", "blue");`

***
## Target the Children of an Element Using jQuery

Many HTML elements have children which inherit their properties from their parent HTML elements. jQuery has the children() function that allows you to access the children of whichever element you've selected: `$("#left-well").children().css("color", "blue");`

***
## Target a Specific Child of an Element Using jQuery

Using the target:nth-child(n) allows you to select the nth elements with the target class or element type: `$(".target:nth-child(3)").addClass("animated bounce");`

***
## Target Even Numbered Elements Using jQuery

Note that jQuery is zero-indexed, meaning that odd selects the second element, fourth, and so on: `$(".target:odd").addClass("animated shake");`

***
## Use jQuery to Modify the Entire Page

jQuery can target the body element: `$("body").addClass("animated fadeOut");`

***
## [Back to top](https://github.com/SamLegros/developmentnotes/wiki/%5BFree-Code-Camp%5D-jQuery#learn-how-to-script-tags-and-document-ready-work)