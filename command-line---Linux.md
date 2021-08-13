
ssh username@ipadress - to access the remote system over a secure shell 

------------------------------------------------------------------------------

### ls command

- color - List files with colorized output
- d - List directory names and not their contents
- r - Reverse order
-R - List files recursively
- t - Sort by time, most recently modified first
- ls - shows the content of a directory 
- ls -a - shows the content of directory plus files hidden with . in front when you have file or folder with . in from it is hidden 
- ls -l - long listing with details like type, permission, etc.
  - when we see d in front of item it means directory
  - when we see - in front of item it means a regular file
- ls -Sl sorts files from larger to a smaller size
- ls -l <directory name> - view directory by specifying name
- ls <directory name> - view directory by specifying name
- ls -R shows directory within directory 
- ls -lt - sort by last time modified 
- ls *.txt - lists all files with .txt extension 
- ls test* - lists all files that have the name test in it 
- ls -altrc - list files by time stamp and permissions 
- which "command name" - location of application that was installed
- ps - lists processes for specific user
  - -u - list processes for specific user
  - -e - list all processes running on the system  
  - -H - list all processes with indented output, showing the hierarchy
  - -f - full format listing, including command and arguments
- ifconfig and ip addr show - view IP address configuration settings
- ip route show, route, netstat -r - view default gateway settings
- ln - creates a link to files or directories 
- ln -s - creates a symbolic link 
- unlink - remove a link from a file or directory  
------------------------------------------------------------------------------



Permission | File Meaning | Directory Meaning
----------------------------------------------
Read | Allows a file to be read. | Allows file names in the directory to be read. |
Write | Allows a file to be modified. | Allows entries to be modified within the directory. |
Execute | Allows the execution of a file. | Allows access to contents and metadata for entries in the directory. |
----------------------------------------------------------------------------------

--------------------------------------------------------------------------------
- env - list all environment variables set for current shell environment
- echo $PATH - displays content of PATH variable 
- . - represents current directory 
- .. - represents one directory up 
- Linux is case sensitive 
- ./hello.sh - executes file
- mv hello.sh bin - moves script hello.sh to bin directory 
- whoami - shows username of currently log in user 
- echo $LOGNAME - shows username of currently log in user 
- sudo -i - switch to root user in ubuntu
- su <username> - changes to another user in the system 
- su root - changes to root user in the system 
- su -  logs in as root user 
- who - see who is logged into the system
- w - see who is logged into the system with more details
- id - view user group ID of specific user, command by itself shows current user ID
- groupadd - add a new group to the system
- useradd - add new user to a system
- passwd - set a password for a user 
- /etc/skel - contents of this directory are copied into home directory of newly created users
- /etc/shadow - file for all encrypted passwords for users on a system
- last - when and who logged in to the system
---------------------------------------------------------------------------------------------
- reboot - reboots the system 
- init 6  - reboot the system 
- init 0 - shutdown or halt system 
- hap and poweroff - shutdown or halt system
- shutdown - shutdown system 
- shutdown -h - halt system 
- shutdown -r - reboot the system 
- top - displays top running processes near real time 
- top and then h key sorts running processes, q key exits from top command  
- free - view RAM statistic for the system
  - -m - shows output in MB
  - -g - shows output in GB
- dmidecode - shows details about motherboard, BIOS, processor and RAM
- lsblk - view all block devices (hard disk) attached to the system
- df - view free disk space on hard disk
  - -h - shows output in human readable fiormat
- rm -rf - removes file/folder with the files inside the folder
-------------------------------------------------------------------------------------------------------------
- uname - print name of kernel 
- uname -s - print name of kernel
- uname -r - release of kernel 
- uname -v - kernel build version 
- uname -m - displays machine type 32 or 64 bit
- uname -p - shows processor information
- uname -o - displays name of operating system
- uname -a - displays all info that uname command can show 
----------------------------------------------------------------------------------------------
- pwd- print currently working directory
- cd - change to home directory 
- cd -  -returns to last directory 
- cd ~  - goes to home directory of current logged in user
- cd ..  - go up one directory 
-------------------------------------------------------------------------------------------------
#### File and Directory Permissions 

