# cicd

### Travis - continuous integration 

- travis-ci.org - continuous interrogation free tool, test code before it is pushed to production
- every time you do change in github travis will check the change for errors 
- never do changes on master branch, you need to create new branch for every change
- enable repo in travis, switch the button across the repo name so it becomes green 
- addd `.travis.yml` file to your repo by PR with test that pass
 - ```language: generic
dist: xenial
sudo: required
exit 0```
- 