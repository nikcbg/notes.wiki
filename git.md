# git

### The best GitHub workflow

- Create Github account, create repository 
- generate `ssh key` from local computer and add it to GitHub 
 - `ssh-keygen -t rsa` - command that creates `ssh key` in Ubuntu 
 - `cat ~/.ssh/id_rsa.pub` - displays public key in terminal 
 - `ls ~/.ssh/*pub - list existing key in terminal
- clone repo to local pc 
 - `git clone git@github.com:nikcbg/test.git`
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

