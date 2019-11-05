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

---------------------------------------------------------------------------------------------------------------
# vagrant_xeyes

### Purpose of the repository 
- The purpose of the repository is to run an app on a Vagrant VM with graphical interface. 

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`scripts/provision.sh` | script that install x11 app that allows to run applications with graphical 
`.gitignore` | which files and directories to ignore in the repository.
`Vagrantfile` | file with sript that imports Vagrant box and installs script from `provision.sh` file.

### How to use this repository. 
- Install `Vagrant` by following this [instructions](https://www.vagrantup.com/downloads.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/vagrant_xeyes`.
- Go to the cloned repo on your computer: `cd vagrant_xeyes`.

### How to use the repository 

- check if x11 app accepts connections by executing:
``` 
xhost +
```

- check if the local environment works by executing:
```
xeyes
```

- next create and configure your Vagrant machine by executing:
```
vagrant up
```

- finally login to the Vagrant box to run the graphical interface:
```
vagrant ssh -c 'xeyes`
```
---------------------------------------------------------------------------------------------------------

- vagrant box list - list all Vagrant boxes 
- vagrant box remove box_name_here -  removes a vagrant box from from the list
- vagrant box add --name name_here ubuntu18-vbox.box - add vagrant box to a list, name_here is a name you want to give to the box, ubuntu18-vbox.box is the output when the box was created 
- vagrant init -m name of box
- md5 ubuntu18-vbox.box - calculates md5 checksum
