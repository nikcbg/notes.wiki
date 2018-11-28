# vagrant

------------------------------------------------------------------------------------------------------

# vagrant_a Project

### Purpose of the Project
- The repository uses Ubuntu-xenial64 box already uploaded in `vagrant` cloud and sets the hostname to "bananas3".

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`Vagrantfile` | file with script that defines machine and software requirements and sets the name of the box to "bananas3".
scripts/provision.sh | script that installs nginx

### How to use this repository. 
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/docs/installation/).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/vagrant_a.git`.
- Go to the cloned repo on your computer: `cd vagrant_a`.
- After that execute the commands in the table below.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`vagrant up` | to power up the xenial VM.
`vagrant ssh` | to log in to the xenial VM.

----------------------------------------------------------------------------------------------------------

# vagrant_b project 

### Purpose of the project
- The repository uses Ubuntu-nginx64 box already uploaded in `vagrant` cloud and sets mutlti-machine web01 and web02.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`Vagrantfile` | file with script that defines machine and software requirements and sets mutlti-machine web01 and web02.


### How to use this repository. 
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/docs/installation/).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/vagrant_b.git`.
- Go to the cloned repo on your computer: `cd vagrant_b`.
- After that execute the commands in the table below.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`vagrant up` | to power up the nginx64 VM.
`vagrant ssh` | to log in to the nginx64 VM.

---------------------------------------------------------------------------------------------------------

# vagrant_c project

### Purpose of the project
- The repository uses nginx64 and mysql64 boxes already uploaded in `vagrant` cloud and sets mutlti-machines to web01, web02 and mysql.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`Vagrantfile` | file with script that defines machine and software requirements and sets mutlti-machine web01, web02 and mysql.


### How to use this repository. 
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/docs/installation/).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/vagrant_c.git`.
- Go to the cloned repo on your computer: `cd vagrant_c`.
- After that execute the commands in the table below.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`vagrant up` | to power up the nginx64 and mysql64 VM's.
`vagrant ssh` | to log in to the nginx64 and mysql64 VM's.

Web servers can be accessed by typing the IP address on a web browser. The IP for web01 is 192.168.56.11 and for web02 is 192.168.56.12.