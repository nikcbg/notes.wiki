# cicd

### Travis - continuous integration (CI)

- travis-ci.org - continuous interrogation free tool, test code before it is pushed to production
 - CI is like testing environment 
- every time you do change in github travis will check the change for errors 
- never do changes on master branch, you need to create new branch for every change
- enable repo in travis, switch the button across the repo name so it becomes green 
- add `.travis.yml` file to your repo by PR with test that pass, code below:
```
language: generic
dist: xenial
sudo: required
-script:
exit 0
```
- create new branch option and rename it with a feature name for example f-addTravisFile
- in real world there should be description on what this PR does NOT how it is done
- propose new change
- then create PR
- merge PR if test pass, its better to delete the branch after merging the PR
- 