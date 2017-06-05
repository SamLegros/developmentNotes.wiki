## Say Hello to HTML Elements

Opening tag: `<h1>`.

Closing tag: `</h1>`.

***
## Headline with the h2 Element

`h1` are used for main headings.

`h2` are used for sub headings.

There are also `h3`, `h4`, `h5`, `h6` headings.

***
## Inform with the Paragraph Element

`p` elements are used for normal-sized paragraph text.

`<p>I'm a p tag!</p>`

***
## Uncomment HTML

You can start a comment with `<!--` and and a comment with `-->`.

***
## Comment out HTML

No new code.

***
## Fill in the Blank with Placeholder Text

Use 'lorem ipsum Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.' as placeholder text.

***
## Delete HTML Elements

No new code.

***
## Change the Color of Text

Set text color to blue: `<h2 style="color: blue">text</h2>`

***
## Use CSS Selectors to Style Elements

Put the styling at the top of your code:
```
<style>
 h2 {
  color: blue;
 }
</style>
```

Or use inline style: `<h2 style="color:red">Text</h2>`

***
## Use a CSS Class to Style an Element

Classes begin with a `.`

```
<style>
 .blue-text {
  color: blue;
 }
</style>
```

Or use inline style: `<h2 style="blue-text">Text </h2>`

***
## Style Multiple Elements with a CSS Class

No new code.

***
## Change the Font Size of an Element

```
h1 {
 font-size: 30px;
}
```

***
## Set the Font Family of an Element

```
h2 {
 font-family: Sans-serif;
}
```

***
## Import a Google Font

<a href="https://fonts.google.com" target="_blank">Google Fonts</a>

Place the font link above you code: `<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`

***
## Specify How Fonts Should Degrade

```
p {
 font-family: Helvetica, Sans-Serif;
}
```

***
## Add Images to your Website

All img elements must have an alt attribute. The text inside an alt attribute is used for screen readers to improve accessibility and is displayed if the image fails to load. In most cases, img elements are self-closing.

`<img src="https://www.example.com/image.jpg" alt="Happy face">`

***
## Size your Images

```
<style>
 .larger-image {
  width: 500px;
 }
</style>
```

***
## Add Borders Around your Elements

```
<style>
 .thin-red-border {
  border-color: red;
  border-width: 5px;
  border-style: solid;
 }
</style>
```

You can apply multiple classes to an element by separating each class with a space:
`img class="class1 class2">`

***
## Add Rounded Corners with a Border Radius

```
.rounded-border {
 border-radius: 10px;
}
```

***
## Make Circular Images with a Border Radius

```
.circular-image {
 border-radius: 50%;
}
```

***
## Link to External Pages with Anchor Elements

a elements are known as anchors.

```
<p> Some text
 <a href="www.example.com">
  with a link in it
 </a>
 for you to click.
</p>
```

***
## Nest an Anchor Element within a Paragraph

Nesting just means putting one element inside of another element.

***
## Make Dead Links using the Hash Symbol

Replace the value of your a element's href with the attribute #, also known as the hash symbol, to turn it into a dead link: `<a href="#">`.

***
## Turn an Image into a Link

Place the image element within the anchor element: `<a href="#"><img src="www.example.com/you-image.jpg" alt="Smiley face"></a>`

***
## Created a Bulleted Unordered List

```
<ul>
 <li>Milk</li>
 <li>Cheese</li>
</ul>
```

***
## Create an Ordered List

Also known as a numbered-style list.

```
<ol>
 <li>Red</li>
 <li>Green</li>
</ol>
```

***
## Create a Text Field

Input elements are self closing: `<input type="text>"`

***
## Add Placeholder Text to a Text Field

Your placeholder text is what appears in your text input before your user has input anything: `<input type="text" placeholder="Sample text">`

***
## Create a Form Element

`<form action="/url-to-submit-data><form>`

***
## Add a Submit Button to a Form

`<button type="submit">Submit Button</button>`

***
## Use HTML5 to Require a Field

Note: This field doesn't work in Safari: `<input type="text" required>`

***
## Create a Set of Radio Buttons

