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
## Package Niceties

So, we've created a package.json file, but it's missing a few things that people usually expect. If you type `npm install`, you'll see something like this:
```
npm WARN package.json %ID% No description  
npm WARN package.json %ID% No repository field.  
npm WARN package.json %ID% No README data  
```

Before we can share this work of art with the world, we need to make it a bit more polished so that people know how to use it.

First, create a README.md file, with a few words in it.

Then, add a "repository" field in your package.json file, with a url where people can access the code.

You can edit your package.json file by hand, or run `npm init` again.

***
## Publish

What good is a package manager without packages?

Not very good.

Luckily, that is not a problem for npm, because it's very easy for all npm users to publish their modules and share them with the world.

Packages get into the registry by using the `npm publish` command.

Try it now. There's not much to it.

(Make sure you're still in the right project directory, though. If you publish something by mistake, you can remove it, but there's no guarantee that no one saw it in the meantime.)

***
## Version

Every package in npm has a version number associated with it. As you release updates to your package, these updates get an updated version number.

Version numbers in npm follow a standard called "SemVer". This stands for "Semantic Version".  The specification for this standard can be found [here](http://semver.org).  

The tl;dr version is that for a version like this:  

```
1.2.3
^ ^ ^
| | `-- Patch version. Update for every change.
| `---- Minor version. Update for API additions.
`------ Major version. Update for breaking API changes.
```

npm has a special command called `npm version` which will update your package.json file for you, and also commit the change to git if your project is a git repository. You can learn more at `npm help version`.

Or, if you don't trust the machines, you can open up your package.json file by hand, and put some new numbers in the "version" field.

The npm registry won't let you publish a new release of your package without updating the version number! Ever! So, get used to the idea of bumping the version whenever you want to publish, even if the change is really minor.

Don't worry, there's a lot of integers, we probably won't run out.

***
## Publish Again

Publishing something once is fine. But healthy packages get published again and again with new and exciting bug fixes.  
       
You can't re-use the same version number again, because that's hella confusing for all the robots running the treadmills that power the npm registry. But, now that we changed the version number in the last exercise, you can publish the package again.

***
## Dist Tag

Every published package on npm has a `dist-tags` entry on it which maps strings like "latest" to version numbers like "1.2.48".

By default, the "latest" version is what gets installed. When you publish, the version that you publish gets tagged as "latest". This is generally great, because most of the time you publish things when you're ready for users to use them.

However, if you need to publish something, and *not* make it the default version of a package (for example, if it's a security release for a legacy version, or something), then you can manually manage these distribution tags with the `dist-tag` function.

`npm dist-tag add <pkg>@<version> [<tag>]` will add a new tag.

To find out the name of your current package/version type `npm ls`. The first line of the output will be the package and version; e.g. pkg@1.0.1. To add a tag type in the name of the tag.  

`npm dist-tag add pkg@1.0.1 beta`

***
## Dist Tag Removal

Now that you've added a dist-tag or two, let's clean things up.

The only dist-tag you CAN'T ever remove is "latest". That's because every package installs its "latest" tag by default, so that tag has some special semantics.

You CAN point "latest" to a different version, or delete other tags.  

Let's delete all the tags that we can, and also point "latest" at something other than the most recent release.

`npm dist-tag rm @samlegros/mydirectory beta`

`npm dist-tag add @samlegros/mydirectory@1.0.0 latest` (Any version before the latest, that is 1.1.0)

***
## Outdated

Now that we have some dependencies, and you've learned that your own packages can be updated repeatedly, the obvious question is: What do we do when someone *else* updates *their* package?

The first step is to detect this.  Because of the way that we define our dependencies with a version range, and each release is a unique combination of a name and a version, we can detect compatible releases programmatically with the `npm outdated` command.

***
## Update

It's fine, of course, to explicitly check for outdated modules, and then run `npm install` to pull them in.

However, if you want to be a bit more lazy about it, there's a special npm command that will UPDATE all of your deps to the max version you allow in your package.json.

`npm update`

***
## rm

If you have a way to put stuff there, then naturally, you'll one day need a way to delete them.

Enter the `npm rm` command (aka `npm uninstall` if you prefer to type things out long-hand).

Remove all the deps!  But, make sure that you don't keep depending on them.

Just like you can use `--save` on installing packages, you can also use `--save` when removing packages, to also remove them from your package.json file.

`npm rm <pkg>`

You have removed the packages from your node_modules folder, and also updated your package.json file to reflect that you're no longer depending on them.

***
## Finale

There is SO MUCH MORE that npm can do. Some of the things that we didn't have time to cover in this modest little workshop include:

1. Splitting your app up into multiple modules
2. Sharing private code with teammates using scoped modules
3. Other fun npm commands, like `edit` and `bugs` and `explore`!

You can still learn more about all the fun you and npm can have together. It all starts with the thought: "There should be a module that does this..."

Your adventure is awaiting you [here](https://www.npmjs.com/)

***
## [Back to top](https://github.com/SamLegros/developmentNotes/wiki/%5BFree-Code-Camp%5D-Manage-Packages-with-NPM-(how-to-npm)#install-npm)