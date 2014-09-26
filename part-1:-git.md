#FRC Java API and git Introduction 

----

#part 1: git 

##download git 

1. go to 

		http://git-scm.com/ 

	and hit the huge download button. 

2. run the installer and once you get to the _Select Components_ section, make sure the following are selected: 

	- [x] Windows Explorer integration 
		- [x] Advanced context menu (git-cheetah plugin) 
	- [x] Associate .git* configuration files with the default text editor 
	- [x] Associate .sh files to be run with Bash 

3. when confronted with the _Adjusting your PATH environment_ section, select: 
		
		Use Git from the Windows Command Prompt 

4. on _Configuring the line ending conversions_, select: 

	* this for windows 

			Checkout Windows-style, commit Unix-style line endings 

	* this for mac / linux / unix - based 

			Checkout as-is, commit Unix-style line endings 

5. congratulations, git is set up. 
		

##clone this repository onto your computer. 

1. create a directory called FRCInformation somewhere on your computer (though not necessary, it is good to have the directory name match the repository name for clarity) 

2. navigate to the directory, right click inside it and select the option _git bash_

3. you should be presented with:  

		user@computername /C/path/to/your/FRCIntroduction 
		$ 

	* the dollar is a prompt saying that one can type there 

4. type in the command line 

		git init 

	and press enter. this initializes git inside this directory. 

5. now one should see 

		user@computername /C/path/to/your/FRCIntroduction (master) 
		$ 

	* notice (master). this indicates branch name, which we will go into later. 

6. go to the right sidebar on this page where there is a box and 

		You can clone with HTTPS, SSH, or Subversion.

7. click on HTTPS and copy the url in the box 

8. type in the command line 

		git remote add origin **the url that you copied** 

	* hint: you can paste by right clicking on the top window bar of the command line, hovering over edit, and clicking paste. 
	* this command tells git that there is an remote repository at the specified url and gives it the name origin (by convention, origin is the name of the main external repository used) 

9. then type 

		git pull origin master 

	* this tells git to go to origin (which is the remote repository you specified earlier) and find the master branch. it will then pull the contents from that branch to your current local branch (which is master, if you remember from step 5). To reiterate: you are pulling contents from the server (origin) onto your local machine. 

10. type 

		git branch -u origin/master 

	* NOTE: MAKE SURE YOU HAVE THE "/" 
	* this tells git that the current branch you are on (master), should track the branch in origin called master. 

##learn some unix 