- in file/s, x -> run full execute
- in directories, x -> list content of directory 

- 4-r - read
- 2-w - write
- 1-x - execute 

- rwx -> 421 = 7
- rx -> 41 = 5
- rw -> 42 = 6
- r -> 4 = 4
- w -> 2 = 2
- x -> 1 = 1

-files:
- 666 -> -rw-rw-rw - not very secure 
- 660 -> -rw-rw--- - more secure
- 664 -> -rw-rw-r - more secure
- 640 -> -rw-r--- - 2019 standard 

-directories:
- 777 -> -rwx-rwx-rwx
- 775 -> -rwx-rwx-rx
- 750 -> -rwx-r-x

- umask - variable you set to override default permissions on files and directories 

- default for file - 666
- default for directory - 777

- default umask permissions 
- file -> 666 - 026 = 640
- directories -> 777 - 027 = 750    
     
----------------------------------------------------------------------------------------------
- .bash_history - hidden file with logs of commands previously entered
- cat <file name> - prints content of a file on the screen 
- echo $HISTFILESIZE - displays how many lines of history to keep 
- echo $HISTCONTROL - modifies bash history behavior 
- TAB key - command competition 

---------------------------------------------------------------------------------------------------------
- less - view a text file with the ability to scroll through the pages of the file
- head - view the first 10 lines of a file
  - -n<number> - view the first <number> lines of a file specified
- tail - view the last 10 lines of a file
  - -n<number> - view the  last <number> lines of a file specified
  - -f - follow the text file as new data is written to it in real time
- cut - remove text from file and print specified fields to screen 
  - -d - specified delimiter to use
  - -f - specified which filed to print 
- sort - sorts content of file alphabetically based on first character in file
  - -n - sorts content of file numerically
- wc - word count, prints number of lines, words and characters in file 
  - -l - print number of lines in file
  - -w - print number of words in file

-------------------------------------------------------------------------------------------
- /etc/bashrc - system wide functions and aliases
- /etc/profiel -  system wide environment and startup programs used during login
- .bash_profile - set user specific shell environment preferences
- .bash_logout - when user logs out of login shell
- .bashrc - non login file that stores user specific functions and allies 
------------------------------------------------------------------------------------------------------------
- env - lists environmental variables of current logged in shell
- echo $VARIABLE - prints the value of VARIABLE to the screen 
- set - list all environment variables in alphabetical order
- VARIABLENAME=value - format for declaring new variable in bash
- export VARIABLE - exports variables and its value to shell
--------------------------------------------------------------------------------------

- sudo find / -name filename - displays file path 
- locate 'directory name criteria' - searches a local database of files and folders looking for items that match the search criteria 
- find 'directory name criteria' - search for files in a directory hierarchy
- whereis 'directory name criteria' - locate the binary, source, and manual page files for a command
- man 'command' - manual pages command, shows command and description of the command what id does 
- whatis 'command name' - short description of command and what it does
- apropos 'command name' - searches all manual pages and show description of command, used when don’t know full name of command 
- info 'command name' - displays info about command with links to other commands
---------------------------------------------------------------------------------------------------------------
#### Linux File System Hierarchy
- / - root of file system in Linux  
- bin - contains executable programs 
- boot -contains files necessary to boot the computer, kernel resides in boot
- dev- contains info for al devices, HD, USB, anything that connects to computer
- etc- contains configuration files for system services and configuration 
- home- contains user's files, directories and programs
- lib- library files with code that is shared with system applications 32bit
- lib64- library files with code that is shared with system applications 64bit
- media- contains info for CD and USB devices 
- mnt- contains other hard drives connected to the system 
- opt- software and add-on packages that aren't part of the default installation 
- proc- provides info for running Linux system 
- root- home directory for root user 
- sbin- location of system administrator tools and programs 
- srv- directory used for server applications 
- sys- info about hardware that is on the system 
- tmp- stores temporary data for applications 
- usr- has its own set of directory tree with sys docs, config files
- var- files with different size log, print and emails files
----------------------------------------------------------------------------------------------------------
absolute path - full path name to folder or file, starts at the root of the file system always begin with / 


