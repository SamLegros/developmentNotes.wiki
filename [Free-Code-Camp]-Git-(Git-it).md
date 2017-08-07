## Save your Code Revisions Forever with Git

This Waypoint will be built on Cloud 9, a powerful online code editor with a full Ubuntu Linux workspace, all running in the cloud.

***
## Get Git

Git is a program for keeping track of changes over time, known in programming as version control.

You can verify your Git version in Terminal like so: `$ git --version`

Set your name: `$ git config --global user.name "<Your Name>"`

Set your email: `$ git config --global user.email "<email@example.com>`

***
## Repositories

A repository is essentially a project. Imagine it as a project's folder with all the related files inside of it. You tell Git what your project is and Git will start tracking all of the changes to that folder. Files added or subtracted or even a single letter in a single file changed - all of it is tracked and time stamped by Git. That's version control.

Terminal (or Bash) is a way of using your computer by just typing commands. You can rename files, open files, create new folders, and move between directories (folders) all by typing out commands. You can even run a text editor in your terminal and never have to leave.

You can also use programs in Terminal that have a command-line interface (CLI), meaning that can be run with commands in terminal (such as Git).

To make a new folder: `$ mkdir hello-world`

to go into that folder: `$ cd hello-world`

To create a new Git instance for a project (turn Git on for a folder): `$ git init`

To list the items in a folder: `$ ls`

***
## Commit To It

You can write a couple lines of text, perhaps say hello, and save the file as readme.txt in the hello-world folder.

Create a new readme.txt file with some sample text: `$ echo "hello, world" > readme.txt`

Check the status of your repository to find out if there have been changes: `$ git status`

Add the file you just created to the files you'd like to commit (aka save) to change: `$ git add readme.txt`

Commit those changes to the repository's history with a short description of the updates: `git commit -m "your commit message"`

View the difference between the file now and how it was at your last commit: `$ git diff`

To add all files changes: `$ git add <FILENAME>`

***
## Githubbin

Add your GitHub username to your configuration: `$ git config -- global user.username SamLegros`

***
## Remote Control

When you put something on GitHub, that copy lives on one of GitHub's servers. This makes it a remote repository because it's not on your computer, but on a server, "remote" and somewhere else. By pushing your local (on your computer) changes to it, you keep it up to date. Others can always get the latest from your project by pulling your changes down from the remote (and onto their computer). This is how everyone can work on a project together without needing access to your computer where your local copy is stored.

A readme explains what the project is, how to use it, and often times, how to contribute (though sometimes there is an extra file, contributing.md, for those details).

A .gitignore is a list of files that Git should not track, for instance, files with passwords!

A license file is the type of license you put on your project, information on the types of licenses at <a href="https://choosealicense.com/">choosealicense.com</a>.

You can have multiple remotes for a project, so each requires a name. For your main one, this is commonly named origin.

Add remote connections: `$ git remote add URL`

The default first Git branch is named master. When you push (and later pull) from a project, you tell Git the branch name you want and the name of the remote that it lives on.

Send our branch named master to our remote on GitHub named origin: `$ git push origin master`

Pull changes: `$ git pull REMOTENAME BRANCHNAME`

View remote connections: `$ git remote -v`

***
## Forks and Clones

When you fork a repository, you're creating a copy of it on your GitHub account. Your fork begins its life as a remote repository. Forks are used for creating your own version of a project or contributing back fixes or features to the original project. Once a project is forked, you then clone (aka copy) if from GitHub to your computer to work on it locally.

You can leave the folder you're current in (and be in the folder that it was inside of) by 'changing directory' with two dots: `$ cd ..`

Clone a remote repository: `$ git clone URL`

Add a remote connection, this will be able to pull in changes from the original repository source, often people name this 'upstream': `$ git remote add upstream URL`

***
## Branches Aren't Just For Birds

Git repositories use branches to isolate work when needed. It's common practice when working on a project or with others to create a branch to keep your changes in until they are ready. This way you can do your work while the main, commonly named master, branch stays stable. When your branch is ready, you merge it back into master.

Create a branch (case sensitive): `$ git branch BRANCHNAME`

Similar to using cd to change directory in terminal, you checkout a branch: `$ git checkout BRANCHNAME`

List the branches: `$ git branch`

Rename the branch you're currently on: `$ git branch -m NEWBRANCHNAME`

***
## It's a Small World

Add collaborators to your repository, they are GitHub users who are given permission to make edits to a repository owned by someone else: `github.com/YOURUSERNAME/patchwork/settings/collaboration
`

***
## Pull, Never Out of Date

Keep up to date with the latest state of a repository, you do this by pulling in any changes that made have been made.

See if a contributor has made any changes to your branch by pulling in from the remote named original on GitHub: `$ git pull REMOTENAME BRANCHNAME`

See changes to the remote before you pull in: `$ git fetch --dry-run`

***
## Requesting you Pull, Please

When you make changes and improvements to a project you've forked, often you'll want to send those changes to the maintainer of the original and request that they pull the changes into the original, that's a pull request.

Often GitHub will detect when you've pushed a branch to fork, and display a 'Compare & pull request' button at the top of both the original and forked repositories. If this button doesn't show up, or something goes wrong, this might <a href="http://jlord.us/git-it/challenges/requesting_you_pull_please.html">help</a>.

***
## Merge Tada

First, move into the branch you want to merge into: `$ git checkout gh-pages`

Now tell Git what branch you want to merge in (add-SamLegros): `$ git merge BRANCHNAME`

Tidy up be deleting your feature (add-SamLegros) branch now that is has been merged: `$ git branch -d BRANCHNAME`

You can also delete the branch from your fork on GitHub: `$ git push REMOTENAME --delete BRANCHNAME`

Lastly, you can pull from the original upstream repository: `$ git pull upstream gh-pages`

***
## [Back to top](https://github.com/SamLegros/developmentnotes/wiki/%5BFree-Code-Camp%5D-Git-(Git-it)#save-your-code-revisions-forever-with-git)