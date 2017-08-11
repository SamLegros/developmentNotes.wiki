## PHP 5 Home

PHP is a server scripting language, and a powerful tool for making dynamic and interactive Web pages.

PHP is a widely-used, free, and efficient alternative to competitors such as Microsoft's ASP.

### Easy Learning with "Show PHP"

Our "Show PHP" tool makes it easy to learn PHP, it shows both the PHP source code and the HTML output of the code.
```
<!DOCTYPE html>
<html>
 <body>
  <?php
  echo "my first PHP script!";
  ?>
 </body>
</html>
```

### PHP References

You can find all the w3schools PHP functions [here](https://www.w3schools.com/php/default.asp).

***
## PHP 5 Introduction

PHP scripts are executed on the server.

### What You Should Already Know

Before you continue you should have a basic understanding of the following:
- HTML
- CSS
- JavaScript

### What is PHP?
- PHP is an acronym for "PHP: Hypertext Preprocessor"
- PHP is a widely-used, open source scripting language
- PHP scripts are executed on the server
- PHP is free to download and use

PHP is an amazing and popular language!
- It is powerful enough to be at the core of the biggest blogging system on the web (WordPress)!
- It is deep enough to run the largest social network (Facebook)!
- It is also easy enough to be a beginner's first server side language!

### What is a PHP File?
- PHP files can contain text, HTML, CSS, JavaScript, and PHP code
- PHP code are executed on the server, and the result is returned to the browser as plain HTML
- PHP files have extension ".php"

### What Can PHP Do?
- PHP can generate dynamic page content
- PHP can create, open, read, write, delete, and close files on the server
- PHP can collect form data
- PHP can send and receive cookies
- PHP can add, delete, modify data in your database
- PHP can be used to control user-access
- PHP can encrypt data

With PHP you are not limited to output HTML. You can output images, PDF files, and even Flash movies. You can also output any text, such as XHTML or XML.

### Why PHP?
- PHP runs on various platforms (Windows, Linux, Unix, Mac OS X, etc.)
- PHP is compatible with almost all servers used today (Apache, IIS, etc.)
- PHP supports a wide range of databases
- PHP is free. Download it from the official PHP resource [here](www.php.net)
- PHP is easy to learn and runs efficiently on the server side

***
## PHP 5 Installation

### What Do I Need?

To start using PHP, you can:
- Find a web host with PHP and MySQL support
- Install a web server on your own PC, and then install PHP and MySQL

### Use a Web Host with PHP Support

If your server has activated support for PHP you don't need to do anything.

Just create some .php files, place them in your web directory, and the server will automatically parse them for you.

You don't need to compile anything or install any extra tools.

Because PHP is free, most web hosts offer PHP support.

### Set up PHP on Your Own PC

However, if your server does not support PHP, you must:
- Install a web server
- Install PHP
- Install a database, such as MySQL

The official PHP [website](http://php.net/manual/en/install.php) has installation instructions for PHP.

***
## PHP 5 Syntax

A PHP script is executed on the server, and the plain HTML result is sent back to the browser.

### Basic PHP Syntax

A PHP script can be placed anywhere in the document.

A PHP script starts with `<?php` and ends with `?>`:
```
<?php
// PHP code goes here
?>
```

The default file extension for PHP files is ".php".

A PHP file normally contains HTML tags, and some PHP scripting code.

Below, we have an example of a simple PHP file, with a PHP script that uses a built-in PHP function 'echo' to output the text "Hello World!" on a web page:
```
<!DOCTYPE html>
<html>
 <body>
  <?php
  echo "Hello World!";
  ?>
 </body>
</html>
```

Note: PHP statements end with a semicolon (;).

### Comments in PHP
https://www.w3schools.com/php/php_syntax.asp