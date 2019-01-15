# packer

### What is JSON?
The article is about what is JavaScript Object Notation (JSON), why is it important and how to use JSON in project. The article also discuses a JSON projects that loads photos without requiring page refresh. 

JSON is a way to store data in human readable format which data is organized in logical way. With JSON you can pass data between apps, pages, from server to client and client to server. Below is a simple example of how you store data in JSON:

```insttalled
var henry = {
	“age” : “24”,
	“hometown” : “Missoula, MT”,
	“gender” : “male”
};
```

In the example above there is an object with a variable called “jason” and the variable values enclosed in curly braces. The property of the variable is in the format "name" : "value", for example "age" : "24" and each property is separated by comma. To access the data in the variable “jason” we can call the name of the property we want by using the example below:

```
document.write(‘Henry is ‘ henry.age); // Output: Henry is 24
document.write(‘Hinsttalledenry is ‘ henry.gender); //Output: Henry is male
```

You can also store JSON data in arrays by enclosing multiple objects in square brackets. To nest data in JSON you can nest the objects and you can store as much data as you want. 
JSON is important because it allows for fast and asynchronous processing of data. For example in websites JSON is useful because it does not delay page rending (when displaying page images and text) and there is no need for page to refresh. 

Also JSON has an advantage when you want to load RSS feed to a website and if the request comes from a different domain, JSON uses method called JSONP that uses callback function that sends data to the domain that is different form ours.

JSON can be loaded into a web application for example by using `$.ajax()` method in jQuery library. For example you can load photos from Flickr using jQuery by creating AJAX (set of web development technologies) request, then processing JSON data and at the end we create function that  pulls photos form Fliclr stream without page refresh.

JSON is mainly used to transmit data between server and web application, it is portable and can be integrated with other languages different than JavaScript. JSON is alternative to XML data format and it is preferred because  of its lightweight and portability. 
-----------------------------------------------------------------------------------------------------

### packer repo structure 

```
readme 
license 
ops/
test/
.travis.yml
[packer]
[test-packer]
vagrantfile
```
- `packer` tool builds VM machines, containers, images, instances.
- `kitchen` tool framework to write test.
- `inspect` tool framework for inspect tests.
- you should be in `packer` folder/directory to be able to execute `packer` commands.

----------------------------------------------------------------------------------------------------------
# packer_AWS

### Purpose of the repository 
- The repository creates Ubuntu box in AWS with `nginx` installed.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`template.json` | template with code for `packer` tool to create AWS image and installs `nginx`.

