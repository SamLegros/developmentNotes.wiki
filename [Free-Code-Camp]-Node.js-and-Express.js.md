## Install NPM

Some useful commands:
- npm help ............ Get help with npm
- how-to-npm print .... Re-display the current exercise
- how-to-npm verify ... Verify that you have finished an exercise  
- how-to-npm solution . Show the solution for the current exercise

Verify that NPM is up to date: `how-to-npm verify`

***
## Dev Environment

One of the most important things that npm does is install packages.  

However, in order to be a good workshop program, we don't want to litter files all over your computer, so before going any further, let's set up a development environment.

First, make a new directory and `cd` into it. Example: `mkdir myDirectory`, then 'cd myDirectory'.

Then, run `npm init` to create a package.json file. You will be prompted to answer a number of questions. You can just press enter to accept the default for each question.

***
## Log In

npm is best when you can be a part of it. That starts with creating an account.

Because this is just a tutorial adventure, remember, we're not *actually* creating an account anywhere.  However, when you run this in the Real World, it'll create a real account, with a page on npmjs.com and the ability to publish packages that real live humans can install and enjoy.  

To see who you're logged in as, run `npm whoami`

To create your account, run `npm adduser`

***
## Start A Project

npm helps you build projects, but for npm to be able to do that, you need to tell npm a little bit about your project. You can tell npm about your project in a file called package.json.

Run `npm init --scope=<username>`, and replace <username> with the user you created in the last lesson. This will create a package.json file.

The convention is to have a single git repo for each module or project. Use the `git init` command to set up your working dir as a git project.

***
## Install A Module

The first thing that most people do with npm is install a dependency.

Dependencies are fetched from the registry, and unpacked in the `node_modules` folder.

To install a module, use the `npm install <modulename>` command.  

The registry that we're using for this tutorial is a tiny version of the one at https://registry.npmjs.org.  So you might find that it only has a small number of things.

Let's start out by installing the "@linclark/pkg" module.

***
## Listing Dependencies

npm isn't just for installing stuff.  It also shows you what you have installed (your dependencies).

You can do this using the `npm ls` command. Run this command in your working dir. If there are any problems npm will alert you by returning an "!ERR" message.

***
## NPM Test

Now you've installed something, and used `npm ls` to show what's going on.

If you look at the package.json file, it has this rather odd bit in it:
```
"scripts": {  
 "test": "echo \"Error: no test specified\" && exit 1"  
},
```

npm can be used as a task runner with its "scripts" property. Almost every module and project will have a test script that runs to make sure everything is good. In order to help remind you to do this, npm puts an "always failing" test in there by default.

First, create a file called `test.js`. For the purposes of this workshop you can leave it blank, but this would be where you'd write your tests (this is npm class, not testing class). The test has to exit without throwing an error, or else the test fails.

Create a new file called 'test.js': `cat > test.js`

Then, edit your `package.json` file to make your scripts section look like this instead:
```
"scripts": {  
 "test": "node test.js"  
},
```  

Additional info: If you wanted to actually run any tests you'd written in `test.js` with the "test" script, you'd run `npm test`.
The docs for npm's scripts property can be found [here](https://docs.npmjs.com/misc/scripts).

***
##