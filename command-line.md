To Do:

ssh username@ipadress - to access remote system over secure shell 

ls - shows content of directory 
ls -a - shows content of directory plus files hidden with . in front 
when you have file or folder with . in from it is hidden 
ls -l - long listing with details like type, permission, etc.
when we see d in front of item it means directory
when we see - in ron of item it means regular file
ls -Sl sorts files from larger to smaller size
ls -l <directory name> - view directory by specifying name
ls <directory name> - view directory by specifying name
ls -R shows directory whitin directory 
ls -lt - sort by last time modified 

env - list all environment variables set for current shell environment
echo $PATH - displays content of PATH variable 
. - represents current directory 
.. - represents one directory up 
Linux is case sensitive 
./hello.sh - executes file
mv hello.sh bin - moves script hello.sh to bin directory 
whoami - shows username of curentlly log in user 
echo $LOGNAME - shows username of curentlly log in user 
sudo  
su <username> - changes to another user in the system 
su root - changes to root user in the system 
su -  logs in as root user 
reboot - reboots the system 
init 6  - reboot the system 
init 0 - shutdown or halt system 
hap and poweroff - shutdown or halt system
shutdown - shutdown system 
shutdown -h - halt system 
shutdown -r - reboot the system 
top - displays top runing processes near real tiem 
top and then h key sorts runing processes 
q key exits from top command 

uname - print name of kernel 
uname -s - print name of kernel
uname -r - release of kernel 
uname -v - kernel build version 
uname -m - displays machine type 32 or 64 bit
uname -p - shows processor information
uname -o - displays name of operating system
uname -a - dispalys all info that uname command can show 

pwd- print currently working directory
cd - change to home directory 
cd -  -returns to last directory 
cd ~  - goes to home directory of current logged in user
cd ..  - go up one directory 


.bash_history - hiden file with logs of commands previouslly entered
cat <file name> - prints content of a file on the screen 
echo $HISTFILESIZE - displays how many lines of history to keep 
echo $HISTCONTROL - modifies bash history behavior 
TAB key - command completition 

/etc/bashrc - system wide functions and alliases
/etc/profiel -  system wide environment and startup programs used during login
.bash_profile - set user specific shell environment preferences
.bash_logout - when suer logs out of login shell
.bashrc - non login file that stores user specific functions and allies 

env - lists environmental variables of curent logges in shell
echo $VARIABLE - prints teh value of VARIABLE to the screen 
set - list all enviroment variables in aphabetical order
VARIABLENAME=value - format for declaring new variable in bash
export VARIABLE - exports variables and its value to shell

ls *.txt - lists all files with .txt extension 
ls test* - lists all fiels that have teh name test in it 

locate <directory name criteria> - searches a local database of files and folders looking for itmes taht match teh search criteria 
find <directory name criteria> - 
whereis <directory name criteria> - 

man <command> - manual pages command, shows command and description of the command what id does 
what is <command> - short description of command and what it does
apropos <command> - searches all amuanl pages and show description of command, used when don’t know full name of command 

info <command> - displays info about comamnd with links to otehr commands

-------Linux File System Hierarchy------
/ - root of file system in Linux  
bin - contains executable programs 
boot -contains files necessary to boot the computer, kernel resides in boot
dev- contains info for al devices, HD, USB, anyting that conects to computer
etc- contains configuration files for system servcies and configuration 
home- contains user's files, directories and programs
lib- library files with code that is shared with system applications 32bit
lib64- library files with code that is shared with system applications 64bit
media- contains info for CD and USB devices 
mnt- contains otehr hard drives connected to the system 
opt- software and add-on packages that aren't part of the default installation 
proc- provides info for runing linux system 
root- home directory for root user 
sbin- location of system administrator tools and programs 
srv- directory used for server applications 
sys- info about hardware that is on teh system 
tmp- stores temporary data for applications 
usr- has its own set of directory tree with sys docs, config files
var- files with different size log, print and emails files

absolute path- full path name to folder or file, always begin with / 


relative path- 

put 

--------------------------------------------------------------

Mastering The Linux Command Line

ctrl k - delete everything after the cursor
ctrl u- deletes everything from cursor back
ctrl w - deletes the last word of a sentence 
ctrl l - clear screen except of working line

tail <file> - shows lines of message 

export PWD whatever - creates environment variable
mkdir -p /custom/log - creates custom and log directories 
                      -p allows for creation of multiple directories at once 
grep <name of word i am searching for> <name of file i am searching in>
example grep hello test
grep [abcdefg] test - search for letter/s in parenteces 