### How to use this repository. 
- Install `packer` by following this [instructions](https://www.packer.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/packer_AWS.git`.
- Go to the cloned repo on your computer: `cd packer_AWS`.

### Creating and configuring the AWS box.
### Note: NEVER make your AWS access keys public so you can prevent your account been compromised.
- To be able to connect to your AWS account without compromising your credentials you need to use environment variables.
- You need to get your secret access and access keys form your AWS account, you can follow this [instructions](https://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html)
- Execute `export AWS_ACCESS_KEY_ID=your_access_key_here` 
- Execute `export AWS_SECRET_ACCESS_KEY=your_secret_access_key_here` 
- Execute `packer validate template.json` to validate the template.
- Execute `packer build template.json` to start building the AWS image, successful build output will display the following:
```
==> amazon-ebs: Waiting for AMI to become ready...
==> amazon-ebs: Terminating the source AWS instance...
==> amazon-ebs: Cleaning up any extra volumes...
==> amazon-ebs: No volumes to clean up, skipping
==> amazon-ebs: Deleting temporary security group...
==> amazon-ebs: Deleting temporary keypair...
Build 'amazon-ebs' finished.

==> Builds finished. The artifacts of successful builds are:
--> amazon-ebs: AMIs were created:
us-east-2: ami-0a0b0c0d0e0f0 (note this ami is made up for security purposes, you shoudl see your real ami here)

```
- Once the box is ready you need to set up your testing environment.


### TO DO:
- Check if `nginx` server is installed and running. 



----------------------------------------------------------------------------------------------------

# kitchen_packer_nginx64

### Purpose of the project
- The repository should have the minimal code for creating Ubuntu xenial64 box with `packer` and should also install `nginx`.

#### List of files in the project

File name | File description
----------|--------------------------------------------------
`http/preseed.cfg` | script that installs Ubuntu.
`scripts/provision.sh` | script that installs `nginx`.
`template.json` | template with code for `packer` to create the image we want.
`test/integration/default/check_pkg.rb` | script needed by `kitchen` to check if `nginx` is installed. 
`.gitignore` | which files and directories to ignore.
`.kitchen.yml` | configuration file for kitchen test framework.
`Gemfile` | used for `ruby` dependencies.

### How to use this repository.
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/docs/installation/).
- Install `packer` by following this [instructions](https://www.packer.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/kitchen_packer_nginx64.git`.
- Go to the cloned repo on your computer: `cd kitchen_packer_nginx64`.
- Execute `packer validate template.json` to validates `template.json` file, after executing the command it should return `Template validated successfully` message. 
- Execute `packer build template.json`  to start building the virtual machine you need to run your tests on. 
- After that you should see this message `nginx64_2-vbox: 'virtualbox' provider box: nginx64_2-vbox.box` which means that the VM box was created successfully.
- Execute `vagrant box list` to see the list of `vagrant` boxes.
- Execute `vagrant box add --name nginx64_2 nginx64_2-vbox.box`  to add the newly created `packer` box. 
- Execute `vagrant init nginx64_2` to create Vagrantfile if one doesn't already exist.  
- Execute `vagrant up` command to power up the VM.
- Execute `vagrant ssh` to log in to the VM.
- Execute `service nginx status` to see if `nginx` web server is installed and runing. 
- Execute `exit` to exit the VM to test with `kitchen`.

### Setting up `ruby` environment on Ubuntu 18.04 instructions:
- Before testing with `kitchen` you need to install and prepare `ruby` environment.
- Execute `sudo apt update` to update the packages on your Ubuntu computer. 
- Execute `sudo apt install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm5 libgdbm-dev` to install `ruby` dependencies.
- Execute `wget -q https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-installer -O- | bash` to download and install `rbenv` environment
- Execute `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile` to change your `~/.bashrc` file to use `ruby` command line utility 
- Execute `echo 'eval "$(rbenv init -)"' >> ~/.bashrc` so `rbenv` loads automatically.
- Execute `source ~/.bash_profile` to reload `bash` profile.
- Execute `type rbenv` command to verify that `rbenv` is set up properly, the output will display the following:
```
rbenv is a function
rbenv ()
{
    local command;
    command="${1:-}";
    if [ "$#" -gt 0 ]; then
        shift;
    fi;
    case "$command" in
        rehash | shell)
            eval "$(rbenv "sh-$command" "$@")"
        ;;
        *)
            command rbenv "$command" "$@"
        ;;
    esac
}
```

- Execute `rbenv install 2.5.3` to install `ruby 2.5.3` version.
- Execute `rbenv local 2.5.3` to set the default version of `ruby` to your local directory.
- Execute `rbenv -v` to make sure `ruby` is installed and you have the correct version.
- Execute `gem install bundler` to install `gem`whuch is package manager for `ruby`, the output will display the following:


### Commands needed to test with `kitchen`

Command execution | Command description
------------------|---------------------------------------------
`bundle exec kitchen list` | to list `kitchen` instances.
`bundle exec kitchen converge` | to create `kitchen` environment.
`bundle exec kitchen verify` | command to execute `kitchen` test.
`bundle exec kitchen destroy` | to destroy `kitchen` environment.
`bundle exec kitchen test` | to automatically build, test and destroy `kitchen` environment.


--------------------------------------------------------------------------------------------------------

# packer_redis64 Project

### Purpose of the project
- The project should have the minimal code for creating `redis server` box with `Packer`.

#### List of files in the repository

- `http/preseed.cfg` - script that installs Ubuntu.
- `scripts/provision.sh` - script that installs `redis-server`.
- `template.json` - template with code for `packer` to create the image we want.
- `test/integration/default/check_pkg.rb` - script need by `kitchen` to check if `redis-server` is installed. 
- `test/integration/default/gen.sh` - script need by `kitchen` to check if `redis-server` is installed. 
- `.gitignore` - which files and directories to ignore.
- `.kitchen.yml` - testing framework used by `ruby`.
- `Gemfile` - used for `ruby` dependencies.

### How to use this project.
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/docs/installation/).
- Install `packer` by following this [instructions](https://www.packer.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/packer_redis64.git`.
- Go to the cloned repo on your computer: `cd packer_redis64`.
- Execute `packer validate template.json` to validates `template.json` file, after executing the command it should return `Template validated successfully` message. 
- Execute `packer build template.json`  to start building the virtual machine you need to run your tests on. 
- After that you should see this message `redis64-vbox: 'virtualbox' provider box: redis64-vbox.box` which means that the VM box was created successfully.
- Execute `vagrant box list` to see the list of `vagrant` boxes.
- Execute `vagrant box add --name redis64 redis64-vbox.box` to add the newly created `packer` box. 
- Execute `vagrant init redis64` to create Vagrantfile if one doesn't already exist.  
- Execute `vagrant up` command to power up the VM.
- Execute `vagrant ssh` to log in to the VM.
- Execute `redis-cli info server` to see if `redis` server is installed and runing, the output will display the following:
```
# Server
redis_version:3.0.6
redis_git_sha1:00000000
redis_git_dirty:0
redis_build_id:687a2a319020fa42
redis_mode:standalone
os:Linux 4.4.0-62-generic x86_64
arch_bits:64
multiplexing_api:epoll
gcc_version:5.3.1
process_id:776
run_id:413251117d490b0e65c1eea6df7d0b4624c71c2e
tcp_port:6379
uptime_in_seconds:1502
uptime_in_days:0
hz:10
lru_clock:15975610
config_file:/etc/redis/redis.conf
```
- Execute `exit` to exit the VM and start testing with `kitchen`.

### Setting up `ruby` environment on Ubuntu 18.04 instructions:
- Before testing with `kitchen` you need to install and prepare `ruby` environment.
- Execute `sudo apt update` to update the packages on your Ubuntu computer. 
- Execute `sudo apt install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm5 libgdbm-dev` to install `ruby` dependencies.
- Execute `wget -q https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-installer -O- | bash` to download and install `rbenv` environment
- Execute `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile` to change your `~/.bashrc` file to use `ruby` command line utility 
- Execute `echo 'eval "$(rbenv init -)"' >> ~/.bashrc` so `rbenv` loads automatically.
- Execute `source ~/.bash_profile` to reload `bash` profile.
- Execute `type rbenv` command to verify that `rbenv` is set up properly, the output will display the following:
```
rbenv is a function
rbenv ()
{
    local command;
    command="${1:-}";
    if [ "$#" -gt 0 ]; then
        shift;
    fi;
    case "$command" in
        rehash | shell)
            eval "$(rbenv "sh-$command" "$@")"
        ;;
        *)
            command rbenv "$command" "$@"
        ;;
    esac
}
```

- Execute `rbenv install 2.5.3` to install `ruby 2.5.3` version.
- Execute `rbenv local 2.5.3` to set the default version of `ruby` to your local directory.
- Execute `rbenv -v` to make sure `ruby` is installed and you have the correct version.
- Execute `gem install bundler` to install `gem` which is package manager for `ruby`, the output will display the following:
```
Successfully installed bundler-1.17.1
1 gem installed
```

### Commands needed to test with `kitchen`.
- Execute `bundle exec kitchen list` to list `kitchen` instances.
- Execute `bundle exec kitchen converge` to create `kitchen` environment.
- Execute `bundle exec kitchen verify` command to execute `kitchen` test.
- Execute `bundle exec kitchen destroy` to destroy `kitchen` environment.
- Execute `bundle exec kitchen test` to automatically build, test and destroy `kitchen` environment.

-------------------------------------------------------------------------------------------------------------

# packer_mysql64 Project

### Purpose of the project 
- The project is to create a repository with instructions on how to use it, description of files in the repository, instructions on how to create a test environment and how to run test in that environment.   
- The repo creates Ubuntu box with `packer` tool and then installs `mysql` on it.
- I am using another repository as a template [packer_redis64](https://github.com/nikcbg/packer_redis64), which repo has the same purpose and structure. The only difference is what it is getting installed.
### Getting started with the new repo and structure.
- First you need to create a new repo and add the folders and files from the template repo to the new repo.
- If you don't know how to create repo and add files to it follow this [instructions](https://github.com/nikcbg/notes/wiki/git#the-best-github-workflow) on the best GitHub workflow. 
- I had to modify the following files from the repo I am using as template to complete my task:
 - `provision.sh` file - modified `apt-get -y install redis-server` to `apt-get -y install sql-server`
 - `check_pkg.rb` file - modified `describe package('redis-server')` to describe package('mysql-server')
 - `.kitchen.yml` file - modified `- name: vbox/redis64` to `- name: vbox/mysql64` and `box: redis64` to `box: mysql64`
 - `template.json` file - modify `"name": "nikcbg/redis64",` to `"name": "nikcbg/sql64",` and `"build_name": "redis64",` to `"build_name": "mysql64",`

### Files you should have in your new repo and their purpose:
- `http/preseed.cfg` - script that installs Ubuntu.
- `scripts/provision.sh` - script that installs `mysql`.
- `template.json` - template with code for `packer` to create the image we want.
- `test/integration/default/check_pkg.rb` - script needed by `kitchen` to check if `mysql` is installed. 
- `test/integration/default/gen.sh` - script needed by `kitchen` to check if `mysql` is installed. 
- `.gitignore` - which files and directories to ignore.
- `.kitchen.yml` - testing framework used by `ruby`.
- `Gemfile` - used for `ruby` dependencies.
### Installing the necessary software/tools:
- After modifying and creating all the folders and files in the new repo by following the structure of the template repo you need to install the below 3 software/tools to be able to complete the task:
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/docs/installation/).
- Install `packer` by following this [instructions](https://www.packer.io/intro/getting-started/install.html). 
### Creating and configure the test machine:
- After you done go to the cloned repo on your computer: `cd packer_mysql64`.
- Execute `packer validate template.json` to validates `template.json` file, after executing the command it should return `Template validated successfully` message. 
- Execute `packer build template.json`  to start building the Ubuntu virtual machine where you need to run your tests. 
- After that you should see this message `mysql64-vbox: 'virtualbox' provider box: mysql64-vbox.box` which means that the VM box was created successfully.
- Execute `vagrant box list` to see the list of `vagrant` boxes.
- Execute `vagrant box add --name mysql64 mysql64-vbox.box` to add the newly created `packer` box. 
- Execute `vagrant init mysql64` to create Vagrantfile if one doesn't already exist.  
- Execute `vagrant up` command to power up the VM.
- Execute `vagrant ssh` to log in to the VM.
- Execute `sudo service mysql status` to see if `mysql` server is installed and ruining, the output will display the following:
```
mysql.service - MySQL Community Server
   Loaded: loaded (/lib/systemd/system/mysql.service; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2018-11-20 11:36:07 UTC; 25min ago
  Process: 778 ExecStartPost=/usr/share/mysql/mysql-systemd-start post (code=exited, status=0/SUCCESS)
  Process: 753 ExecStartPre=/usr/share/mysql/mysql-systemd-start pre (code=exited, status=0/SUCCESS)
 Main PID: 777 (mysqld)
   CGroup: /system.slice/mysql.service
           └─777 /usr/sbin/mysqld
```
- Execute `exit` to exit the VM and start testing with `kitchen`.
### Create `ruby` testing environment on Ubuntu 18.04 before testing with `kitchen`:
- Execute `sudo apt update` to update the packages on your Ubuntu computer. 
- Execute `sudo apt install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm5 libgdbm-dev` to install `ruby` dependencies.
- Execute `wget -q https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-installer -O- | bash` to download and install `rbenv` environment
- Execute `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile` to change your `~/.bashrc` file to use `ruby` command line utility. 
- Execute `echo 'eval "$(rbenv init -)"' >> ~/.bashrc` so `rbenv` loads automatically.
- Execute `source ~/.bash_profile` to reload `bash` profile.
- Execute `type rbenv` command to verify that `rbenv` is set up properly, the output will display the following:
```
rbenv is a function
rbenv ()
{
    local command;
    command="${1:-}";
    if [ "$#" -gt 0 ]; then
        shift;
    fi;
    case "$command" in
        rehash | shell)
            eval "$(rbenv "sh-$command" "$@")"
        ;;
        *)
            command rbenv "$command" "$@"
        ;;
    esac
}
```

- Execute `rbenv install 2.5.3` to install `ruby 2.5.3` version.
- Execute `rbenv local 2.5.3` to set the default version of `ruby` to your local directory.
- Execute `rbenv -v` to make sure `ruby` is installed and you have the correct version.
- Execute `gem install bundler` to install `gem` which is package manager for `ruby`, the output will display the following:
```
Successfully installed bundler-1.17.1
1 gem installed
```

### `kitchen` commands needed to build, test and destroy our testing environment:
- Execute `bundle exec kitchen list` to list `kitchen` instances.
- Execute `bundle exec kitchen converge` to create `kitchen` environment.
- Execute `bundle exec kitchen verify` command to execute `kitchen` test.
- Execute `bundle exec kitchen destroy` to destroy `kitchen` environment.
- Execute `bundle exec kitchen test` to automatically build, test and destroy `kitchen` environment.

------------------------------------------------------------------------------------------------------

# docker_nginx Project 

### Purpose of the Project
- The repository creates Ubuntu-xenial box and inside the Ubuntu box we create `docker` image with `nginx` installed.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`scripts/provision.sh` | script that installs Ubuntu-xenial.
`.gitignore` | which files and directories to ignore in the repository.
`Vagrantfile` | file with sript that isntalls `docker` and `packer` on the Ubuntu-xenial VM.
`template.json` | template with code for `packer` tool to create `docker` image and install `nginx`.
`test/integration/default/check_pkg.rb` | script needed by kitchen to check if `nginx` is installed.
`.kitchen.yml` | configuration file for `kitchen`.
`Gemfile` | used for ruby dependencies.

### How to use this project.
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/docs/installation/).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/docker_nginx.git`.
- Go to the cloned repo on your computer: `cd docker_nginx`.
- After that execute the commands in the table below.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`vagrant up` | to power up the xenial VM.
`vagrant ssh` | to log in to the xenial VM.

- You need to be logged into your VM (`vagrant ssh`) for the purpose of the project to build the `docker` image  with `packer` and run `kitchen` tests.
- Execute `packer -v` to make sure `packer` is installed and check its version, the output will display the following:

```
1.3.2
```

- Execute `docker -v` to see make sure `docker` is isntalled and check its version, the output will display the following:

```
Docker version 17.03.2-ce, build f5ec1e2
```

- After you login to the VM execute `cd /vagrant` to work in the `vagrant` directory.

### Creating and configuring the `docker` image.
- Execute `packer validate template.json` to validate the template.
- Execute `packer build template.json` to start building the `docker` image, successful build output will display the following:
```
Build 'docker' finished.

==> Builds finished. The artifacts of successful builds are:
--> docker: Imported Docker image: sha256:3c16e873e8e57727da17d55f35642d6f4428e2f9bacc3b9b72f97f5150f39301
--> docker: Imported Docker image: nginx:0.1
```
-Once the image is ready you need to set up your testing environment. The testing environment have to be set up on the Ubuntu-xenial VM where you build the `docker` image.

### Setting up `ruby` testing environment on Ubuntu 16.04 instructions:

- Execute `sudo apt update` to update the packages on your Ubuntu VM.
- Execute `sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev` to install `ruby` dependencies.
- Execute `git clone https://github.com/rbenv/rbenv.git ~/.rbenv` to clone `rbenv` repo. 
- Execute `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc` to change your `~/.bashrc` file to use `ruby` command line utility
- Execute `echo 'eval "$(rbenv init -)"' >> ~/.bashrc` so `rbenv` loads automatically.
- Execute `source ~/.bashrc` to reload `bash` profile.
- Execute `type rbenv` command to verify that `rbenv` is set up properly, the output will display the following:

```
rbenv is a function
rbenv () 
{ 
    typeset command;
    command="$1";
    if [ "$#" -gt 0 ]; then
        shift;
    fi;
    case "$command" in 
        rehash | shell)
            eval `rbenv "sh-$command" "$@"`
        ;;
        *)
            command rbenv "$command" "$@"
        ;;
    esac
}
```
- Next execute the commands in teh table below:

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`rbenv install 2.3.1` | to install `ruby 2.3.1` version.
`rbenv local 2.3.1` | to set the default version of `ruby` to your local directory.
`rbenv -v` |to make sure `ruby` is installed and you have the correct version.
`gem install bundler` | to install `gem` which is package manager for `ruby`.

- After this we should have our testing environment set up and ready for testing. 

### Commands needed to test with `kitchen`.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`bundle exec kitchen list` | to list `kitchen` instances.
`bundle exec kitchen converge` | to create `kitchen` environment.
`bundle exec kitchen verify` | command to execute `kitchen` test.
`bundle exec kitchen destroy` | to destroy `kitchen` environment.
`bundle exec kitchen test` | to automatically build, test and destroy `kitchen` environment.

- If the command/s complete successfully the output will display the following:

```
  System Package nginx
     ✔  should be installed

Test Summary: 1 successful, 0 failures, 0 skipped
       Finished verifying <default-ubuntu> (0m0.48s).
-----> Kitchen is finished. (0m3.07s)
```
### Instructions on how to push the`docker nginx` image we created to Docker hub.

- First you need to create a `dockerhub` account by going to [here](https://hub.docker.com/)
- Next create a new repository in `dockerhub` by clicking on the blue 'Create Repository" button in the upper right corner of the screen and then give it a new and descriptio. 
- Next go back to your terminal and execute `docker login` command to login to `dockerhub`, you will be asked for your `dockerhub` username and password which you will need to enter.
- Next check your `docker` image name by executing `docker images`, the putput will display:
 ```
 REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
 nikcbg/nginx64      2018.11.23          3c16e873e8e5        24 hours ago        197 MB
 nginx               0.1                 3c16e873e8e5        24 hours ago        197 MB`
```
- Next you need to tag your image by executing `docker tag nginx:0.1 nikcbg/nginx64:2018.11.23` where:
        - `nginx:0.1` is your image and tag.
        - `nikcbg/nginx64:2018.11.23` is your `dockerhun` username and name of your `docker repository` and date.
- Next you execute `docker push nikcbg/nginx64:2018.11.23` to push your image to `docker` respository.
- Successful upload will display the following:

```
The push refers to a repository [docker.io/nikcbg/nginx64]
9ca443e2cb29: Pushed 
3db5746c911a: Mounted from library/ubuntu 
819a824caf70: Mounted from library/ubuntu 
647265b9d8bc: Mounted from library/ubuntu 
41c002c8a6fd: Mounted from library/ubuntu 
2018.11.23: digest: sha256:5b627b03964866e45e4040cc75b1fcb3a53052227ace4ca43206476667a5bfdb size: 1362
```
- You can see your uploaded image in `dockerhub` repository. 

-------------------------------------------------------------------------------------------------------------

# packer_AWS Project

### Purpose of the project
- The repository creates Ubuntu box in AWS with `nginx` installed.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`template.json` | template with code for `packer` tool to create AWS image and installs `nginx`.

### How to use this repository. 
- Make sure you have AWS account(Amazon offers free tier accounts for 12 month or have an account from your organization).
- Install `packer` by following this [instructions](https://www.packer.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/packer_AWS.git`.
- Go to the cloned repo on your computer: `cd packer_AWS`.

### Creating and configuring the AWS box.
### Note: NEVER make your AWS access keys public so you can prevent your account been compromised.
- To be able to connect to your AWS account without compromising your credentials you need to use environment variables.
- You need to get your secret access and access keys form your AWS account, you can follow this [instructions](https://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html)
- Execute `export AWS_ACCESS_KEY_ID=your_access_key_here` 
- Execute `export AWS_SECRET_ACCESS_KEY=your_secret_access_key_here` 
- Execute `packer validate template.json` to validate the template.
- Execute `packer build template.json` to start building the AWS image, successful build output will display the following:
```
==> amazon-ebs: Waiting for AMI to become ready...
==> amazon-ebs: Terminating the source AWS instance...
==> amazon-ebs: Cleaning up any extra volumes...
==> amazon-ebs: No volumes to clean up, skipping
==> amazon-ebs: Deleting temporary security group...
==> amazon-ebs: Deleting temporary keypair...
Build 'amazon-ebs' finished.

==> Builds finished. The artifacts of successful builds are:
--> amazon-ebs: AMIs were created:
us-east-2: ami-0a0b0c0d0e0f0 (note this ami is made up for security purposes, you shoudl see your real ami here)

```
- Once the box is ready you need to set up your testing environment.

### Setting up `ruby` environment on Ubuntu 18.04 instructions:
- Before testing with `kitchen` you need to install and prepare `ruby` environment.
- Execute `sudo apt update` to update the packages on your Ubuntu computer. 
- Execute `sudo apt install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm5 libgdbm-dev` to install `ruby` dependencies.
- Execute `wget -q https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-installer -O- | bash` to download and install `rbenv` environment
- Execute `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile` to change your `~/.bashrc` file to use `ruby` command line utility 
- Execute `echo 'eval "$(rbenv init -)"' >> ~/.bashrc` so `rbenv` loads automatically.
- Execute `source ~/.bash_profile` to reload `bash` profile.
- Execute `type rbenv` command to verify that `rbenv` is set up properly, the output will display the following:
```
rbenv is a function
rbenv ()
{
    local command;
    command="${1:-}";
    if [ "$#" -gt 0 ]; then
        shift;
    fi;
    case "$command" in
        rehash | shell)
            eval "$(rbenv "sh-$command" "$@")"
        ;;
        *)
            command rbenv "$command" "$@"
        ;;
    esac
}
```

- Execute `rbenv install 2.5.3` to install `ruby 2.5.3` version.
- Execute `rbenv local 2.5.3` to set the default version of `ruby` to your local directory.
- Execute `rbenv -v` to make sure `ruby` is installed and you have the correct version.
- Execute `gem install bundler` to install `gem`whuch is package manager for `ruby`, the output will display the following:
```
Successfully installed bundler-1.17.1
1 gem installed
```

### Commands needed to test with `kitchen`.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`bundle exec kitchen list` | to list `kitchen` instances.
`bundle exec kitchen converge` | to create `kitchen` environment.
`bundle exec kitchen verify` | command to execute `kitchen` test.
`bundle exec kitchen destroy` | to destroy `kitchen` environment.
`bundle exec kitchen test` | to automatically build, test and destroy `kitchen` environment.

- If the command/s complete successfully the output will display the following:

```
  System Package nginx
     ✔  should be installed

Test Summary: 1 successful, 0 failures, 0 skipped

```