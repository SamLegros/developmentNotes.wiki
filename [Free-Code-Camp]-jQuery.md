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
## 