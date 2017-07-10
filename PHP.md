## Introduction to PHP - 1

PHP is a programming language that can do all sorts of things: evaluate form data sent from a browser, build custom web content to serve the browser, talk to a database, and even send and receive cookies (little packets of data that your browser uses to remember things, like if you are logged into a website.

A lot of PHP is actually regular old HTML. The PHP code is written in the `<?php` and `?>`.

***
## Introduction to PHP - 2

You might say that you can do all this in JavaScript, which is true, but JavaScript's knowlege can be limited.

JavaScript generally runs in the browser, or client. This means it only really knows what's going on in your browser, plus whatever information it gets from the website(s) you're connecting to.

PHP runs on the same computer as the website you're visiting, which is known as the server. This means that it has access to all the information and files on that machine, which allows it to construct custom HTML pages to send to your browser, handle cookies, and run tasks or perform calculations with data from that website.

***
## Introduction to PHP - 3

PHP code can be written right into your HTML, like this:

```
<body>
 <p>
  <?php
   echo "I'm learning PHP!";
  ?>
 </p>
</body>
```

The PHP code inside the `<?php` and `?>` delimiter. Here we use the function echo to output "I'm learning PHP!". We also end the line with a semicolon.

***
## Introduction to PHP - 4

You might have noticed that our main file is now index.php instead of index.html. This is important! It tells the PHP interpreter that there's PHP code in the file to evaluate.

***
## Introduction to PHP - 5

