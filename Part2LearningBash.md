#part 2: learning bash 

####kevin wang 

##What is Bash? 

Unix was one of the first revolutionary operating systems. It has evolved into many other OSes including Mac OSX and Linux. At the center of the Unix user interface is the Bourne shell command line interface. 

bash - Bourne-again shell - is the command line interface (cli) that you have been working in which is a redevelopment of the Bourne shell, hence Bourne again. 

##Basic Bash Commands 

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

