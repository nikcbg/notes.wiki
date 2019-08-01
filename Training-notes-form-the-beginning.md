### Training notes from the beginning

simplicity
meaning of simple is un-untangled, not twisted together with something else 
reliability, near

Easy
at hand, near to our understanding, familiar 
 
Change 
analyze, impact, where to change 

Debugging 
reason about program 

Development Speed
easy gives early speed, ignoring complexity will slow you down in long run
 
benefits of simplicity 
easy of understanding, easy of change, easy debugging, flexibility 

making things easy 
become familiar by learning and trying, make things near by simplifying them

programming is not about typing is about thinking 

information is simple 

simplicity is choice 

simplify the problem before you start 

-----------------------------------------------------------------------------------------------------------------

ssh-keygen -t rsa     create ssh key, permission 0700 
cat ~/.ssh/id_rsa.pub     displays public key 

cd .ssh
ls
cat id_rsa.pub

in unix/linux there is no file extensions, it is used for reading/explaining for person 

-----------------------------------------------------------------------------------------------------------------

sudo cat /home/nikolay/.ssh/id_rsa.pub
git clone git@github.com:usrname/test1.git
git checkout -b newbranch
touch file1
git add file1
git commit -m file1
git remote -v
git push original master

--------------------------------------------------------------------------------------------------------

git clone git@github.com:usrname/test2.git  
nikolay@HP:~/Downloads/test2$ git checkout -b newbranch2
nikolay@HP:~/Downloads/test2$ touch file3
nikolay@HP:~/Downloads/test2$ git add file3
nikolay@HP:~/Downloads/test2$ git commit -m file3
nikolay@HP:~/Downloads/test2$ git config --global user.email "email"
nikolay@HP:~/Downloads/test2$ git config --global user.name "usrname"
nikolay@HP:~/Downloads/test2$ git remote -v
nikolay@HP:~/Downloads/test2$ git push origin newbranch2

----------------------------------------------------------------------------------------------------------

create repository     public- initialize public with mit license 
need to go to travis to test the code 
every time you do change in github     travis will check the change for errors 
never do changes on master repository, you need to create new branch for every change 

------------------------------------------------------------------------------------------------------------

travis-ci.org     continuous interrogation, test code before it is pushed to production 

read about .yml extension 
get familiar with bash syntax - need to read 

--------------------------------------------------------------------------------------------------------------- 

repo 
change pull request
enable new repo in travis
create pull request add min configuration file that always pass

-----------------------------------------------------------------------------------------------------------------

the best GitHub Workflow

1. user/repo master     readme and license,never change master, always create new branch(create new file)
2. enable repo in travis to sync
3. add /.travis.yml by pull request with a test that pass     choose create new branch option and rename it with a feature name f-addTravisFile,
in real world there should be description on what this PR does NOT how it is done,
then propose new change, then create pull request, then merge PR if test pass, if you want you can delete the branch, its better to delete ,
if something can be done in more than one way create a table with the steps how to do it in those different ways 
4.f-addHello.sh (in drop down)     add new branch, click create new file hello.sh,
 #!/usr/bin/env bash
echo hello, 
commit directly to the f-addHello.sh branch option, 
commit new, 
creating new file test.sh, 

-----------------------------------------------------------------------------------------------------------------

./hello.sh     runs application but we have no permissions so we need to use  bash hello.sh
bash hello.sh     run application with permission to run 

#!/usr/bin/env bash, 
out=$(bash hello.sh), 
#???, 
if [    $out    ==   hello   ] ; then, 
echo    Good test pass   , 
else, 
echo    BAD test fail   , 
exit 1, 
fi

-----------------------------------------------------------------------------------------

exit 0 - c
exit 1 or other number - 
$ - in shell want to see the value of a variable 
shell expansion and shell glob read about it 
single quote in shell is shell expansion and will print what is in the quote 
\ - tells shell that it is not a special character after the the \
$$- special character represent number of current processes 
Linux will run every new command in new process for security, child process cannot modify parent process and variables 
read what export command do in shell     export is exporting variable to child process 

---------------------------------------------------------------------------------------------------------------


					4.10.2018
			    The best GitHub Workflow 


1.Fork from organization repo to user repo
2. git clone    ssh link here    - clone from user/github to local pc/git
3.git checkout -b    new branch name    - creates new branch 
4. do changes     like add or update files, comments
5.git add    file name       adds changes to the branch where we are working
6.git commit -m file     committing changes to to the branch where we are working
7.git push upstream master     pushes changes from git pc to org/github in the branch where we are working 
8.create PR, PR can be created only on the web interface 
9.merge PR
10.git pull     downloads committed changes on web (github) to the local git (pc)
	git remote -v 
10.a. git remote add upstream    use https link of organization repo 
	git remote -v
origin	git@github.com:usrname/test.git (fetch)
origin	git@github.com:usrname/test.git (push)
upstream	https://github.com/orgname/test.git (fetch)
upstream	https://github.com/orgname/test.git (push)
10.b git checkout master- before pull so you change to master before pulling changes 
11. git pull upstream master     downloads the changes from org/repo to local pc
12. git push origin master     pushes changes from local pc to user/repo

