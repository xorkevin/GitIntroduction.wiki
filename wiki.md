#FRC Java API and git Introduction 

//kevin wang 

----

#part 1: setting up git 

##download git 

- go to [http://git-scm.com/](http://git-scm.com/) and hit the huge download button. 

- run the installer and once you get to the _Select Components_ section, make sure the following are selected: 

	- [x] Windows Explorer integration 
		- [x] Advanced context menu (git-cheetah plugin) 
	- [x] Associate .git* configuration files with the default text editor 
	- [x] Associate .sh files to be run with Bash 

- when confronted with the _Adjusting your PATH environment_ section, select: 
		
		Use Git from the Windows Command Prompt 

- on _Configuring the line ending conversions_, select: 

	* this for windows 

			Checkout Windows-style, commit Unix-style line endings 

	* this for mac / linux / unix - based 

			Checkout as-is, commit Unix-style line endings 

- congratulations, git is set up. 
		

##cloning this repository onto your computer 

- create a directory called FRCInformation somewhere on your computer (though not necessary, it is good to have the directory name match the repository name for clarity) 

- navigate to the directory, right click inside it and select the option _git bash_

- you should be presented with:  

		user@computername /C/path/to/your/FRCIntroduction 
		$ 

	* the dollar is a prompt saying that one can type there 

- type in the command line 

		git init 

	and press enter. this initializes git inside this directory. 

- now one should see 

		user@computername /C/path/to/your/FRCIntroduction (master) 
		$ 

	* notice (master). this indicates branch name, which we will go into later. 

- go to the right sidebar on this page where there is a box and 

		You can clone with HTTPS, SSH, or Subversion.

- click on HTTPS and copy the url in the box 

- type in the command line 

		git remote add origin **the url that you copied** 

	* hint: you can paste by right clicking on the top window bar of the command line, hovering over edit, and clicking paste. 
	* this command tells git that there is an remote repository at the specified url and gives it the name origin (by convention, origin is the name of the main external repository used) 

- then type 

		git pull origin master 

	* this tells git to go to origin (which is the remote repository you specified earlier) and find the master branch. it will then pull the contents from that branch to your current local branch (which is master, if you remember from step 5). To reiterate: you are pulling contents from the server (origin) onto your local machine. 

- type 

		git branch -u origin/master 

	* NOTE: MAKE SURE YOU HAVE THE "/" 
	* this tells git that the current branch you are on (master), should track the branch in origin called master. 

#part 2: learning bash 

##what is bash? 

Unix was one of the first revolutionary operating systems. It has evolved into many other OSes including Mac OSX and Linux. At the center of the Unix user interface is the Bourne shell command line interface. 

bash - Bourne-again shell - is the command line interface (cli) that you have been working in which is a redevelopment of the Bourne shell, hence Bourne again. 

there are several basic commands in bash: 

- ls 
	- list 
	- lists the items in the current directory of which its path is shown above the $ prompt 

		example:
 
			user@computername /C/path/to/directory 
			$ ls 
			main.java 
			README.md 
			source 

- cd _directory\_name_ 
	- change directory 
	- changes the directory  to the specified name 
	- directory name may be absolute or relative 

		absolute example: 

			user@computername /C/path/to/directory 
			$ ls 
			main.java 
			README.md 
			source 

			user@computername /C/path/to/directory 
			$ cd /C/path/to/directory/source 

			user@computername /C/path/to/directory/source 
			$ 

		relative example: 

			user@computername /C/path/to/directory 
			$ ls 
			main.java 
			README.md 
			source 

			user@computername /C/path/to/directory 
			$ cd source 

			user@computername /C/path/to/directory/source 
			$ 

	- there are also two special directories: "." and ".." 
	
		- "." is the current directory 
		- ".." is the parent directory 

		example "." : 

			user@computername /C/path/to/directory 
			$ cd . 

			user@computername /C/path/to/directory 
			$ 

		example ".." : 

			user@computername /C/path/to/directory 
			$ cd .. 

			user@computername /C/path/to
			$ 

- **PROTIP**: pressing tab after typing part of a command or file name will auto-complete as much of the rest of the text as possible until bash cannot determine which filename you are referring to. 

- cat _file\_name_ 

- vi _file\_name_ 

