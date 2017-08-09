## Node.js Home

### Learning by examples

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

Save the file on your computer: C:/Users\YourName\myfirst.js

The code tells the computer to write "Hello World!" if anyone (e.g. a web browser) tries to access your computer on port 8080.

For now, you do not have to understand the code. It will be explained later.