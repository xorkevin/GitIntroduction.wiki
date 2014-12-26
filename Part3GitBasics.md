#part 3: git basics  

The purpose of git is to allow for people to collectively program. In order to achieve this, git uses a remote and many local distributions of a repository that are all interconnected which was exposed in part 1. 

By now, you should have already cloned the repository from part 1. 

This part will go into more depth about the fundamental aspects of git. 

* one note before we start: This tutorial merely covers the basics. If there are any other questions about git, the command line tool _git help_ is your friend. 

##Committing 

Committing is the process by which changes that have been made to the files are recognized by git and saved  as a commit into the _Git Log_. 

###prerequisite steps 

- navigate to the TestRepo directory. 

- open up the README.md using either Notepad or ([MarkdownPad](http://markdownpad.com/download.html) which was used to write these tutorials). 

- add your name underneath the current list of names like so 

	```
	- [x] first_name last_name 
	```

	and save the file. 

- now open up git bash in the TestRepo directory and prepare to learn the following git commands: 

###git status 

_git status_ is a simple command to view what files have been changed - added, deleted, or modified. It also shows what remote branch it is tracking. 

here is some sample output: 

```bash
user@computername /C/path/to/your/TestRepo (master) 
$ git status 
On branch master 
Your branch is up-to-date with 'origin/master'. 
Changes not staged for commit: 
	(use "git add <file>..." to update what will be committed)
	(use "git checkout -- <file>..." to discard changes in working directory) 

		modified: 	README.md 

no changes added to commit (use "git add" and/or "git commit -a") 
```

As you can see, git states that it is tracking origin (aka the repository hosted on Github) for changes on the branch master. It then states that, in this case, your local repository is up-to-date with the repository on Github. 

Next, it shows what files you have changed and even helpfully suggests a few commands (git add, git commit) which will be covered later. 

_git status_ is a helpful command in determining what files you have changed since the last commit, and determine if there were any changes made to the Github repository since you last obtained the files from the server. 

###git add [options: -A ] _file\_name_

_git add_ is used to add files to the next commit 

here is the syntax: 

```bash
user@computername /C/path/to/your/TestRepo (master) 
$ git add file_name  
```

**PROTIP**: 

 - one can use TAB to complete file names here too 
 - using the flag _-A_ will add all modified, changed, and deleted files to the next commit 
	 - An example: 
		
		```bash	
		user@computername /C/path/to/your/TestRepo (master) 
		$ git add -A  
		```

###git reset _file\_name_ 

_git reset_ will remove the file from the current commit 

some syntax and output: 

```bash
user@computername /C/path/to/your/TestRepo (master) 
$ git reset file_name 
Unstaged changes after reset: 
M 		README.md 
```

###git commit [options: -m <'_the message_'> ] 

_git commit_ commits the changes, modifications, and deletions of your files followed with a message description of the alterations to your local git repository 

For git commit, it is better to use the -m flag and just type your commit message in the command line 

syntax and output of a commit: 

```bash
user@computername /C/path/to/your/TestRepo (master) 
$ git commit -m'test commit' 
[master k512aoe] test commit 
 1 file changed, 1 insertion(+) 
```

###git log 

_git log_ shows a list of commits in descending order (displays scrollable less style viewer if the list of commits extends beyond the height of the terminal window - remember, press _q_ to quit the viewer) 

###gitk 

_gitk_ provides a better graphical user interface to replace _git log_. It shows a list of commits as well as branching (which we will get into later). 


##Pushing and Pulling Basics 

###git push [options: -u] [_remote\_repo\_name_ [_remote\_branch\_name_ ] ] 

_git push_ will take your local repository and push it to the remote repository specified (in this case Github). 

Syntax: 

 - for the first commit: 

	```bash
	user@computername /C/path/to/your/TestRepo (master) 
	$ git push -u origin master 
	```

	The _-u_ flag tells git that the local branch should track the remote branch for changes and to set _origin master_ as the default remote branch to push to. 

 - for the second (and later commits): 

	```bash
	user@computername /C/path/to/your/TestRepo (master) 
	$ git push 
	```

	Since the branch already has a default remote branch to push to, it will automatically push to origin master in this case. 

**Errors**: 

 - An error may arise stating that there are changes on the remote and that the local is not up-to-date. In this case perform a git pull, or more recommended with more complex problems: a git fetch, diff, and merge as shown in the next part to update the local branch before pushing once more. 

###git pull [_remote\_repo\_name_ [_remote\_branch\_name_ ] ]

_git pull_ pulls files from the remote repository and merges them with your local files. 

**IMPORTANT NOTE** 

 - Remember that these are the basics to pushing and pulling, and pulling without first fetching and diffing (discussed in the next part) should never be done. This is because git may accidentally overwrite some of your changes when resolving differences between your local repository and remote repository. 

Syntax: 

 - general: 

	```bash
	user@computername /C/path/to/your/TestRepo (master) 
	$ git pull 
	```

 - if default remote repository has not been specified 

	```bash
	user@computername /C/path/to/your/TestRepo (master) 
	$ git pull origin master 
	```

##A Stereotypical commit Process

```bash
user@computername /C/path/to/your/TestRepo (master) 
$ git add -A 

user@computername /C/path/to/your/TestRepo (master) 
$ git commit -m'test commit' 
[master k512aoe] test commit 
 1 file changed, 1 insertion(+) 

user@computername /C/path/to/your/TestRepo (master) 
$ git push 
```

##Resetting 