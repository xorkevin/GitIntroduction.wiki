#part 3: git basics  

The purpose of git is to allow for people to collectively program. In order to achieve this, git uses a remote and many local distributions of a repository that are all interconnected which was exposed in part 1. 

By now, you should have already cloned the repository from part 1. 

This part will go into more depth about the fundamental aspects of git. 

* one note before we start: This tutorial merely covers the basics. If there are any other questions about git, the command line tool _git help_ is your friend. 

##Committing 

Committing is the process by which changes that have been made to the files are recognized by git and saved  as a commit into the _Git Log_. 

###prerequisite steps 

- navigate to the TestRepo directory. 

- open up the README.md using either Notepad or [MarkdownPad](http://markdownpad.com/download.html) which was used to write these tutorials. 

- add your name underneath the current list of names like so 

		- [x] first_name last_name 

	and save the file. 

- now open up git bash in the TestRepo directory and prepare to learn the following git commands: 

###git status 

_git status_ is a simple command to view what files have been changed - added, deleted, or modified. It also shows what remote branch it is tracking. 

here is some sample output: 

	user@computername /C/path/to/your/TestRepo (master) 
	$ git status 
	On branch master 
	Your branch is up-to-date with 'origin/master'. 
	Changes not staged for commit: 
		(use "git add <file>..." to update what will be committed)
		(use "git checkout -- <file>..." to discard changes in working directory) 
	
			modified: 	README.md 
	
	no changes added to commit (use "git add" and/or "git commit -a") 

As you can see, git states that it is tracking origin (aka the repository hosted on Github) for changes on the branch master. It then states that, in this case, your local repository is up-to-date with the repository on Github. 

Next, it shows what files you have changed and even helpfully suggests a few commands (git add, git commit) which will be covered later. 

_git status_ is a helpful command in determining what files you have changed since the last commit, and determine if there were any changes made to the Github repository since you last obtained the files from the server. 

###git add 
###git commit 
###git log 
###gitk 

##Viewing Remotes 

##Pushing and Pulling 

###git fetch 
###git diff 
###git pull 

##Resetting 