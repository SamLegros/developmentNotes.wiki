## Node.js Home

### Learning by Examples

```
var http = require('http');

http.createServer(function (req, res) {
 res.writeHead(200, {'Content-Type': 'text/plain'});
 res.end('Hello World!');
}).listen(8080);
```

### Examples Running in the Command Line Interface

In this tutorial there will be some examples that are better explained by displaying the result in the command line interface.

When this happens, The "Show Node.js" tool will show the result in a black screen on the right:
```
console.log('This example is different!');
console.log('The result is displayed in the Command Line Interface');
```

### Node.js Reference

Node.js has a set of built-in [modules](https://www.w3schools.com/nodejs/ref_modules.asp).

### Download Node.js

Download Node.js from the official Node.js [website](https://nodejs.org)

***
## Node.js Intro

### What is Node.js?
- Is an open source server framework
- Is free
- Runs on various platforms (Windows, Linux, Unix, Mac OS X, etc.)
- Uses JavaScript on the server

### Why Node.js?

Node.js uses asynchronous programming!

A common task for a web server can be to open a file on the server and return the content to the client.

Here is how PHP or ASP handles a file request:
1) Sends the task to the computer's file system
2) Waits while the file system opens and reads the file
3) Returns the content to the client
4) Ready to handle the next request

Here is how Node.js handles a file request:
1) Sends the task to the computer's file system
2) Ready to handle the nest request
3) When the file system has opened and read the file, the server returns the content to the client

Node.js eliminated the waiting, and simple continues with the next request.

Node.js runs single-threaded, non-blocking, asynchronous programming, which is very memory efficient.

### What can Node.js do?
- Generate dynamic page content
- Create, open, read, write, delete, and close files on the server
- Collect form data
- Add, delete, modify data in your database

### What is a Node.js file?
- These files contain tasks that will be executed on certain events
- A typical event is someone trying to access a port on the server
- These files must be initiated on the server before having any effect
- These files have extension ".js"

***
## Node.js Get Started

### Download Node.js

The official Node.js website has installation instructions for [Node.js](https://nodejs.org)

### Getting Started

Once you have downloaded and installed Node.js on your computer, lets try to display "Hello World" in a web browser.

Create a Node.js file named "myfirst.js", and add the following code:
```
var http = require('http');

http.createServer(function (req, res) {
 res.writeHead(200, {'Content-Type': 'text/html'});
 res.end('Hello World!');
}).listen(8080);
```

Save the file on your computer: `C:/Users\Your Name\myfirst.js`

The code tells the computer to write "Hello World!" if anyone (e.g. a web browser) tries to access your computer on port 8080.

For now, you do not have to understand the code. It will be explained later.

### Command Line Interface

Node.js files must be initiated in the "Command Line Interface" program of your computer.

How to open the command line interface on your computer depends on the operating system. For Windows users, press the start button and look for "Command Prompt", or simply write "cmd" in the search field.

Navigate to the folder that contains the file "myfirst.js", the command line interface window should look something like this: `C:\Users\Your Name>_`

### Initiate the Node.js File

The file you have just created must be initiated by Node.js before any action can take place.

Start your command line interface, write `node myfirst.js` and hit enter: `C:/Users/Your Name>node myfirst.js`

Now, your computer works as a server!

If anyone tries to access your computer on port 8080, they will get a "Hello World!" message in return!

Start your internet browser, and type in the address: http://localhost:8080

***
## Node.js Modules

### What is a Module in Node.js

Consider modules to be the same as JavaScript libraries.

A set of functions you want to include in your application.

### Built-in Modules

Node.js has a set of built-in modules which you can use without any further installation.

Look at our [Built-in Modules](https://www.w3schools.com/nodejs/ref_modules.asp) Reference for a complete list of modules.

### Include Modules

To include a module, use the require() function with the name of the module: `var http = require('http');`

Now your application has access to the HTTP module, and is able to create a server:
```
http.createServer(function (req, res) {
 res.writeHead(200, {'Content-Type', 'text/html'});
 res.end('Hello World!');
}).listen(8080);
```

### Create Your Own Modules

You can create your own modules, and easily include them in your applications.

The following example creates a module that returns a date and time object:
```
exports.myDateTime = function() {
 return Date();
}
```

Use the `exports` keyword to make properties and methods available outside the module file.

Save the code above in a file called "myfirstmodule.js"

### Include Your Own Module

Now you can include and use the module in any of your Node.js files. Use the module "myfirstmodule" in a Node.js file:
```
var http = require('http');
var dt = require('./myfirstmodule');

http.createServer(function (req, res) {
 res.writeHead(200, {'Content-Type': 'text/html'});
 res.write("The date and time are currently: " + dt.myDateTime());
 res.end();
}).listen(8080);
```

Notice that we use `./` to locate the module, that means that the module is located in the same folder as the Node.js file.

Save the code above in a file called "demo_module.js", and initiate the file: `C:\Users\Your Name>node demo_module.js`

If you have followed the same steps on your computer, you will see the same result as the example: http://localhost:8080

***
## 