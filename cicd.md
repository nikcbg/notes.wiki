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

### Creating setup release 

- github tag - special name of release,for example it can be every day on different features
- when you generate a tag you run special CI in travis
- if the special CI passes travis generates zip file and sends it to github ready for production 
- to do release on a repo you need to do complete steps
- first install travis command line 
 - `gem uninstall travis-cli`
 - `gem install travis`
- clone the repo you want to create release to your pc, repo needs to have the following files for this example: 
 - `.travis.yml` file with the below content:
  ```
     language: generic
     dist: xenial
     sudo: required
     script:
      - bash test.sh
```

 - `test.sh` file with the below content:
```
#!/usr/bin/env bash

out=$(bash ./hello.sh)

# we should check out == hello
if [ "${out}" == "hello" ];then
  echo "GOOD: test pass"
else
  echo "BAD: test fail"
  exit 1
fi
```

 - `hello.sh` file with the below content:
```
#!/usr/bin/env bash

echo hello
```
- once you you have the above 3 files and you clone the repo to your pc make sure you are in the`master` branch
- you can switch to the master branch with the command below:
 - `git checkout master` 
- after that run the following command:
 - `travis setup releases` - if you are typing your command make sure you type the `s` at the end
- the above command configures your `.travis.yml` file by adding couple of lines of code to the file and automatically generating secure key in the file. 
- after executing the `travis setup releases` command you need to follow the prompts and choose `yes` on all of them, you need to enter username and password for your GitHub account and type the name of the fiel you want to upload 
- after that yo need to edit `.travis.yml` file with the below command:
 - `vim .travis.yml` command will open the file in `vim` editor 
- once you open the file in the editor make sure:
 - to add `tags: true`
 - remove `branch:` 
- after those changes your `.travis.yml` file should look like this:

```
language: generic
dist: xenial
sudo: required
script:
- bash test.sh

deploy:
  provider: releases
  skip_cleanup: true
  api_key:
    secure: <automatically generated token by 'travis setup releases' command>
  file: hello.sh
  on:
    repo: nikcbg/travis5
    tag: true 
```

- after making those changes save the file by pressing the `esc` key and then typing `:wq` command
- after that type `git status` command which displays the state of the working branch which files have been changed
- next you execute `git add .travis.yml` command 
- next `git commit -m "change travis"` command 
- next `git push origin master` command 
- next you need to create new release in GitHub under the Release tab, you give it a name and version 
- then create a PR request so `travis CI` can run the test 
- after `travis CI` runs the test, it will automatically upload the release and file name in GitHub release tab
