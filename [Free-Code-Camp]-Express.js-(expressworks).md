## Reading

Start this module by reading this [article](http://evanhahn.com/understanding-express/).

Express.js describes itself better than I can: "a minimal and flexible node.js web application framework".

Node has an HTTP module which makes a pretty simple abstraction for making a webserver. Here's what that might look like:
```
// Require what we need
var http = require("http");

// Build the server
var app = http.createServer(function(request, response) {
 response.writeHead(200, {
  "Content-Type": "text/plain"
 });
 response.end("Hello world!\n");
});

// Start that server, baby
app.listen(1337, "localhost");
console.log("Server running at http://localhost:1337/");
```

And if you run that app (if that file is called app.js, you'd run node app.js), you'll get a response of "Hello world!" if you visit localhost:1337 in your browser.

The first line uses the require function to load a built-in Node module called http. It puts this lovely module inside of a variable called http. 

Then we put a server in a variable called app by using http.createServer. This takes a function that listens for requests.

The last thing we do is tell the server to listen for requests coming in on port 1337, and then we just log that out. And then we're in business.

The request handler - request is a request that comes from the client. In many apps, you'll see this shortened to req. Let's look at it. To do that, we'll modify the above request handler a bit:
```
var app = http.createServer(function(request, response) {
 // Build the answer
 var answer = "";
 answer += "Request URL: " + request.url + "\n";
 answer += "Request type: " + request.method + "\n";
 answer += "Request headers: " + JSON.stringify(request.headers) + "\n";

 // Send answer
 response.writeHead(200, { "Content-Type": "text/plain" });
 response.end(answer);
});
```

Restart the server and reload localhost:1337. You'll see what URL you're requesting, that it's a GET request, and that you've sent a number of cool headers like the user-agent and more complicated HTTP stuff!

The response is the next part. Just like the prior argument is often shortened, this is often shortened to the three-letter res. With each response, you get the response all ready to send, and then you call response.end. Eventually, you must call this method.

Let's break this line down: `response.writeHead(200, { "Content-Type": "text/plain" });`

This does two things. First, it sends HTTP status code 200, which means "OK, everything is good". Then, it sets some response headers. In this case, it's saying that we're sending back the plaintext content-type. We could send other things like JSON or HTML.

Another example:
```
var http = require("http");

http.createServer(function(req, res) {
 // Homepage
 if (req.url === "/") {
  res.writeHead(200, { "Content-Type": "text/html" });
  res.end("Welcome to the homepage!");
 }

 // About page
 else if (req.url === "/about") {
  res.writeHead(200, { "Content-Type": "text/html" });
  res.end("Welcome to the about page!");
 }

 // 404'd!
 else {
  res.writeHead(404, { "Content-Type": "text/plain" });
  res.end("404 error! File not found.");
 }
}).listen(1337, "localhost");
```

Let's say we wanted to write the "hello world" app that we had above, but with Express this time:
```
// Require the stuff we need
var express = require("express");
var http = require("http");

// Build the app
var app = express();

// Add some middleware
app.use(function(request, response) {
 response.writeHead(200, { "Content-Type": "text/plain" });
 response.end("Hello world!\n");
});

// Start it up!
http.createServer(app).listen(1337);
```

First, we require Express. We then require Node's HTTP module just like we did before. We're ready.

Then we make a variable called app like we did before, but instead of creating the server, we call express().

We then add some middleware -- it's just a function. We pass this to app.use, and this function looks an awful lot like the request handlers from above.

Then we create the server and start listening. http.createServer took a function before, so guess what -- app is just a function. It's an Express-made function that starts going through all the middleware until the end. But it's just a request handler like before.

Here's what middleware basically looks like:
```
function myFunMiddleware(request, response, next) {
 // Do stuff with the request and response.
 // When we're all done, call next() to defer to the next middleware.
 next();
}
```

When we start a server, we start at the topmost middleware and work our way to the bottom. So if we wanted to add simple logging to our app, we could do it!
```
var express = require("express");
var http = require("http");
var app = express();

// Logging middleware
app.use(function(request, response, next) {
 console.log("In comes a " + request.method + " to " + request.url);
 next();
});

// Send "hello world"
app.use(function(request, response) {
 response.writeHead(200, { "Content-Type": "text/plain" });
 response.end("Hello world!\n");
});

http.createServer(app).listen(1337);
```

It's important to note that anything that works in the vanilla Node.js server also works in middleware. For example, if you want to inspect req.method, it's right there.

Using Morgan, a nice logger for Express:
```
var express = require("express");
var logger = require("morgan");
var http = require("http");
var app = express();

app.use(logger());
// Fun fact: logger() returns a function.

app.use(function(request, response) {
 response.writeHead(200, { "Content-Type": "text/plain" });
 response.end("Hello world!\n");
});

http.createServer(app).listen(1337);
```

A larger example:
```
var express = require("express");
var logger = require("morgan");
var http = require("http");
var app = express();

app.use(logger());

// Homepage
app.use(function(request, response, next) {
 if (request.url === "/") {
  response.writeHead(200, { "Content-Type": "text/plain" });
  response.end("Welcome to the homepage!\n");
  // The middleware stops here.
 } else {
  next();
 }
});

// About page
app.use(function(request, response, next) {
 if (request.url === "/about") {
  response.writeHead(200, { "Content-Type": "text/plain" });
  response.end("Welcome to the about page!\n");
  // The middleware stops here.
 } else {
  next();
 }
});

// 404'd!
app.use(function(request, response) {
 response.writeHead(404, { "Content-Type": "text/plain" });
 response.end("404 error!\n");
});

http.createServer(app).listen(1337);
```

Routing is a way to map different requests to specific handlers. In many of the above examples, we had a homepage and an about page and a 404 page. We'd basically do this with a bunch of if statements in the examples.

But Express is smarter than that. Express gives us something called "routing" which I think is better explained with code than with English:
```
var express = require("express");
var http = require("http");
var app = express();

app.all("*", function(request, response, next) {
 response.writeHead(200, { "Content-Type": "text/plain" });
 next();
});

app.get("/", function(request, response) {
 response.end("Welcome to the homepage!");
});

app.get("/about", function(request, response) {
 response.end("Welcome to the about page!");
});

app.get("*", function(request, response) {
 response.end("404!");
});

http.createServer(app).listen(1337);
```

The three calls to app.get are Express's routing system. They could also be app.post, which respond to POST requests, or PUT, or any of the HTTP verbs. The first argument is a path, like /about or /. The second argument is a request handler similar to what we've seen before.

These request handlers behave just like middleware, with the one exception that these callbacks may invoke next('route') to bypass the remaining route callback(s). This mechanism can be used to perform pre-conditions on a route then pass control to subsequent routes when there is no reason to proceed with the route matched.

One nicety they give you is a redirect method. Here are some examples:
```
response.redirect("/hello/anime");
response.redirect("http://www.myanimelist.net");
```

This isn't in vanilla Node, but Express adds this stuff. It adds things like sendFile which lets you just send a whole file: `response.sendFile("/path/to/anime.mp4");`

The request gets a number of cool properties, like request.ip to get the IP address and request.files to get uploaded files.

Express can handle views. It's not too bad. Here's what the setup looks like:
```
// Start Express
var express = require("express");
var app = express();

// Set the view directory to /views
app.set("views", __dirname + "/views");

// Let's use the Pug templating language
app.set("view engine", "pug");
```

The first block is the same as always. Then we say "our views are in a folder called 'views'". Then we say "use Pug". Pug is a templating language.

This is basically HTML without all the brackets. It should be fairly straightforward if you know HTML. The only interesting part is the last line. message is a variable!
```
doctype 5
 html
  body
   h1 Hello, world!
   p= message
```

We need to render the view from within Express. Here's what that looks like:
```
app.get("/", function(request, response) {
 response.render("index", { message: "I love anime" });
});
```

Express adds a method to response, called render. It does a bunch of smart stuff, but it basically looks at the view engine and views directory (the stuff we defined earlier) and renders index.pug.

Actually building something

You can install Express as an executable in your terminal. It spits out boilerplate code that's very helpful for starting your app. Install it globally with npm: `npm install -g express-generator // You'll probably need `sudo` for this`

For example, let's say I want to use EJS templating and LESS for CSS. My app is called "myApp". Here's what I'd type to get started: `express --ejs --css less myApp`

It'll generate a bunch of files and then tell you to go into that directory and npm install. If you do that, you'll have a basic app running with node app!

***
## Hello World!

Create an Express.js app that outputs "Hello World!" when somebody goes to /home.

The port number will be provided to you by expressworks as the first argument of
the application, ie. process.argv[2].

This is how we can create an Express.js app on port 3000, that responds with
a string on '/':
```
var express = require('express')
var app = express()
app.get('/', function(req, res) {
 res.end('Hello World!')
})
app.listen(3000)
```

Please use process.argv[2] instead of a fixed port number: `app.listen(process.argv[2])`

My solution:
```
var express = require('express');
var app = express();

app.get('/home', function(req, res) {
 res.end('Hello World!');
});

app.listen(process.argv[2]);
```

Their solution:
```
var express = require('express')
var app = express()
app.get('/home', function(req, res) {
 res.end('Hello World!')
})
app.listen(process.argv[2])
```

***
## Static