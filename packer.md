# packer

### What is JSON?
The article is about what is JavaScript Object Notation (JSON), why is it important and how to use JSON in project. The article also discuses a JSON projects that loads photos without requiring page refresh. 

JSON is a way to store data in human readable format which data is organized in logical way. With JSON you can pass data between apps, pages, from server to client and client to server. Below is a simple example of how you store data in JSON:

```
var henry = {
	“age” : “24”,
	“hometown” : “Missoula, MT”,
	“gender” : “male”
};
```

In the example above there is an object with a variable called “jason” and the variable values enclosed in curly braces. The property of the variable is in the format "name" : "value", for example "age" : "24" and each property is separated by comma. 

To access the data in the variable “jason” we can call the name of the property we want by using the example below:

```
document.write(‘Henry is ‘ henry.age); // Output: Henry is 24
document.write(‘Henry is ‘ henry.gender); //Output: Henry is male
```

You can also store JSON data in arrays by enclosing multiple objects in square brackets. To nest data in JSON you can nest the objects and you can store as much data as you want. 
JSON is important because it allows for fast and asynchronous processing of data. For example in websites JSON is useful because it does not delay page rending (when displaying page images and text) and there is no need for page to refresh. 

Also JSON has an advantage when you want to load RSS feed to a website and if the request comes from a different domain, JSON uses method called JSONP that uses callback function that sends data to the domain that is different form ours.

JSON can be loaded into a web application for example by using `$.ajax()` method in jQuery library. For example you can load photos from Flickr using jQuery by creating AJAX (set of web development technologies) request, then processing JSON data and at the end we create function that  pulls photos form Fliclr stream without page refresh.

JSON is mainly used to transmit data between server and web application, it is portable and can be integrated with other languages different than JavaScript. JSON is alternative to XML data format and it is preferred because  of its lightweight and portability. 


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
- Packer tool builds VM machines, containers, images, instances 
- you should be in packer folder/directory to be able to execute `packer build` command


### packer_nginx64 project
 
- This task creates Ubuntu xenial64 box with Packer and installs nginx.

#### Files need it for this task:

- `http/preseed.cfg` - script that installs Ubuntu.
- `scripts/provision.sh` - script that installs `nginx`.
- `template.json` - template with code for `packer` to create the image we want.

### Steps to complete the task.
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads)
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/docs/installation/)
- Install `packer` by following this [instructions](https://www.packer.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git@github.com:nikcbg/packer_nginx64.git`.
- Go to the cloned repo in your computer: `cd packer_nginx64`.
- execute `packer validate template.json` - validates `template.json` file, after executing the command it shoudl return `Template validated successfully` message. 
- execute `packer build template.json` - to start building the virtual machine. 
- after that you should see this message `nginx64-vbox: 'virtualbox' provider box: nginx64-vbox.box` which means that the VM box was build successfull.
- then execute `vagrant init`to create `vagrantfile` 
- next you execute `vagrant up` command to power up the VM.
- then execute `vagrant ssh` to log in to the VM.
- execute `exit` to exit the VM so you can test with `kitchen`

### Setting up `ruby` environment
- before testing with `kitchen` you need to install and prepare `ruby` environment 
- execute `brew install rbenv` - installs `ruby` environment
- execute `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile` - accessing `ruby` management tool
- execute `source ~/.bash_profile` to reload `bash` profile 
- execute `rbenv init` to enable `rbenv` in `shell`
- execute `rbenv install 2.3.1` to install `ruby` 
- execute `rbenv local 2.3.1` to change to the `ruby` version
- execute `rbenv versions` to make you have the correct version
- execute `gem install bundler` to install `gem`whuch is package manager for `ruby` 
- execute `bundle install` to install all `gem` dependencies

### Commands needed to test with `kitchen`
- execute `bundle exec kitchen list` to list `kitchen` instances 
- execute `bundle exec kitchen converge` to create `kitchen` environment 
- execute `bundle exec kitchen verify` command to execute `kitchen` test
- execute `bundle exec kitchen destroy` to destroy `kitchen` environment 

### TO DO:
- Check if `nginx` is installed on the xenial64 box.