relative path - defined as path related to the current working directory

put 

--------------------------------------------------------------

#### Mastering The Linux Command Line

- ctrl k - delete everything after the cursor
- ctrl u- deletes everything from cursor back
- ctrl w - deletes the last word of a sentence 
- tail <file> - shows lines of message 
- export PWD whatever - creates environment variable
- mkdir -p /custom/log - creates custom and log directories 
   - p allows for creation of multiple directories at once 
- grep - show the lines in a file that match a given pattern
  - -i - perform case-insensitive search
  - -v - return lines that do not contain the pattern 
  - -r - perform a recursive search
- | - pipe character, sends output of one command as input to another command, command1|command2
- grep <name of word you are searching for> <name of file you are searching in>, example grep hello test.sh
- grep [abcdefg] test - search for letter/s in parentheses 
- trap -  defines and activates handlers to be run when the shell receives signals or other special conditions.
- bash -x file.sh - debug bash script 

------------------------------------------------------------------------------------------------------------
#### Archives and Compression
- tar - manipulates archive files
  - -c - creates a new archive
  - -z - pass the archive through gzip compression
  - -j - pass the archive through bzip2
  - -f - file name of archive to create 
  - -x - extract and archive
  - -v - verbose output
- zip - creates a new compressed file
  - -r - recursively creates a compressed file of directory and its contents 
- unzip - extracts a zip archive
- gzip - create a gzip archive
- gunzip - exteract a gzip archive
- bzip2 - create a bzip2 archive
- bunzip2 - extract a bzip2 archive
---------------------------------------------------------------------------------------------------------
#### Install/Upgrade Terraform command line
- wget link of Terraform latest version
- unzip terraform_0.12.2._linux_amd64.zip.
- sudo mv terraform /usr/local/bin/
- brew upgrade terraform - OS X

------------------------------------------------------------------------------------------------------------
#### Install/Upgrade Packer command line
- wget link of Packer latest version
- unzip packer_1.4.1_linux_amd64.zip.
- sudo mv packer /usr/local/bin/
- brew upgrade packer - OS X
---------------------------------------------------------------------------------------------------------------

- How to check the kernel version and other system information of a Linux system?
  - uname -a
- How to see the current IP address on Linux?
  - ifconfig
  - ip a
- How to check for free disk space in Linux?
  - df -h shows disk space in human-readable format
- How to see if a Linux service is running?
  - service name status
- How to check the size of a directory in Linux?
  - du -h directory_name
- How to check for open ports in Linux?
  - netstat -l, -atu
  - lsof -i
- How to check Linux process information (CPU usage, memory, user information, etc.)?
  - top
- How to deal with mounts in Linux

----------------------------------------------------------------------------------------------------------

- curl   --header "Authorization: Bearer $TOKEN"   --header "Content-Type: application/vnd.api+json"   --request GET   https://app.terraform.io/api/v2/runs/run-VZBqtRxJs2Dqz5uq (your run id here) | jq - exports almost all TFE id's 
--------------------------------------------------------------------------------------------------------------

# Git branch in prompt for MAC
  
parse_git_branch() {
  git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}

export PS1="\u@\h \W\[\033[32m\]\$(parse_git_branch)\[\033[00m\] $ "

# import git autocompletion
[ -f /usr/local/etc/bash_completion.d/git-completion.bash ] && . /usr/local/etc/bash_completion.d/git-completion.bash

--------------------------------------------------------------------------------------------------------------