fork in github - is copying organization github repo to your (user) github repo 
origin always points to user/repo, 
upstream points to org/repo https://github.com/orgname/school.git


----------------------------------------------------------------------------------------------------------------

language: generic
dist: xenial
sudo: required
script:
- exit 0
			

Hello.sh
#!/usr/bin/env bash
echo hello
 

Test,sh
#!/usr/bin/env bash
out=$(bash ./hello.sh)
# we should check out == hello
if [ "${out}" == "hello" ];then
echo "GOOD: test pass"
else
echo "BAD: test fail"
exit 1
fi


./file.sh requires  +x to be set
bash ./file.sh doesn’t




1.repo
2. new branch
3. change commit
4.push
5.push request 





			5.10.2018

CI is like testing environment 

github tag     special name of release, can be every day on different features
 
when you generate a tag you run special CI in travis, if the special CI passes travis generates zip file and sends it to github ready for production 

Packer tool builds VM machines, containers, images, instances 

Kitchen toll framework to write test  

Inspect toll framework for inspect tests  



repo structure 

readme 
license 
ops/
test/
.travis.yml
[packer]
[test-packer]
vagrantfile


you should be in packer folder/directory to be able to execute packer build command 

for Monday 

Xenial64
nginx64
mysql64
need to send github repo link for above, 3 separate repos for each machine 

sudo apt-get install packer
cd Downloads/
/Downloads$ cd packer-xenial64/
/Downloads/packer-xenial64$ ls
packer build template.json

cd Downloads
 mkdir xenial64
cd xenial64
vagrant init -m usrname/xenial64 
vagrant 
upvagrant

08.10.2018

vagrant 
  370  sudo apt-get packer
  371  sudo apt-get install packer
  372  cd Downloads/~
  373  cd Downloads/
  374  ls
  375  unzip packer_1.3.1_linux_amd64
  376  sudo mv packer /usr/local/bin/
  377  packer version
  
  
  
  381  ls
  382  cd packer-xenial64/
  383  ls
  384  packer build template.json
  385  ls
  390  cd Downloads
  391  mkdir xenial64
  392  cd xenial64
  394  vagrant init -m usrname/xenial64 
  395  vagrant up

 




ls -1     shows structure 

ls test/
ls test/integration/
ls test/integration/default 
ls test/integration/default/check_pkg.rb


inspect - test vm, it is OS independent 
kitchen - creates environment and executes test  and then destroys the environment 

efficiency/speed
interactive systems     latency affects users behavior 
speed is important 
premature optimization is the root of all evil 
efficiency and speed matters 
portability 
toolability, refactoring 
consistency 
interfaces 



terraform you tell it the desired state, .tf extension file for terraform project
terraform code is imperative not declarative, TF by default it creates all servers and infrastructure in parallel at the same time
in TF project file you can define resources and they have properties, 


1.TF project you have resources(banana), that name doesn't go to provider AWS (it is for our explanation and it stays local to terraform) 
2.then you have providers (AWS EC2),
3.properties     name of VM machine in AWS for example, transfer over to provider AWS, not local to terraform 

terraform init
terraform fmt     will format terraform code 
terraform plan 
terraform apply
terraform destroy 
terraform apply
export TF_VAR_github_token= token from github 
curl -sI https:/dfdgfdgfg     status of certain code in webpage

some properties of the object can be modify and some cannot be modified 


kitchen + driver(vagrant, terraform, docker) + test     creates infrastructure and test it 

kitchen-vagrant 

kitchen-terraform 

kitchen-docker 

kitchen-amazonec2

we can create module terraform that has a lot of code, simplifying code 


--------------------------------------------------------------------------

ssh username@ipadress - to access remote system over secure shell 

ls - shows content of directory 
when you have fiel or folder wils -a - shows content of directory plus files hiden with . in front 
th . in from it is hiden 
ls -l - long listing with details like type, persmission, etc.
when we see d in front of item it means directory
when we see - in ron of item it means regular file
ls -Sl sorts files from larger to smaller size
ls -l <directory name> - view directory by specifying name
ls <directory name> - view directory by specifying name
ls -R shows directory whithin directory 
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
su <username> - changes to anotehr user in the system 
su root - changes to root user in teh system 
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

/etc/bashrc - system wide functions and aliases
/etc/profiel -  system wide environment and startup programs used during login
.bash_profile - set user specific shell environment preferences
.bash_logout - when user logs out of login shell
.bashrc - non login file that stores user specific functions and allies 

env - lists environmental variables of current logged in shell
echo $VARIABLE - prints teh value of VARIABLE to the screen 
set - list all enviroment variables in aphabetical order
VARIABLENAME=value - format for declaring new variable in bash
export VARIABLE - exports variables and its value to shell

ls *.txt - lists all files with .txt extension 
ls test* - lists all fiels that have the name test in it 

locate <directory name criteria> - searches a local database of files and folders looking for itmes taht match the search criteria 
find <directory name criteria> - 
whereis <directory name criteria> - 

man <command> - manual pages command, shows command and description of the command what id does 
whatis <command> - short description of command and what it does
apropos <command> - searches all amuanl pages and show description of command, used when don’t know full name of command 