Radio buttons are a type of input. Each radio button should be nested in its own label element. All related radio buttons should have the same name attribute.

`<label><input type="radio" name="Sample Name">Text</label>`

***
## Create a Set of Checkboxes

Checkboxes are a type of input. Each checkbox should be nested in its own label element. All related checkboxes should have the same name attribute.

`<label><input type="checkbox" name="Sample Name">Text</label>`

***
## Check Radio Buttons and Checkboxes by Default

Set a checkbox or radio button to be checked by default: `input type="radio" name="test-name" checked>`

***
## Nest Many Elements within a Single Div Element

The div element is a general purpose container for other elements: `<div></div>`

***
## Give a Background Color to a Div Element

```
.green-background {
 background-color: green;
}
```

***
## Set the ID of an Element

`<h2 id="example">Text</h2>`

***
## Use an ID Attribute to Style an Element

```
#sampleId {
 background-color: green;
}
```

Note that in your style element, you reference classes with ., and you reference ids with #.

***
## Adjusting the Padding of an Element

An element's padding controls the amount of space between the element and its border (think inside the element).

```
.box {
 padding: 20px;
}
```

***
## Adjust the Margin of an Element

An element's margin controls the amount of space between an element's border and surrounding elements (think outside the element).

```
.box {
 margin: 20px;
}
```

***
# Add Negative Margin to an Element

If you set an element's margin to a negative value, the element will grow larger.

```
.box {
 margin: -20px;
}
```

***
## Add Different Padding to Each Side of an Element

CSS allows you to control the padding of an element on all four sides with padding-top, padding-right, padding-bottom, and padding-left.

```
.box {
 padding-top: 10px;
 padding-right: 20px;
 padding-bottom: 10px;
 padding-left: 20px;
}
```

***
## Add Different Margins to Each Side of an Element

CSS allows you to control the margin of an element on all four sides with margin-top, margin-right, margin-bottom, and margin-left.

```
.box {
 margin-top: 10px;
 margin-right: 20px;
 margin-bottom: 10px;
 margin-left: 20px;
}
```

***
## Use Clockwise Notation to Specify the Padding of an Element

These four values work like a clock: top, right, bottom, left: `padding: 10px 20px 10px 20px;`

***
## Use Clockwise Notation to Specify the Margin of an Element

These four values work like a clock: top, right, bottom, left: `margin: 10px 20px 10px 20px;`

***
## Style the HTML Body Element

Every HTML page has a body element.

```
body {
 background-color: black;
}
```

***
## Inherit Styles from the Body Element

You can style your body element just like any other HTML element.

```
body {
 background-color: black;
 color: green;
 font-family: Monospace;
}
```

***
## Prioritize One Style Over Another

No new code.

***
## Override Styles in Subsequent CSS

Element classes will override the body element's CSS.

***
## Override Class Declarations by Styling ID Attributes

Browsers read CSS from top to bottom. That means in the event of a conflict, the browser will use whichever CSS declaration comes last. ids will always override classes.

***
## Override Class Declarations with Inline Styles

Inline styles will override both classes and ids.

***
## Override All Other Styles by using Important

`<h2 style="color: red !important>Text</h2>"`

***
## Use Hex Code for Specific Colors

Hexadecimals are base 16 numbers, using symbols 0-9 to represent values 0-9, and uses A, B, C, D, E, F to represent values 10-15.

***
## Use Hex Code to Mix Colors

Hex codes use 6 hexadecimal digits to represent colors, 2 for red (R), green (G), and blue (B). 0 represents the complete absence of color, and F represents the maximum possible brightness.

```
body {
 background-color: #FF0000;
}
```

***
## Use Abbreviated Hex Code

#FF0000 can be compressed to F00, one digit for each R, G, and B.

***
## Use RGB values to Color Elements

With RGB, you specify the brightness of each color with a number between 0 and 255.

```
body {
 background-color: rgb(0, 0, 0);
}
```

***
## Use RGB to Mix Colors

No new code.

***
## <p style="text-align: center"><a href="https://github.com/SamLegros/developmentnotes/wiki/%5BFree-Code-Camp%5D-HTML5-and-CSS#say-hello-to-html-elements">Back to top</a></p>