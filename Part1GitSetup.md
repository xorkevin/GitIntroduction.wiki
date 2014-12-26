#part 1: git set up 

##Download git 

- go to [http://git-scm.com/](http://git-scm.com/) and hit the huge download button. 

- run the installer and once you get to the _Select Components_ section, make sure the following are selected: 

	- [x] Windows Explorer integration 
		- [x] Advanced context menu (git-cheetah plugin) 
	- [x] Associate .git* configuration files with the default text editor 
	- [x] Associate .sh files to be run with Bash 

- when confronted with the _Adjusting your PATH environment_ section, select: 
		
	- [x] Use Git from the Windows Command Prompt 

- on _Configuring the line ending conversions_, select: 

	- this for windows 

		- [x] Checkout Windows-style, commit Unix-style line endings 

	- this for mac / linux / unix - based 

		- [x] Checkout as-is, commit Unix-style line endings 

- congratulations, git is set up. 
		

##create a Github account 

- self explanatory... 

- quick note: Github is not the same as git. git is the open source software that you just downloaded. Github is the most popular host for hosting git projects. 

##cloning a repository onto your computer 

- create a directory called TestRepo somewhere on your computer (though not necessary, it is good to have the directory name match the repository name for clarity) 

- navigate to the directory, right click inside it and select the option _git bash_

- you should be presented with:  
	
	```bash
	user@computername /C/path/to/your/TestRepo 
	$ 
	```

	- the dollar is a prompt saying that one can type there 

- type in the command line 

	```bash
	git init 
	```

	and press enter. this initializes git inside this directory. 

- now one should see 

	```bash
	user@computername /C/path/to/your/TestRepo (master) 
	$ 
	```

	- notice (master). this indicates branch name, which we will go into later. 

- go to the right sidebar of the [TestRepo repository page](https://github.com/EVHSRobotics/TestRepo) where there is a box 

	```bash
	You can clone with HTTPS, SSH, or Subversion.
	```

	and click on HTTPS and copy the url in the box 

- type in the command line 

	```bash
	git remote add origin **the url that you copied** 
	```

	- hint: you can paste by right clicking on the top window bar of the command line, hovering over edit, and clicking paste. 
	- this command tells git that there is an remote repository at the specified url and gives it the name origin (by convention, origin is the name of the main external repository used) 

- then type 

	```bash
	git pull origin master 
	```

	- this tells git to go to origin (which is the remote repository you specified earlier) and find the master branch. it will then pull the contents from that branch to your current local branch (which is master, if you remember from step 5). To reiterate: you are pulling contents from the server (origin) onto your local machine. 

- type 

	```bash
	git branch -u origin/master 
	```

	- NOTE: MAKE SURE YOU HAVE THE "/" 
	- this tells git that the current branch you are on (master), should track the branch in origin called master. 

