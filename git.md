# git

### The best GitHub workflow

- Create Github account, create repository
- use public and MIT license for the repo 
- generate `ssh key` from local computer and add it to GitHub 
- `ssh-keygen -t rsa` - command that creates `ssh key` in Ubuntu 
- `cat ~/.ssh/id_rsa.pub` - displays public key in terminal 
- `ls ~/.ssh/*pub` - list existing key in terminal
- clone repo to local pc 
- `git clone git@github.com:username/test.git`
- GitHub - user
- git - lcoal pc 
- in unix/linux there is no file extensions, it is used for reading/explaining to the person
- after copying repo to `git` create new branch
- `git checkout -b branchname` - always create new branch 
- do changes to the new branch like adding files, updating files, adding comments 
- after done with changes 
- `git add filename` - adds changes to the branch where we are working on
- `git commit -m "comment here"` - committing changes to to the branch where we are working
- `git push origin newllycreatedbranch` - pushes changes from git pc to org/github in the branch where we are working 
- above command creates PR - PR can be created only on the web interface 
- go to GitHub web interface and merge the PR
- `git pull origin master` - downloads committed changes on web (github) to the local git (pc)

---------------------------------------------------------------------------------------------------------------
### The best GitHub workflow with organization 

- create GitHub organization 
- create repo in the GitHub organization 
- fork organization repo to user repo -this way you have a copy of the organization repo to your user github 
- clone repo from your user to local pc - this way you have a copy of the organization repo to your pc 
- `git clone git@github.com:username/test.git`
- create a new branch (always create new branch) in your pc cloned repo
- `git checkout -b newbranch`
- do changes to the repo like creating new file/s or updating file/s 
- - after done with changes add the changes
- `git add newfilename/updatedfilename` - adds changes to the branch where we are working on
- `git commit -m "comment here"` - committing changes to to the branch where we are working
- `git push origin newllycreatedbranch` - pushes changes from git pc to org/github in the branch where we are working on
- above command creates PR - PR can be created only on the web interface 
- go to GitHub web interface and merge the PR
- `git pull origin master` downloads committed changes on web user (github) to the local git (pc) 
- `git remote add upstream (use https link of organization repo) https://github.com/nikorganization/test.git` - configuring remote to the organization repo so you can sync changes
- `git remote -v` -  verifying remote connection 
- upstream	https://github.com/nikorganization/test.git (fetch)
- upstream	https://github.com/nikorganization/test.git (push)
- `git checkout master` - before pulling changes from organization you change to master
- `git pull upstream master` - downloads the changes from org/repo to local pc
- `git push origin master` - pushes changes from local pc to user/repo

- origin always points to user/repo - https://github.com/username/test.git
- upstream points to org/repo -  https://github.com/nikorganization/test.git

--------------------------------------------------------------------------------------------------------------
### What is github raw.
- `github raw` button is for showing the markdown syntax for styling text in GitHub.

---------------------------------------------------------------------------------------------------------------
### What is github blame.

- `github blame` button is for viewing and tracking changes for a file or pull request.

---------------------------------------------------------------------------------------------------------
### What is github history. 

- `github history` button is for showing details about commits in a branch. 

-------------------------------------------------------------------------------------------------------------
`git push -u` - pushes only changes done to a file 

-------------------------------------------------------------------------------------------------------------

`git add .` -  stages new files and modifications, without deletions

`git add -u` -  stages modifications and deletions, without new files

`git add -A` is equivalent to `git add --all`

`git add -u` is equivalent to `git add --update`