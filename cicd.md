# cicd

### Continuous Integration

The article talks about continuous integration (CI), which is a software development practice for group of developers that submit their work once a day or multiple times a day  for error checking. The author suggests that even though CI is a practice and there is no need for a particular tool, it is useful to use CI server which comes as open source and commercial.

Next the author talks about how CI works and how to use source code control system. Source control system is a repository that keeps the source code of a project. That source code can be copied to the local machine/s of developer/s and it can be changed as need it. 

After changes are done, the code can be submitted to the repository. Before submitting changes to the code repository we need to update our working copy of the code to the one in the repository because other developer/s may have submitted changes already. Once we submit the code and if there is no errors, we can update the repository with our changes. 

All this results in software that has less errors and it works the way it suppose to work. Also developer/s can find and fix errors faster. 

It is very important to have source code control system since there is multiple people doing multiple changes at any given time. Source code control system should be known to all the people that use it and everything that is needed for a project should be put in the source code control system repository. 

Source code control systems have a feature that allows developers to create multiple branches which is useful when having different change submissions from different developers. A good practice is to have low number of branches.

Software development has many tasks that needs to be done before making the source code working system. Some of those tasks are code compilation, file relocation, database schemes and so on. All those tasks should be automated so we can save time, avoid mistakes and do faster tests of the source code.

When source code is compiled, it might be running but it does not mean it is doing what it suppose to be doing. Good practice to find software bugs is to run automated tests when we compile the source code. Those automated tests find bugs very quickly and efficiently. Automated tests can’t find all the code bugs but are very useful and they are able to find many of the code bugs.

Before developers commit changes to the main branch, they need to update the changes on their local machine and if the automated test passes then they can commit the changes to the main branch. Usually developers commit changes very often, sometime couple of times a day. 

Sometime when commuting changes there are problems and it is very important to find those problems quickly and fix them quickly.  There is a general rule that developers should commit at least once a day  or more often to the main branch. Often commits requires developers to submit their code in small pieces which allows them to easily find errors and fix them faster.

There are two approaches when committing builds, one is manual build and the second one is continues integration server. The manual build is a simple approach where the developer starts the build on an integration machine and watches the progress of the build. If the build is successful, the developer can commit the changes to main branch.

With continues integration approach everything is done automatically. When a developer commits to the repository the CI server automatically checks the source code, starts the build and notifies the developer what are the results of the build. 

If a built that’s committed to the mainline fails it needs to be fixed immediately, because the main idea of CI is to have error free mainline. Usually the fastest way to fix the build is to go back to the last known working build. 

Continues integration builds should not take long time. Builds that take an hour are considered unreasonable and the usual time should be around ten minutes. 

To reduce the build time and speed up the testing process, developers have introduced deployment pipeline. Deployment pipeline allows for multiple builds at the same time. The first build is called commit build which is used when someone commits to the main line. If the commit build passes that allows other developers to work on the source code.

Also the deployment pipeline can be divided into two stages. The first stage run mostly local unit test without database involvement and those tests run pretty fast. The second stage different type of test that involve the database and usually take couple of hours to run. 

It is very important to run all test in a test environment that is as close as possible to the production environment. We need to use the same hardware, database, operation system, IP addresses, ports and so on. 

Sometimes testing environments are very expensive to duplicate but we should try to duplicate production with testing environment as much as possible so we can avoid issues when deploying in production. 

Using virtualization allows for faster and easier set up of testing environments. Virtual machines allows to run multiple tests on a single machine or run multiple machines in network using single hardware. 

When developing a software it is very important to know what you are building and how to build it. To make things easier developers should have the latest executable and be able to run them and see what prior changes have been made.

Very important part of continues integration is communication where everyone involved in the project can see current state of the project and the changes that are made. The state of the mainline build is the most important part of the communication process. 

Developers use green and red lights to display the state of the mainline build. When the build has a green light it means that there are no issues if the light is red than there are issues. Some CI servers web pages offer the option to see who is doing a build and what changes are they are doing. They can also display a history of changes and see the status of the project.

We can automate CI by running scripts that deploy applications to the testing environment automatically. If the tests pass with no issues we can use the same scripts to deploy the application into production environment. These automation deployments makes it faster, less errors and cheap to deploy applications both in testing and production environments. 

One of the biggest benefits of CI is reducing the errors and the risk of software development process. With CI developers can see at what stage of the project they are, what pieces of the software work and what don’t work and how many issues are there. 

CI doesn’t eliminate the errors of software development project but allows developers to find them and resolve them faster and easier. This allows for faster deployment and customers get new features more rapidly. This way the collaboration between developers and customers is more successful and efficient. 

To be able to implement CI we need to consider the nature of our environment and the needs of the development team. All of the code needs to be in source control system so it is easier track the changes committed to the mainline. Then we need to introduce automated testing and find the areas where things break and fix those areas. It is also good idea to get someone who is familiar with CI if we do not have much of experience with CI.

---------------------------------------------------------------------------------------------------------------
### Blue-Green Deployment

The article is about blue-green automated deployment process and all the benefits and drawbacks of it. The blue-green deployment approach allows for having two production environments that are as identical as possible. 

For example if one of the environments lets called it blue is live and we need to do new release of a software we do it on the second environment lets call it green. If everything works as expected on the green environment then we make it live and make the blue environment idle.

The blue-green deployment method is also very fast way to rollback to the blue environment if anything goes wrong with the green one. 

If for example you have the green environment live, you can use the blue environment for staging and testing for next deployment. Once you are ready for your next deployment you switch from green to blue. This way both environments are cycling between previous version, live and next version. 

A big advantage of this approach is that you have two easily switchable environments and you test your disaster recovery every time you do a new release.

The blue-green approach is been known for long time but it is not used very often.

-----------------------------------------------------------------------------------------------------------
### Continuous Delivery vs Continuous Deployment

The article is about the difference between continuous delivery and continuous deployment. 

According to the article continuous deployment is deploying every software change that passes automate tests. 

Continuous delivery is the process in which the business organization has has a control over IT in the release schedule. Continuous delivery also make sure that the software can be released extremely fast at any given time through automated process.

With continuous delivery approach developers are more engaged with the development cycle. They need to make sure that the code is working in production not only when it passes QA tests. 

Before doing continues delivery developers need to make sure that all tests have passed and the release is delivering business value. 

Developers can use the blue-green approach before releasing their software to the customer/s by testing the software in environment identical to production.

--------------------------------------------------------------------------------------------------------------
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
    tags: true 
```

- after making those changes save the file by pressing the `esc` key and then typing `:wq` command
- after that type `git status` command which displays the state of the working branch which files have been changed
- next you execute `git add .travis.yml` command 
- next `git commit -m "change travis"` command 
- next `git push origin master` command 
- next you need to create new release in GitHub under the Release tab, you give it a name and version it will automatically upload the file name in GitHub. 