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
## 