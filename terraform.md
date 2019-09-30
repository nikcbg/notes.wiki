### Terraform getting started 

This is a getting started document for Terraform (TF) which consists of different sections that explain TF features, options and show some examples of TF configuration code. 

The first section of the document is about installing and verifying TF. The installation package is available for Linux, MAC and Windows platforms with instructions on how to download it and set up the path for TF.

Next section is about how to build infrastructure as code on AWS. TF can build infrastructure on many different providers in a single configuration file at the same time. TF configuration file must have ‘.tf’ extension. When executing ‘terraform apply’ command, TF starts creating the infrastructure on AWS according to the configuration code in the TF file.

Next section talks about changing existing infrastructure with TF. TF can only modify infrastructure that was previously created with TF. When modifying infrastructure, TF destroys the part that needs to be modified and then creates a new one. 

Next section explains how to destroy infrastructure with TF. Again infrastructure can only be destroyed if it was created with TF. The command ‘terraform destroy’ will destroys the entire infrastructure previously created with TF. 

Next section talks about resource dependencies. TF configuration can have multiple resources of different types and at the same time have multiple providers. There is also explanation of implicit and explicit dependencies. Implicit dependency is where one resource depends on another resource. Explicit dependency is dependency that are between resources and are not available to TF.

Next section is about provisioners which are used for instance configurations like uploading files, running scripts or software installation. Provisioners are executed only when a resource is created .

Input variables is the next section of the document which talks about defining, assigning and using variables in TF configuration file. TF variables can be defined in ‘variables.tf’ file that is accessed by TF. Variables can be assigned from a file, command line flag, UI input or environment variables. TF uses maps to assign AMIs which are specific to a region in AWS.

Output variables are used to display information to the TF user. The information that is displayed is predefined in ‘output.tf’ file. We can define only few values to be displayed or a list of values to be displayed after executing ‘terraform apply’ command. 

The next section is about TF modules which are packages of TF configurations and are managed as a group. Source attribute isi the only required argument within a module and it tells TF from where to retrieve the module. Modules can be accessed from TF registry, Git, HTTP or local file. Modules can also display output values when definite. 

The last section talks about TF remote which allows for shared access to the state file, this is very useful when working in teams. The teams can benefit from remote backend feature which allows for shared storage of the state file so members of the team can use TF to manage the infrastructure. 

---------------------------------------------------------------------------------------------------------------

# terraform

- Terraform can describe complex sets of infrastructure that exists locally or remotely. It is focused on building and changing that infrastructure over time. 
- With Terraform you tell it the desired state, Terraform code is imperative not declarative.
- Terraform by default creates all servers and infrastructure in parallel at the same time.
- In Terraform project file you can define resources, which resources have properties 

### Terraform file structure:

  - In Terraform project you have resources (bananas), that name doesn't go to provider (AWS, Azure, etc) it is for our explanation and it stays local to terraform.
  - Next you have providers (AWS - EC2, Azure)
  - Then you have properties name of VM machines in AWS for example, transfers over to the providers (AWS, Azure), not local to Terraform.
--------------------------------------------------------------------------------------------------------------

### What is Terraform?

The speaker in the video talks about one of HashiCorp (HC) products Terraforn

Terraform is used to define infrastructure as code (IaC) for different cloud providers (AWS, Azure, Google Cloud, etc.) and on premises solutions (VMware, openStack, etc.).

Terraform uses simple and declarative programming language to deploy and manage IaC which allows organizations to be more productive.

With Terrafor you can define your infrastructure  which can have many resources like VPC, VM, security policies, load balancer, to name some.

The presenter mentions that Terraform uses 3 main commands to set workflow for creating and managing the different components of the infrastructure we want. 

The three commands are:

- `terraform refresh` – is used for gathering information on how the real infrastructure looks like and gets up to date view of the infrastructure.
- `terraform plan` – is used for creating a plan what needs to be done. It checks what's running on the real infrastructure vs what we want to be running.
- `terraform apply` – is used to execute the planned changes to the real infrastructure so it can reach the state we want it to reach. 

All these commands can be used from day 1 when we initially create our infrastructure.
If we need to add additional elements and resources to our infrastructure after day 1 we can simple define those additional elements in our configuration file and execute those 3 commands again. 
This way terraform will only create the additional elements and it will skip the existing ones. 

If we no longer need our infrastructure or we are at the end of a life cycle we can simply execute:
- `terraform destroy` – which is used to destroy the extincting terraform manged infrastructure. 

The speaker also mentions about terraform architecture which has has two major components. 

One is Terraform configuration file that takes the configurations provided by the user and the real state of the infrastructure and it decides what needs to be changed, update, destroyed, etc. 

The second component is the providers part where Terraform decides how to talk to the different cloud providers  (AWS, Azure, Google Cloud, etc) and on premises solutions (VMware, openStack, etc). 

Terraform can be used by individual people as well as whole teams. 

The presenter mentions how teams  can use Terraform to manage their infrastructure and the different challenges that the members are facing. 

Version control system is used to solve some of the team challenges by tracking the modifications of the Terraform configuration file and making sure only one change at the time is made. 

Another challenge is security where sensitive information like AWS access keys might be stored on every team member machine. 

To solve this issue team member can use environmental variables which are encrypted in a central location with version and access control deciding who can access and modify those credentials. 

The presenter also mentions about Terraform modules which are Terraform configuration packages for deploying different resources on different providers. 

For example Microsoft can have a module on how to manage virtual network in Azure or Google can have a module on how to provision a network and so on. 

There is a central global public registry where all the different modules for different providers are stored and can be accessed by going to https://registry.terraform.io.

-------------------------------------------------------------------------------------------------------

### Introduction to Terraform 

The speaker talks about Terraform tool which is used for infrastructure provisioning and management. In simple language this means that Terraform manages the resources of our infrastructure by creating, updating and destroying them based on the configuration we define. 

Terraform has open source and enterprise versions. It also supports the different service models such as: 
 - IaaS  - infrastructure as a service 
 - Paas- platform as a service
 - SaaS – software as a service 

Terraform allows individuals as well as teams to track their contribution to the configuration file and control who can change and access what resources. 

The advantages of Terraform over its competitors are that it uses uses simple and declarative programming language which is easy to use and understand. It also provides the Terraform operator with a plan what will be done before it actually executes that plan so the operator can double check if those are the desired changes and make sure they are correct. 

-------------------------------------------------------------------------------------------------------------

### Evolution of Infrastructure

The speaker gives brief explanation about IT infrastructure and its evolution to modern days. The chronology of was explained as follow:
 - at the beginning everything was done manually
 - then some basic automation was introduced
 - then virtualization was implemented where you can run multiple computers on the same hardware, then it came the data center/s 
 - this days we have cloud computing

As this evolution happens and we gain more capabilities with cloud computing we are facing more challenges like complexity, migration, security and so on. Terraform is trying to solve all those complex problems by taking infrastructure as a code approach and make it easier to manage IT infrastructure and make it more productive. 

--------------------------------------------------------------------------------------------------------
### What you'll build

The video is about terraform core concepts and configuration file. It shows actual example on how to run terraform commands and what is their purpose. 

The speaker creates `go` web application in AWS with terraform. After the application is created, terraform shows the public IP address and public DNS. You can simply copy and paste the IP address in a browser and the running `go` web application.  

The example just show how easy and quickly is to create infrastructure with terraform. 

-------------------------------------------------------------------------------------------------------------
### Terraform basic configuration

The speaker talks about how to create a basic Terraform configuration file, apply the configuration of the file so you can create infrastructure and then change the configuration file and apply it again to update or change the infrastructure. 

Terraform is a toll that needs to be installed on a local computer that is used by the operator and all command executions with Terraform happen in terminal via command line interface (CLI).

The speaker shows an example with Terraform configuration file that creates an AWS instances and describes the properties of the configuration file. Terraform configuration file uses `.tf` extension and the file that is discussed by the speaker is named `main.tf`. 

The ‘main.tf’ file used as an example has the following syntax:
```
provider “AWS” {
	access_key = “AWS_access_key_here”
	secret_key = “AWS_secret_key_here”
	region = “us-east-1”
}
resource “aws_instance” “web” {
	ami = “ami-numbers_and_letters_here”
	instance_type = “t2.micro”

	subnet_id = “subnet_id_here”
	vpc_security_group_ids = [sg-a1b2c3]

tags {
	“Identity” = “...”
	}
}
```
We can see Terraform common commands by typing:
- `terraform help` which shows a list of Terraform commands and explanation what the command does. 

Terraform uses 3 main commands:
- `terraform init` – initialize Terraform working directory.
- `terraform plan` – generate and show an execution plan.
- `terraform apply` – creates new or changes existing infrastructure.

There is another useful command:
- `terraform show` - that displays what’s been created and instance properties in read friendly format.

With Terraform we can create additional instances, change existing instances or remove instances in an existing Terraform infrastructure. 

Unfortunately Terraform does not support rollback to previous version/s of our configuration file so we need to use version control system to rollback to the previous version of our configuration file and run `terraform apply` to build the infrastructure from that previous configuration file. 

----------------------------------------------------------------------------------------------------------
### Terraform outputs

The speaker discusses Terraform outputs which are performed with:
- `terraform output` command that displays the value of output variable from the Terraform configuration file. 

Terraform outputs can be multiple values like IP addresses, usernames, access keys, etc. for example or specific value like public DNS for example. The specific value/s that are/is displayed needs to be specified in Terraform configuration file. 

Let say if you declare only one output variable in Terraform configuration file and later we want to add more output variable/s we need to execute:
- `terraform refresh` command to update the configuration file with the new output variable/s. 

------------------------------------------------------------------------------------------------------------

### Terraform REPL

The video is about Terraform Read Evaluate Print Loop (REPL) and Terraform build in auto-formatting feature. 

Terraform REPL is a console for experimenting and testing Terraform commands. We can use:
- `terraform console` to enable the console and start experimenting with Terraform commands. 

For example we can query an AWS public IP address of an instance by executing:
- `terraform console aws_instance.web.public_ip` command.

Terraform auto-formatting tool allows for automatic alignment and error reporting of Terraform configuration file and it can be performed by executing:
- `terraform fmt` command.

------------------------------------------------------------------------------------------------------

### Terraform variables

The video is about how to store sensitive information in variables, change existing configuration file to use variables and how to populate variables to Terraform configuration file.

Variables have to be defined before we can use them. Variables can have default values, it can be stored in a variables file or it can be entered via CLI. Some of the variable types are string, list and map, if no value is assigned to variable it is assumed as string.

Variables with sensitive information must never be entered in Terraform configuration file. If you we are using GitHub version control system we can install `git secret` plugin and every time we commit code we will be warned if there is code that looks like AWS secret.  

----------------------------------------------------------------------------------------------------------------

### Configuration Format

The video is about Terraform file configuration format. Terraform configuration file can be single file or multiple files that Terraform can combine into one configuration file. Terraform supports files that end with `.tf` and `.tf.json`, any files with different extension are not supported.

It is a good practice to have multiple Terraform configuration files with less code than having one large file with a lot of code which is hard to read and understand. 

Terraform configuration is written in HashiCorp Configuration Language (HCL) which is designed to be human friendly and machine readable. Terraform can also execute `.josn` format files but it is recommended to use HCL.

Terraform has a list of words that are reserved for special use, some of them are:

`provider`   `variable`	   `resource`    `output`   `module`     `data`    `terraform`    `locals`

Terraform can create instances in multiple cloud providers at the same time using single configuration file or multiple configuration files. 

------------------------------------------------------------------------------
### Terraform modules

The video is about Terraform modules, it discusses examples how to create a module, understand modules and how to store them. Modules are Terraform configuration packages that are organized in groups and they can be very beneficial for breaking down complex code and team projects.

Modules are very useful because we can used them multiple times, save time and every time we use a module we can  modify some of the parameters and use it with the different parameters whitput re-writing the module again.

When updating, adding or changing module we need to run the following command:
- `terraform get` - to download and update module.
- `terraform apply` - to apply the configurations from the downloaded/updated module.

In Terraform module the key word `source` is required because it tells Terraform from where to get the code for the module. Terraform supports different sources where we can get modules from such as:
- local path
- Terraform Registry 
- GitHub
- S3 buckets
- ..etc.

Terraform configuration file is a module itself and it is also called `root module`. This module is a working directory for `terraform apply` command. 

--------------------------------------------------------------------------------------------------------------
### Terraform provisioners

The speaker in the video talks about Terraform provisioners which are used to copy or run files and scripts on remote or local servers. Scripts can be run while creating or deleting resource. 

Provisioners are defined within resources and if the resource is not local we need to specify the connection settings how to communicate with the resource. We can also have multiple provisioners within a resource and they are executed in the order they are defined. 

Terraform uses multiple provisioners such as:
- `chef` – installs, configures and runs Chef client on remote resources.
- `connection` – access remote resources with SSH or WinRM
- `file` – used to copy directories and files from the machine executing Terraform to the newly created resources.
- `local-exec` – invokes process on the machine running Terraform not on the resource.
- `null-resource` – configures provisioners that are not associated with existing resources.
- `remote-exec` – invokes process on remote resource after it is created.

Terraform provisioning best practices recommends to automate the creation of infrastructure with Terraform and build AMI with Packer for minimal configurations.

----------------------------------------------------------------------------------------------------

### Terraform providers 

The speaker in the video talks about Terraform useful providers. With Terraform any infrastructure type (physical machine, VM, switches, containers, etc.) can be represented as a resource. 

This is a table with different Terraform types and providers:

Provider type | Provider example 
-----------------|---------------------------
Major Cloud | AliCloud, AWS, Azure, Google Cloud, etc. 
Infrastructure Software | Chef, Consul, Docker, Kubernetes, etc. 
Network | CloudFlare, DNS, Palo Alto Networks, etc.
VCP | GitHub, Bitbucker, GitLab, etc.
Monitor & System Management | Datadog, Icinga2, Circonus, etc.
Database | InfluxDB, MySQL, PostgreSQL, etc.
Miscellaneous |  ACME, Archive, Cobbler, etc

-----------------------------------------------------------------------------------------------------
### Terraform theory

The video is about theory behind Terraform, generating a graph of a infrastructure with Terraform and infrastructure as code. 

Terraform creates infrastructure and updates existing infrastructure in codified way. Terraform code is written in human readable configuration (HCL) and fully supports JSON format as well.

HCL is simpler to read and operators can have better understanding of their configuration code. Terraform configuration format also supports version control software such as: GitHub, Bitbucket and GitLab. 

With Terraform we can use the command `terraform graph` to generate human readable graph which is internal representation of all resources and dependencies. With this command we can also draw circles to have better representation of our graph.

-----------------------------------------------------------------------------------------------------------
### Meta-parameters

The speaker in the talks about meta parameters, how to manage metadata and how to create multiple instances with `count` command. 

Meta-parameters are used to control the value of resources in Terraform configuration file. For example if we want to create many identical AWS instances, the AWS instances are the resource and the number of instances is meta-parameters. 

Here is a list with some of the meta-parameters arguments used in Terraform:


Meta-parameter argument | Explanation 
------------------------|---------------------------
`count` | controls the number of identical resources to be created.
`depends_on` | allows for declaration of explicit dependencies.
`provider` | name of specific provider to use for the resource.
`lifecycle` | configures the lifecycle of a resource (advanced option)

---------------------------------------------------------------------------------------
### Terraform state
 
The speaker in the video talks about state, how it is managed and where it can be stored. 

Terraform stores the state of the infrastructure that is managing and its configuration. Terraform uses this state to create plans and make changes to the managed infrastructure. 

The state by default is stored in local file named `terraform.tfstate` in JSON format. It can also be stored remotely in a shared location like TF enterprise, S3, Azure Storage, etc for team collaboration.

The speaker also mentions that we can import and manage existing infrastructure in Terraform. 

State locking is another thing discussed in the video which allows the state to be locked to prevent modifications of the state. Only certain backends support locking such as TF enterprise, S3, GCS and Azure Storage.

State contains sensitive data such as passwords, private keys or IDs. Some resources in state support encryption but not all of them. When state is stored locally it is stored in plain text JSON files. We should always be mindful when storing sensitive data and the risks involved in with such data. 

-----------------------------------------------------------------------------------------------------------

### Terraform destroy

The speaker in the video talks about `terraform destroy` command which is used to destroy infrastructure that was created with Terraform. The command does not destroy or modifies infrastructure that was not created by Terraform.

If we are destroying infrastructure through Terraform Enterprise, we need to login to the web interface and click on `Queue destroy plan` button under the settings which will destroy the infrastructure previously created. 

--------------------------------------------------------------------------------------------------------
### tf_cli_args - read

The article is about `TF_CLI_ARGS` and `TF_CLI_ARGS_name` environment variable arguments. 

`TF_CLI_ARGS` value specify additional arguments to the command line which allows for easier automation in command line environment and management of Terraform.

`TF_CLI_ARGS_name` is used specify a named command which is typed in front of the argument, this way it will only affect the command we typed in front. 

The above arguments are placed directly after sub-commands and before flags which allows for flags to have priority over environment variables. 

-----------------------------------------------------------------------------------------------------------------
### katacoda/terraform

The katacoda/terraform task is an exercise on how to deploy docker `nginx` container using Terraform by following the instructions provided on katacode. Katacode is a web based online coding platform where you can practice with different tools to learn.

Some of the tools available on katacode are:

- Terraform
- Nomad
- Consul
- Docker
- Kubernetes
- etc.

The first step is to define the provider, resource type and name. Next you execute `terraform plan` command to create the execution plan. Then you execute `terraform apply` command to apply the execution plan and create the desired resources. 

You can run `docker ps` to see the newly created box or `terraform show` to see details about the box and the current state of the infrastructure.

The last thing that the exercise teaches us is how to update the infrastructure we just created. We can modify the configuration file to create two `docker` boxes with different names.

Then we execute `terrafom plan` to see the actions that will be taken to apply the chages and then execute `terraform apply` to apply the changes we want.

-----------------------------------------------------------------------------------------------------------
### Introduction to using HashiCorp Terraform with Azure

Introduction to using HashiCorp Terraform with Azure is a short tutorial video on how to use Terraform to create infrastructure as a code in Microsoft Azure. 

The speaker shows an example with code that creates resources in Azure. It discusses how you configure provider, resource group and virtual network within resource group. 

It also mentions about Azure provider winch is a method to authenticate between Terraform and Azure. 

The next things shown in teh video are some of the top level commands in Terraform such as:

- `terraform init` – initialize Terraform working directory.
- `terraform plan` – generate and show an execution plan.
- `terraform apply` – creates new or changes existing infrastructure.
- `terraform destroy` - used to destroy infrastructure that was previously created with Terraform.

The last thing that is discussed is how to download and install Terraform for the different OS and also Terraform is already installed in Azure cloud shell which is very convenient. 

---------------------------------------------------------------------------------------------------------------

### HashiCorp Terraform AzureRM provider and modules for Azure

HashiCorp Terraform AzureRM Provider and Modules for Azure is a short tutorial video about Terraform Provider and Modules.

The presenters talk about Terraform AzureRM Provider and Modules for Azure. 

Azure provider is used for interaction with resources provided by Azure Resource Manager (AzureRM)

Azure Modules are collection of resources to build for example web server, database, loadbalancer, etc. 

They also show an example with code that is using a Terraform module from Terraform registry that creates a demo network, VM with `nginx` and loadbalancer. 

-----------------------------------------------------------------------------------------------------------
### Deploying scalable Java apps to Azure using HashiCorp Terraform and Packer

Deploying Scalable Java Apps to Azure Using HashiCorp Packer and Terraform is a tutorial video about deploying Java application to Azure using Packer and Terraform.

The presenter is using Spring boot initializer which are set of application frameworks to access Azure services.

Terraform is used to build the backend database where they create a MySQL server, database inside the MySQL server and resource group that holds the MySQL server. 

Then they connect MySQL database with the Java application by entering the URL in the properties of the application file so it can find the database. 

Next the presenter is using Packer to build the Ubuntu VM where Java gets installed and make it run when the VM starts up.

Then the presenter shows Terraform that is using Ubuntu VM that was build with Packer to create resources in Azure.

The last thing they talk about is Azure Scaling which is used to automatically scale resources. For example you can add new node to a cluster if all CPUs are running over 75% or remove a node from the cluster if all CPSs are below 25%.

--------------------------------------------------------------------------------------------------------------
### terraform adoption stages

The video is about the different stages of Terraform adaption. The speaker discusses how to use Terraform for individual user, team, group of teams and organization.

With individual user the workflow is writing Terraform configuration file, then run `terraform plan` command to see the resources that will be build or changed and then run `terraform apply` to apply the desired changes. 

With team the workflow is a little bit different than individual user. The difference is that the team has multiple contributors writing the Terraform configuration file and the team uses version control system (GitHub, Bitbucker, etc) before applying the changes to production.

With group of teams the things become more complicated and need to be decomposed into smaller parts. Those smaller parts in Terraform are called Workspaces. Example for infrastructure workspaces would be networking team, security team, application team, etc. 

With organizations the level of deploying infrastructure with Terraform faces different issues so Terraform introduces Terraform Enterprise (TFE). TFE is designed to make it easier for teams to work together and manage Terraform changes. 

The speaker also talks about Terraform registry and Sentinel Policy. Terraform registry is a repository of modules that are ready to use. for example database, VMs, loadbalncer, etc. 

Sentinel policy is policy as code that manages and automates policy. Some of the of the benefits are testing, automation, version control, etc. 

---------------------------------------------------------------------------------------------------------

# terraform_null_provider project

### Purpose of the project
- The repository is to test `null_resource` provider with Terraform.

#### List of files in the project

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | template with code for `terraform` tool to test `null_resource` provider.

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_null_provider.git`.
- Go to the cloned repo on your computer: `cd terraform_null_provider`.

### Commands needed to build and apply execution plan for the `null_resource` provider.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`terraform init` | to initialize the working directory 
`terraform plan` | to create execution plan for changes to be applied. 
`terraform apply` | to apply the desired changes. 

---------------------------------------------------------------------------------------------------------------

# terraform_count_null_provider project

### Purpose of the project
- The repository is to create resources with `null_resource` provider and use `count` parameter with Terraform.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | template with code for `terraform` tool to test `null_resource` provider and `count` parameter.

### How to use this project.
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_count_null_provider.git`.
- Go to the cloned repo on your computer: `cd terraform_count_null_provider`.

### Commands needed to build and apply execution plan for the `null_resource` provider and `count` parameter.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`terraform init` | to initialize the working directory 
`terraform plan` | to create execution plan for changes to be applied. 
`terraform apply` | to apply the desired changes. 

---------------------------------------------------------------------------------------------------------------

# terraform_randon project

### Purpose of the project
- The repository is to use `random` provider and test with `random_integer` resource.

#### List of files in the project
File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | template with code for `terraform` tool to use `random` provider and `random_integer` resource.

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_randon.git`.
- Go to the cloned repo on your computer: `cd terraform_randon`.

### Commands needed to build and apply execution plan for the project.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`terraform init` | to initialize the working directory 
`terraform plan` | to create execution plan for changes to be applied. 
`terraform apply` | to apply the desired changes. 

-------------------------------------------------------------------------------------------------------------
# terraform_randon_pet project

### Purpose of the project
- The repository is to use `random` provider and test with `random_pet` resource.

#### List of files in the project

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | template with code for `terraform` tool to use `random` provider and `random_pet` resource.

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_pet.git`.
- Go to the cloned repo on your computer: `cd terraform_pet`.

### Commands needed to build and apply execution plan for the repository. 

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`terraform init` | to initialize the working directory 
`terraform plan` | to create execution plan for changes to be applied. 
`terraform apply` | to apply the desired changes. 

The project creates random pet names for a machines (pc, servers, instances, etc.)

-----------------------------------------------------------------------------------------------------------

# terraform_output project

### Purpose of the project 
- The repository is to use `output` and test with it.

#### List of files in the project

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | template with code for `terraform` tool to use `output`.

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_output.git`.
- Go to the cloned repo on your computer: `cd terraform_output`.

### Commands needed to build and apply execution plan for the repository. 

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`terraform init` | to initialize the working directory 
`terraform plan` | to create execution plan for changes to be applied. 
`terraform apply` | to apply the desired changes. 

----------------------------------------------------------------------------------------------------------

# terraform_variables project

### Purpose of the project
- The repository is to test variables with Terraform.

#### List of files in the project

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | template with code for `terraform` tool to test declared variable and input variable 
### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_null_provider.git`.
- Go to the cloned repo on your computer: `cd terraform_null_provider`.

### Commands needed to build and apply execution plan for the `null_resource` provider.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`terraform init` | to initialize the working directory 
`terraform plan` | to create execution plan for changes to be applied. 
`terraform apply` | to apply the desired changes. 

#### I test with 2 variables here, input variable and declared variable which basically do the same thing and serve the same purpose. The only difference is that with input variable you need to type parameters when execute `terraform apply`. 
---------------------------------------------------------------------------------------------------

# terraform_module project

### Purpose of the project
- The repository uses code from [random_pet repository](https://github.com/nikcbg/terraform_random_pet) as a module source. 

#### List of files in the project

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | template with code for `terraform` tool to use module. 

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_module.git`.
- Go to the cloned repo on your computer: `cd terraform_module`.

### Commands needed to build and apply execution plan for the repository. 

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`terraform init` | to initialize the working directory 
`terraform plan` | to create execution plan for changes to be applied. 
`terraform apply` | to apply the desired changes. 

### Note: 
- If you have `output` variable after your module the `value` parameter should be in the following format: 
  - `"${module.<name of module variable>.<name of the output source variable that we are using in the module>}"` 
----------------------------------------------------------------------------------------------------------------

# terraform_EC2_kitchen

### Purpose of the repository 
- The repository creates EC2 Ubuntu 16.4 instance in AWS and test that instance with `kitchen` framework.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`test/integration/default/inspec.yml` | inspec directory for testing.
`test/integration/controls/operating_system_spec.rb` | basic test to make sure we are running Ubuntu system.
`.gitignore` | which files and directories to ignore in the repository.
`.kitchen.yml` | configuration file for `kitchen` test framework.
`Gemfile` | used for ruby dependencies.
`main.tf` | Terraform configuration file for building EC2 instance.
`variables.tf` | Terraform configuration file with environmental variables.
`output.tf` | Terraform configuration file with output parameters.

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_EC2_kitchen`.
- Go to the cloned repo on your computer: `cd terraform_EC2_kitchen`.

### Setting up `ruby` environment for `kitchen` testing framework:

Command execution |	Command outcome
------------------|--------------------------
`sudo apt update` | to update the packages on your machine.
`sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev` | to install ruby dependencies.
`git clone https://github.com/rbenv/rbenv.git ~/.rbenv` | to clone rbenv repo.
`echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc` | to change your `~/.bashrc` file.
`'eval "$(rbenv init -)"' >> ~/.bashrc` | so rbenv loads automatically.
`source ~/.bashrc` | to reload bash profile.
`rbenv` | command to verify that `rbenv` is set up properly.
`rbenv install 2.3.1`	| to install ruby 2.3.1 version.
`rbenv local 2.3.1`	| to set the default version of ruby to your local directory.
`rbenv -v`	| to make sure ruby is installed and you have the correct version.
`gem install bundler`	| to install gem which is package manager for ruby.


### Commands needed to test with `kitchen`.

Command execution |	Command outcome
------------------|--------------------------
`bundle exec kitchen list` | to list `kitchen` instances.
`bundle exec kitchen converge` | to create `kitchen` environment.
`bundle exec kitchen verify` | command to execute `kitchen` test.
`bundle exec kitchen destroy` | to destroy `kitchen` environment.
`bundle exec kitchen test` | to automatically build, test and destroy `kitchen` environment.

- If the command/s complete successfully the output will display the following:

```
  ✔  operating_system: Command: `lsb_release -a`
     ✔  Command: `lsb_release -a` stdout should match /Ubuntu/

Profile Summary: 1 successful control, 0 control failures, 0 controls skipped
Test Summary: 1 successful, 0 failures, 0 skipped

```

--------------------------------------------------------------------------------------------------------------
# terraform_extensive_kitchen

### Purpose of the repository 
- The repository creates EC2 Ubuntu and CentOS instances in AWS and test those instances with `kitchen` framework.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`test/fixtures/wrapper/main.tf` | test fixture Terraform configuration to invoke the Terraform module under test.
`test/fixtures/wrapper/variables.tf` | test fixture Terraform configuration to invoke the Terraform module under test.
`test/fixtures/wrapper/outputs.tf` | test fixture Terraform configuration to invoke the Terraform module under test.
`test/generate_ssh_key.sh` | `bash` script for genreating `SSH` key to authenticate with the AWS EC2 instances.
`.kitchen.yml` | configuration file for `kitchen` test framework.
`Gemfile` | used for ruby dependencies.
`main.tf` | Terraform module configuration file for building EC2 instance.
`variables.tf` | Terraform module configuration file with environmental variables.
`output.tf` | Terraform module configuration file with output parameters.

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- To be able to crete the EC2 instances, you need to have AWS accoount with:
 - [AWS key pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
 - [AWS access and secret keys](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_extensive_kitchen`.
- Go to the cloned repo on your computer: `cd terraform_extensive_kitchen`.

### SECURITY WARNING: THE FILE MENTIONED BELOW CONTAINS SENSITIVE INFORMATION, MAKE SURE THE FILE IS NOT EXPOSED TO THE INTERNET OR ANY OTHER PUBLIC PLACES.
- You need to create `filename.tfvars` file that has AWS key pair, access and secret keys (file must have `.tfvars` extension).  
- Terraform will use credentials in the file to create the EC2 instances.
- the file format should be as follow:

```
AWS_ACCESS_KEY_ID = "AWS access key here"

AWS_SECRET_ACCESS_KEY = "AWS secret key here"

key_pair_public_key = "path/to/your/key/file.pem"
```

### Setting up `ruby` environment for `kitchen` testing framework:

Command execution |	Command outcome
------------------|--------------------------
`sudo apt update` | to update the packages on your machine.
`sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev` | to install ruby dependencies.
`git clone https://github.com/rbenv/rbenv.git ~/.rbenv` | to clone rbenv repo.
`echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc` | to change your `~/.bashrc` file.
`'eval "$(rbenv init -)"' >> ~/.bashrc` | so rbenv loads automatically.
`source ~/.bashrc` | to reload bash profile.
`rbenv` | command to verify that `rbenv` is set up properly.
`rbenv install 2.3.1`	| to install ruby 2.3.1 version.
`rbenv local 2.3.1`	| to set the default version of ruby to your local directory.
`rbenv -v`	| to make sure ruby is installed and you have the correct version.
`gem install bundler`	| to install gem which is package manager for ruby.
`bundle install` |  install the dependencies specified in the Gemfile.
  
### Performing test with `kitchen` framework.
- you need to run the tests separate for each instance.
- execute the scripts below: 

```
function drop_aws_sts_session {
  unset AWS_ACCESS_KEY_ID
  unset AWS_DEFAULT_REGION
  unset AWS_SECRET_ACCESS_KEY
  unset AWS_SESSION_TOKEN
}
```
```
function export_aws_sts_session {
  drop_aws_sts_session
  session="$(aws sts get-session-token --output=json)"
  AWS_ACCESS_KEY_ID="$(echo $session | jq -r .Credentials.AccessKeyId)"
  AWS_DEFAULT_REGION="$1"
  AWS_SECRET_ACCESS_KEY="$(echo $session | jq -r .Credentials.SecretAccessKey)"
  AWS_SESSION_TOKEN="$(echo $session | jq -r .Credentials.SessionToken)"
  export AWS_ACCESS_KEY_ID
  export AWS_DEFAULT_REGION
  export AWS_SECRET_ACCESS_KEY
  export AWS_SESSION_TOKEN
}
```

### Commands for running CentOS test

Command execution |	Command outcome
------------------|--------------------------
`export_aws_sts_session "us-east-1"` | initialize conection to AWS us-east-1 region.
`bundle exec kitchen destroy centos` | destroy any existing Terraform state in us-east-1
`bundle exec kitchen create centos` | initialize the Terraform working directory and select a new Terraform workspace.
`bundle exec kitchen converge centos` | apply the Terraform root module to the Terraform state.
`bundle exec kitchen verify centos` | test the Terraform state using the InSpec controls.
`bundle exec kitchen destroy centos` | destroy the Terraform state using the Terraform fixture configuration.

- If the commands complete successfully the output will display the following:
```
  ✔  operating_system: centos
     ✔  centos should eq "centos"
  ✔  reachable_other_host: Host 11.222.333.44

     ✔  Host 11.222.333.44
      should be reachable


Profile Summary: 2 successful controls, 0 control failures, 0 controls skipped
Test Summary: 2 successful, 0 failures, 0 skipped

Profile: Extensive Kitchen-Terraform (extensive_suite)
Version: 0.1.0

  ✔  operating_system: centos
     ✔  centos should eq "centos"
  ✔  reachable_other_host: Host 11.222.333.44
     ✔  Host 11.222.333.44
      should be reachable

Profile Summary: 2 successful controls, 0 control failures, 0 controls skipped
Test Summary: 2 successful, 0 failures, 0 skipped
       Finished verifying <extensive-suite-centos> (0m23.85s).
-----> Kitchen is finished. (0m25.38s)
```

### Commands for running Ubuntu test
Command execution |	Command outcome
------------------|--------------------------
`export_aws_sts_session "us-west-2"` | initialize conection to AWS us-west-2 region.
`bundle exec kitchen test ubuntu` | automatically build, test and destroy kitchen environment for Ubuntu instance.

-  If the command completes successfully the output will display the following:

```
 Destroy complete! Resources: 11 destroyed.
$$$$$$ Running command `terraform workspace select default` in directory /home/name/test_repos/terraform_extensive_kitchen/test/fixtures/wrapper
       Switched to workspace "default".
$$$$$$ Running command `terraform workspace delete kitchen-terraform-extensive-suite-ubuntu` in directory /home/name/test_repos/terraform_extensive_kitchen/test/fixtures/wrapper
       Deleted workspace "kitchen-terraform-extensive-suite-ubuntu"!
       Finished destroying <extensive-suite-ubuntu> (1m24.83s).
       Finished testing <extensive-suite-ubuntu> (3m20.36s).
-----> Kitchen is finished. (3m21.72s)
```

---------------------------------------------------------------------------------------------------------

# terraform_github_provider

### Purpose of the project
- The repository creates repository in GitHub organization.

#### List of files in the project

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | Terraform configuration file for building creating the repo in your GitHub organization.


### SECURITY WARNING: THE FILE MENTIONED BELOW CONTAINS SENSITIVE INFORMATION, MAKE SURE THE FILE IS NOT EXPOSED TO THE INTERNET OR ANY OTHER PUBLIC PLACES.
- You need to create `filename.tfvars` file that has your GitHub organization token (file must have `.tfvars` extension). 
- Terraform will use the token in the file to create repository in your GitHub organization.
- The file must be local to your computer and to be uploaded to GitHub.
- To get your GitHub token follow this [instructions](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/)
- The file format should be as follow:

```
github_token = "token_from_GitHub"

```

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_github_provider`.
- Go to the cloned repo on your computer: `cd terraform__github_provider`.

### Commands needed to build and apply execution plan for the `github_provider` provider.

Command execution                    | Command outcome
------------------------------------ | --------------------------------------------------------------
`terraform init` | to initialize the working directory 
`terraform plan` | to create execution plan for changes to be applied. 
`terraform apply` | to apply the desired changes. 

--------------------------------------------------------------------------------------------------------

# terraform_github_provider_kitchen

### Purpose of the project
- The repository creates repository in GitHub organization and test it with `kitchen` framework.

#### List of files in the project

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`main.tf` | Terraform configuration file for creating the repo in your GitHub organization.
`test/integration/default/default_test.rb` | basic test to make sure we are creting repo in GitHub organization.
`.kitchen.yml` | configuration file for `kitchen` test framework.
`Gemfile` | used for ruby dependencies.

### SECURITY WARNING: THE FILE MENTIONED BELOW CONTAINS SENSITIVE INFORMATION, MAKE SURE THE FILE IS NOT EXPOSED TO THE INTERNET OR ANY OTHER PUBLIC PLACES.
- You need to create `filename.tfvars` file that has your GitHub organization token (file must have `.tfvars` extension). 
- Terraform will use the token in the file to create repository in your GitHub organization.
- The file must be local to your computer and to be uploaded to GitHub.
- To get your GitHub token follow this [instructions](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/)
- The file format should be as follow:

```
github_token = "token_from_GitHub"

```
- When creating the token I had give it the appropriate permission (delete repo) so `kitchen` can test with no errors. Meaning when `kitchen` had to delete the repo, if there is no permissions it won't be able to do so.   

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_github_provider_kitchen`.
- Go to the cloned repo on your computer: `cd terraform__github_provider_kitchen`.

## Setting up `ruby` environment for `kitchen` testing framework:

Command execution |	Command outcome
------------------|--------------------------
`sudo apt update` | to update the packages on your machine.
`sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev` | to install ruby dependencies.
`git clone https://github.com/rbenv/rbenv.git ~/.rbenv` | to clone rbenv repo.
`echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc` | to change your `~/.bashrc` file.
`'eval "$(rbenv init -)"' >> ~/.bashrc` | so rbenv loads automatically.
`source ~/.bashrc` | to reload bash profile.
`rbenv` | command to verify that `rbenv` is set up properly.
`rbenv install 2.3.1`	| to install ruby 2.3.1 version.
`rbenv local 2.3.1`	| to set the default version of ruby to your local directory.
`rbenv -v`	| to make sure ruby is installed and you have the correct version.
`gem install bundler`	| to install gem which is package manager for ruby.


### Commands needed to test with `kitchen`.

Command execution |	Command outcome
------------------|--------------------------
`bundle exec kitchen list` | to list `kitchen` instances.
`bundle exec kitchen converge` | to create `kitchen` environment.
`bundle exec kitchen verify` | command to execute `kitchen` test.
`bundle exec kitchen destroy` | to destroy `kitchen` environment.
`bundle exec kitchen test` | to automatically build, test and destroy `kitchen` environment.
------------------------------------------------------------------------------------------------------------

# terraform_custom_plugin

### Purpose of the project
- The repository will allow us to create and run custom plugin locally on a virtual machine. 

#### List of files in the project

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`scripts/provision.sh` | script that installs Go and Terraform on virtual machine. 
`Vagrantfile` | configuration file that creates and installs software on VM.
`vagrant/terraform.d/plugins/linux_amd64` | directory on VM that contains compiled plugin. 
`main.tf` | Terraform configuration file for creating a null resource. 

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/downloads.html)
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_custom_plugin`.
- Go to the cloned repo on your computer: `cd terraform_custom_plugin`.

### Compiling custom plugin
- Execute `vagrant up` to create and configure the VM.
- Execute `vagrant ssh` to login to the VM we just cretaed.
- Execute `go get github.com/petems/terraform-provider-extip` to clone the repository with custom plugin.
- Execute `cd ~/go/src/github.com/petems/terraform-provider-extip` to go into the directory where the repo is cloned.
- Execute `make build` to compile the plugin the plugin from the downloaded repository.
- Execute `ls -al ~/go/bin/` to list the compiled plugin. 
- After all this we need to copy the plugin to the required path by executing below commands:
  - `mkdir -p /vagrant/terraform.d/plugins/linux_amd64`
  - `cp ~/go/bin/terraform-provider-extip /vagrant/terraform.d/plugins/linux_amd64/`

### Update `main.tf` file and test if it works
- Add below code to your `main.tf` file so it can use the custom plugin:
```
data "extip" "external_ip" {}

output "external_ip" {
  value = "${data.extip.external_ip.ipaddress}"
}
```

- After that execute below commands to see if it is working:
  - `terraform init` to initialize the working directory
  - `terraform apply` to apply the desired changes.
- If the commnds are successful the output should be as follow:

```
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

Outputs:

external_ip = xxx.xxx.xxx.xxx
```

-------------------------------------------------------------------------------------------------------

# terraform_custom_plugin_kitchen

### Purpose of the repository 
- The repository uses custom plugin and test it with `kichen` framework.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`scripts/provision.sh` | script that installs Go and Terraform on virtual machine. 
`test/integration/default/default_test.rb` | test to check the output of the virtual machine.
`.gitignore` | which files and directories to ignore. 
`.kitchen.yml` | configuration file for `kitchen` test framework.
`Gemfile` | used for `ruby` dependencies.
`Vagrantfile` | configuration file that creates and installs software on VM.
`main.tf` | Terraform configuration file to use custom plugin. 

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Install `vagrant` by following this [instructions](https://www.vagrantup.com/downloads.html)
- Install `virtualbox` by following this [instructions](https://www.virtualbox.org/wiki/Downloads)
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_custom_plugin_kitchen`.
- Go to the cloned repo on your computer: `cd terraform_custom_plugin_kitchen`.

### Compiling custom plugin

Command execution | Command purpose
------------------|------------------------------
`vagrant up` | to create and configure the VM.
`vagrant ssh` | to login to the VM we just cretaed.
below steps are executed on the Vagrant VM after you login and | are for compiling the custom plugin
`go get github.com/petems/terraform-provider-extip` | to clone the repository with custom plugin.
`cd ~/go/src/github.com/petems/terraform-provider-extip`| to go into the directory where the repo is cloned.
`make build` | to compile the plugin from the downloaded repository.
`ls -al ~/go/bin/` | to list the compiled plugin. 
`mkdir -p /vagrant/terraform.d/plugins/linux_amd64` | to create new directory for the lugin.
`cp ~/go/bin/terraform-provider-extip /vagrant/terraform.d/plugins/linux_amd64/` | to copy the plugin to the required path

### Performing the test with `kitchen`
- you still need to be login to the VM to perform the test.

Command execution | Command purpose
------------------|------------------------------
`cd /vagrant` | to go into vagrant directory
`sudo -s` | to become root on the VM
`gem install bundler` | to install gem which is package manager for ruby.
`bundle install` | to install kitchen framework.
`bundle exec kitchen list` | to list `kitchen` instances.
`bundle exec kitchen converge`	| to create `kitchen` environment.
`bundle exec kitchen verify`	| to execute `kitchen` test.
`bundle exec kitchen destroy`	| to destroy `kitchen` environment.
`bundle exec kitchen test`	| to automatically build, test and destroy `kitchen` environment.

- If the command/s complete successfully the output should look like the one below:
```
Profile: tests from {:path=>"/vagrant/test/integration/default"} (tests from {:path=>".vagrant.test.integration.default"})
Version: (not specified)
Target:  local://

  ✔  check_output: xxx.xxx.xxx.xxx
     ✔  xxx.xxx.xxx.xxx should not eq "127.0.0.1"
     ✔  xxx.xxx.xxx.xxx should not eq ""
     ✔  xxx.xxx.xxx.xxx should not eq "nil"


Profile Summary: 1 successful control, 0 control failures, 0 controls skipped
Test Summary: 3 successful, 0 failures, 0 skipped

```
-----------------------------------------------------------------------------------------------------
# terraform_move_state

### Purpose of the repository
- This repository is an example on how to move items in Terraform state. 


### List of the files in the repository
File name |	File description
----------|--------------------
folder1/main.tf	| Terraform configuration code file.

### How to use this repository 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_move_state`.
- Go into the cloned repo on your computer: `cd terraform_move_state`.
- Create a new directory(folder1) inside `terraform_move_state` and go into the new directory.
- Into teh new directory folder1 create a `main.tf` file with the following code:

```
resource "random_pet" "name" {
 length    = "4"
 separator = "-"
}

resource "null_resource" "hello" {
  provisioner "local-exec" {
    command = "echo Hello ${random_pet.name.id}"
  }
}

```
- Next execute `terraform init` to download the necessary plugins.
- Next execute `terraform plan` to create execution plan.
- Next execute `terraform apply` to create the new resources.
- The output should display:
```
 null_resource.hello: Creating...
 null_resource.hello: Provisioning with 'local-exec'...
 null_resource.hello (local-exec): Executing: ["/bin/sh" "-c" "echo Hello wrongly-daily-outgoing-camel"]
 null_resource.hello (local-exec): Hello wrongly-daily-outgoing-camel
 null_resource.hello: Creation complete afto download the necessary plugins.ter 0s (ID: 1929874788600161557)

 Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

```
### Module creation and move the state

- Create a new directory in `terraform_move_state` and name it `random_pet`.
- Create a file `module.tf` in `random_pet` directory with the following code:

  ```
   resource "random_pet" "name" {
   length    = "4"
   separator = "-"
   }

  output "display" {
  value = "${random_pet.name.id}"
  }

  ```
- Next edit the `main.tf` file located in `folder1` directory with the following code:

  ```
  module "example"{
  source = "../random_pet"
  }
  resource "null_resource" "hello" {
  provisioner "local-exec" {
  command = "echo Hello ${module.example.display}"
  }
  }

  ```
- Next execute `terraform init` to to download the necessary plugins.
- Next move the `random_pet` resorce in `module.tf` file to the updated `main.tf` module file with the following command:
  - `terraform state mv random_pet.name module.example`, output shoudl display:
  ```
  Moved random_pet.name to module.example
  ```
- Next execute `terraform apply`, output should display:

  ```
  random_pet.name: Refreshing state... (ID: wrongly-daily-outgoing-camel)
  null_resource.hello: Refreshing state... (ID: 1929874788600161557)

  Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

  ```
- You can see that no resources have been created. That's becasue the terraform state remains the same and resources were already created when we ran `main.tf` file. 

------------------------------------------------------------------------------------------------
# terraform_local_state_backend

### Purpose of the repository 
- The repository creates local state backend.

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`.gitignore` | list of files and directories to ignore.
`main.tf` | Terraform configuration file. 

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Create GitHub repository and give it name, initialize README.md and add a licence. 
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_local_state_backend`.
- Go to the cloned repo on your computer: `cd terraform_local_state_backend`.
- Create a new branch in the repo you just cloned by eaxecuting ` git checkout -b newbranch` command.
- Create `main.tf` file by executing `vim man.tf` command and copy/paste the below code in `main.tf` file:

    ```
    resource "null_resource" "helloWorld" {
    provisioner "local-exec" {
        command = "echo hello world"
     }
   }
    ```

- Save and exit the `main.tf` file by executing `:wq!` command.
- Execute `terraform init` to download the necessary plugins.
- Execute `terraform apply` to create the new resources. 
- Next if you execute `git status` you will see that new files were cretaed after you ran `terraform apply`:

    ```
    On branch newbranch
    Untracked files:
    (use "git add <file>..." to include in what will be committed)

	  .terraform/
	  main.tf
	  terraform.tfstate

    nothing added to commit but untracked files present (use "git add" to track)
    ```

- Next you need to create `.gitignore` file and put the `.terraform/` and `terraform.tfstate` files in there. 
- Next if you execute `git status` you will see that `.terraform/` and `terraform.tfstate` files are not displayed anymore:

    ```
    Untracked files:
    (use "git add <file>..." to include in what will be committed)

	  .gitignore
	  main.tf

    nothing added to commit but untracked files present (use "git add" to track)
    ```

- Next you can commite your changes to the GitHUb repository you created:
  - execute `git add .gitignore main.tf` command to add the files that will be commited.
  - execute `git commint -m "your comment here"` to commite the files to the newbranch, the output should display:
  
  
 ```
   git commit -m "add file"
   [newbranch a518a82] add file
   2 files changed, 8 insertions(+)
   create mode 100644 .gitignore
   create mode 100644 main.tf
 ```
- Next step is to push all the changes to the GitHub repository:
  - execute `git push origin newbranch` command to push your changes to GitHub, the output should display:
  
  
 ```
   Counting objects: 4, done.
   Delta compression using up to 8 threads.
   Compressing objects: 100% (3/3), done.
   Writing objects: 100% (4/4), 452 bytes | 452.00 KiB/s, done.
   Total 4 (delta 0), reused 0 (delta 0)
   remote: 
   remote: Create a pull request for 'newbranch' on GitHub by visiting:
   remote:      https://github.com/nikcbg/terraform_local_state_backend/pull/new/newbranch
   remote: 
   To github.com:nikcbg/terraform_local_state_backend.git
   * [new branch]      newbranch -> newbranch
 ```
  
- Next go to GitHub and follow the prompts to create and merge the pull request.
----------------------------------------------------------------------------------------------------------------

# terraform_atlas_remote_state_backend

### Purpose of the repository 
- The repository creates atlas state backend, atlas is the former name of Therraform Enterprices. 

#### List of files in the repository

File name                            | File description 
------------------------------------ | --------------------------------------------------------------
`.gitignore` | list of files and directories to ignore.
`main.tf` | Terraform configuration file. 

### How to use this repository. 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Create GitHub repository and give it name, initialize README.md and add a licence. 
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/terraform_atlas_remote_state_backend`.
- Go to the cloned repo on your computer: `cd terraform_atlas_remote_state_backend`.
- Create a new branch in the repo you just cloned by eaxecuting ` git checkout -b newbranch` command.
- Create `main.tf` file by executing `vim man.tf` command and copy/paste the below code in `main.tf` file:

    ```
    resource "null_resource" "helloWorld" {
    provisioner "local-exec" {
        command = "echo hello world"
     }
   }
    ```

- Save and exit the `main.tf` file by executing `:wq!` command.
- Execute `terraform init` to download the necessary plugins.
- Execute `terraform plan` to create execution plan and see what resources will be created.
- Execute `terraform apply` to create the new resources. 
- Next you need to create `.gitignore` file and put the `.terraform/` and `terraform.tfstate` files in there. 
- Next you need to go to Terraform Enterprice(TFE) to create a new workspace.
  - name your workspace.
  - choose none as source. 
- Next update your `main.tf` file with the code below:

 ```
  terraform {
  backend "atlas" {
    name    = "org_name/workspace_name"
   }
  }
  
  resource "null_resource" "helloWorld" {
  provisioner "local-exec" {
    command = "echo hello world"
   }
  }
 ```
- Next we need to authenticate to TFE so the existing state on your local computer gets copied to TFE:
  - go to TFE website and click on user settings in upper right corner.
  - then click on tokens on the left pane.
  - next name your token and click generate token.
  - make sure you copy and download your token and save it in secure place for future use.
- Next execute `export ATLAS_TOKEN=your_TFE_token_here` to authenticate with TFE.
- Next execute `terraform init` to initialize the new backend.
- Next enter yes to the `Enter a value` prompt, the output should display the follwing:

 ```
 Initializing the backend...
 Do you want to copy existing state to the new backend?
 Pre-existing state was found while migrating the previous "local" backend to the
 newly configured "atlas" backend. No existing state was found in the newly
 configured "atlas" backend. Do you want to copy this state to the new "atlas"
 backend? Enter "yes" to copy and "no" to start with an empty state.

 Enter a value: yes


Successfully configured the backend "atlas"! Terraform will automatically
use this backend unless the backend configuration changes.

Initializing provider plugins...

The following providers do not have any version constraints in configuration,
so the latest version was installed.

To prevent automatic upgrades to new major versions that may contain breaking
changes, it is recommended to add version = "..." constraints to the
corresponding provider blocks in configuration, with the constraint strings
suggested below.

* provider.null: version = "~> 2.0"

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
 ```
-     
- Next you can commite your changes to the GitHub repository you created.
  - execute `git add .gitignore main.tf` command to add the files that will be commited.
  - execute `git commint -m "your comment here"` to commite the files to the newbranch, the output should display:
  
  
 ```
   git commit -m "add file"
   [newbranch 1b31782] add file
    2 files changed, 14 insertions(+)
    create mode 100644 .gitignore
    create mode 100644 main.tf
 ```
- Next step is to push all the changes to the GitHub repository.
  - execute `git push origin newbranch` command to push your changes to GitHub, the output should display:
  
 ```
   Counting objects: 4, done.
   Delta compression using up to 8 threads.
   Compressing objects: 100% (3/3), done.
   Writing objects: 100% (4/4), 494 bytes | 494.00 KiB/s, done.
   Total 4 (delta 0), reused 0 (delta 0)
   remote: 
   remote: Create a pull request for 'newbranch' on GitHub by visiting:
   remote:      https://github.com/nikcbg/terraform_atlas_remote_state_backend/pull/new/newbranch
   remote: 
   To github.com:nikcbg/terraform_atlas_remote_state_backend.git
   * [new branch]      newbranch -> newbranch

 ```
  
- Next go to GitHub and follow the prompts to create and merge the pull request.
- Finaly you can check your copied state in TFE by goign to Workspaces -> your_workspace_name -> States.

---------------------------------------------------------------------------------------------------------------
### The Core Terraform Workflow

The document is about the core Terraform workflow which consist of three main steps:
write - create/write the infrastructure as code
plan - examine the changes before applying them 
apply - provision the infrastructure with Terraform

All the three steps are applied in three different cases such as: individual use, team use and use with Terraform Enterprise.

When working with Terraform(TF) as an individual user you can write TF configuration code as you are writing any other code. You can use code editor you like or you are familiar with and you can store your code in version control system such as GitHub. 

It is a good practice to execute `terraform plan` command to check for any errors and examine the desired changes you want to make. The command generates an execution plan and displays it for final review before proceeding with applying the desired changes.

The next step after the final review is executing `terraform apply` command which creates real infrastructure and it displays how many resources have been added, changed or destroyed.

When working as team, each member of the team writes TF configuration code and saves it in branches of the version control system to avoid code conflicts and incompatible changes. To avoid security issues TF teams adopt shared Continuous Integration solution so the members of the team do not have to deal with sensitive inputs on their local machines.

For teams to be able to find mistakes and risks before any real changes are made they execute `terraform plan` command so they can check each others work. If any of the team members discovers any issues, they can stop  merging a pull request until they fix the issue.

Before the apply command is executed team members can discuss the potential results when changes are applied, what could be fail or break if the changes are applied, what part of the systems should be monitored and who should be notified about the changes. 

The last section of the article is about Terraform Enterprice(TFE) which is designed to enhance the core workflow for small teams to big organizations.

Terraform Enterprice allows for centralized location to store variables and state file in secure manner. Team members can interact with TFE by setting up remote backend. Team members then are able to change and configure the latest version of the state file and remotely stored variables. 

When it comes to pull request TFE makes it very easy for team members to review and approve them. Any planned changes such as add, change or destroy are displayed on pull request page. Team members can review a full plan details and see if the plan matches the desired changes.

After the pull request is merged, the team can confirm and apply the changes and watch the progress in TFE web page. 

Terraform is designed to work for individuals, teams and big organizations and can solve the unique problems of each group of users. 
----------------------------------------------------------------------------------------------------------------
# tfe_random_pet 

### Purpose of the repository
- This repository is used as remote state for another repository. 

### This project consist of 2 phases:
 - This [respository](https://github.com/nikcbg/tfe_null_remote_pet) tfe_random_pet is phase 1 of the project.
 - This [repository](https://github.com/nikcbg/tfe_null_remote_pet) tfe_null_remote_pet is phase 2 of the project.

### List of the files in the repository
File name |	File description
----------|--------------------
.gitignore | list of files and directories to ignore.
main.tf	| Terraform configuration file.

### How to use this repository 
- Create Terraform Enterprice(TFE) [account](https://www.hashicorp.com/resources/getting-started-with-terraform-enterprise#step-1-create-a-terraform-enterprise-account).
- Next create an [organization](https://www.hashicorp.com/resources/getting-started-with-terraform-enterprise#step-2-create-and-manage-an-organization).
- Next integrate your TFE with version control system (in this case GitHub) following this [instructions](https://www.hashicorp.com/resources/getting-started-with-terraform-enterprise#step-4-create-a-workspace).
- Next create a work space in TFE following this [instructions](https://www.hashicorp.com/resources/getting-started-with-terraform-enterprise#step-4-create-a-workspace).
- Next link your workspace with this repository by choosing GitHub as source and the repository name underneath it. 
- Next click on the workspace you just created and click on Queue Plan:  
  - Queue Plan is equivalent to `terraform plan` command but it is executed in TFE UI.
  - with Queue Plan you are generating an execution plan of what resources will be created.
  - you can see the plan command executing in TFE UI and the output should be as follow: 
  
   ```
    An execution plan has been generated and is shown below.
    Resource actions are indicated with the following symbols:
      + create

    Terraform will perform the following actions:

      + random_pet.example
      id:        <computed>
      length:    "4"
      separator: "-"

    Plan: 1 to add, 0 to change, 0 to destroy.
   ```
 - After the plan is executed you will be asked to Apply the plan (workspaces can be set to Auto Apply or Manual Apply after plan is executed, in this case I am using Manual Apply option)
 - After the apply is executed the output should be as follow:
 
 ```
  Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

  Outputs:

  name = formerly-commonly-curious-oriole
 ```
 
### To Do:
- Go to [this](https://github.com/nikcbg/tfe_null_remote_pet) repository for phase 2 of the project.
--------------------------------------------------------------------------------------------------------
# tfe_null_remote_pet 

### Purpose of the repository
- This repository uses remote state of another repository. 

### This project consist of 2 phases:
 - This [repository](https://github.com/nikcbg/tfe_null_remote_pet) tfe_null_remote_pet is phase 2 of the project.
 - This [respository](https://github.com/nikcbg/tfe_random_pet) tfe_random_pet is phase 1 of the project.

### List of the files in the repository
File name |	File description
----------|--------------------
.gitignore | list of files and directories to ignore.
main.tf	| Terraform configuration file.

### How to use this repository 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/tfe_null_remote_pet`.
- Go to the cloned repo on your computer: `cd tfe_null_remote_pet`.
- Next you need to authenticate to your TFE so you can use the remote state in TFE that was created previously in phase 1:
  - go to TFE website and click on user settings in upper right corner.
  - then click on tokens on the left pane.
  - next name your token and click generate token.
  - make sure you copy and download your token and save it in secure place for future use.
- Next execute `export ATLAS_TOKEN=your_TFE_token_here to authenticate with TFE`.
- Next execute `terraform init` to download the necessary plugins.
- Next execute `terraform plan` to create execution plan and see what resources will be created.
- Next execute `terraform apply` to apply the desired changes.
- Next enter yes to the Enter a value prompt, the output should display the following:

```
null_resource.hello: Creating...
null_resource.hello: Provisioning with 'local-exec'...
null_resource.hello (local-exec): Executing: ["/bin/sh" "-c" "echo Hello formerly-commonly-curious-oriole"]
null_resource.hello (local-exec): Hello formerly-commonly-curious-oriole
null_resource.hello: Creation complete after 0s (ID: 1888045126688840499)

```
- If you compare the output from [phase 1](https://github.com/nikcbg/tfe_random_pet) repository and this phase 2 repository, you will see that the outputs are the same `formerly-commonly-curious-oriole` which means that both repositories are using the same state file. 
 
-----------------------------------------------------------------------------------------------------------
# tfe_move_state

### Purpose of the repository
- This repository is an example on how to move items in Terraform state. 


### List of the files in the repository
File name |	File description
----------|--------------------
folder1/main.tf	| Terraform configuration code.
folder2/module.tf | Terraform configuration code.

### How to use this repository 
- Install `terraform` by following this [instructions](https://www.terraform.io/intro/getting-started/install.html).
- Clone the repository to your local computer: `git clone git@github.com:nikcbg/tfe_move_state`.
- Go into the cloned repo on your computer: `cd tfe_move_state`.
- Create a new directory(folder1) inside `tfe_move_state` and go into the new directory.
- Into the new directory folder1 create a `main.tf` file with the following code:

```
resource "random_pet" "name" {
 length    = "4"
 separator = "-"
}

resource "null_resource" "hello" {
  provisioner "local-exec" {
    command = "echo Hello ${random_pet.name.id}"
  }
}

```
- Next execute `terraform init` to download the necessary plugins.
- Next execute `terraform plan` to create execution plan.
- Next execute `terraform apply` to create the new resources.
- The output should display:
```
null_resource.hello: Creating...
null_resource.hello: Provisioning with 'local-exec'...
null_resource.hello (local-exec): Executing: ["/bin/sh" "-c" "echo Hello sharply-only-positive-sunbeam"]
null_resource.hello (local-exec): Hello sharply-only-positive-sunbeam
null_resource.hello: Creation complete after 0s (ID: 1687949221779117505)

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```
### Module creation and move the state

- Create a new directory in `tfe_move_state` and name it `folder2`.
- Create a file `module.tf` in `folder2` directory with the following code:

  ```
   resource "random_pet" "name" {
   length    = "4"
   separator = "-"
   }

  output "display" {
  value = "${random_pet.name.id}"
  }

  ```
- Next edit the `main.tf` file located in `folder1` directory with the following code:

  ```
  module "example"{
  source = "../folder2"
  }
  resource "null_resource" "hello" {
  provisioner "local-exec" {
  command = "echo Hello ${module.example.display}"
  }
  }

  ```
- Next execute `terraform init` to to download the necessary plugins.
- Next move the `random_pet` resorce in `module.tf` file to the updated `main.tf` module file with the following command:
  - `terraform state mv random_pet.name module.example`, output shoudl display:
  ```
  Moved random_pet.name to module.example
  ```
- Next execute `terraform apply`, output should display:

  ```
  random_pet.name: Refreshing state... (ID: wrongly-daily-outgoing-camel)
  null_resource.hello: Refreshing state... (ID: 1929874788600161557)

  Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

  ```
### Move the state to Terraform Enterprise
- Next integrate your TFE with version control system (in this case GitHub) following this [instructions](https://www.hashicorp.com/resources/getting-started-with-terraform-enterprise#step-4-create-a-workspace).
- Next create a work space in TFE following this [instructions](https://www.hashicorp.com/resources/getting-started-with-terraform-enterprise#step-4-create-a-workspace).
- Next link your workspace with this repository by choosing GitHub as source and the repository name underneath it. 
- Next we need to authenticate to TFE so the existing state on your local computer gets copied to TFE:
  - go to TFE website and click on user settings in upper right corner.
  - then click on tokens on the left pane.
  - next name your token and click generate token.
  - make sure you copy and download your token and save it in secure place for future use.
- Next execute `export ATLAS_TOKEN=your_TFE_token_here` to authenticate with TFE.
- Next execute `terraform init` to initialize the new backend.
- Next execute `terraform apply`, teh output should display:

```
random_pet.name: Refreshing state... (ID: sharply-only-positive-sunbeam)
null_resource.hello: Refreshing state... (ID: 1687949221779117505)

Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

```
- You can see that no resources have been created. That's because the terraform state remains the same and resources were already created when we ran `main.tf` file. 

 --------------------------------------------------------------------------------------------

# terraform_import_example

### Purpose of the repository

The `terraform import` command is used to import existing infrastructure (in this case EC2 instance (Ubuntu 16.04 server) in AWS) in Terraform. The command currently can only import one resource at a time. This means you can't yet point Terraform import to an entire collection of resources.

---------------------------------------------------------------------------------------------------------------------

### How to use this repository

- install `terraform` from [here](https://www.terraform.io/downloads.html).
- setup Amazon Web Services (AWS) account [here](https://aws.amazon.com/).
- configure your AWS access keys [here](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys).
- configure your AWS access keys as environment variables so you can authenticate to your AWS account:

```
export AWS_ACCESS_KEY_ID="your access key id here"
export AWS_SECRET_ACCESS_KEY="your secret access key here"
```
- make sure you have running instance in AWS. 
- clone the repo on your computer by executing `git clone git@github.com:nikcbg/terraform_import_example.git`.
- go to the folder where you clone the repo `cd terraform_import_example.git`.
- execute `terraform init` to download the necessary plugins.
- execute `terraform import aws_instance.example i-abcd1234`
  - i-abcd1234 is the existing instance ID in AWS.
  - aws_instance.example is the name of the resource you are importing.
  - you will be asked to enter the region where the instance is running.
- the output of the `import` command should display the following:

```
provider.aws.region
  The region where AWS operations will take place. Examples
  are us-east-1, us-west-2, etc.

  Default: us-east-1
  Enter a value: us-east-1

aws_instance.example: Importing from ID "i-abcd1234"...
aws_instance.example: Import complete!
  Imported aws_instance (ID: i-abcd1234)
aws_instance.example: Refreshing state... (ID: i-abcd1234)

Import successful!

The resources that were imported are shown above. These resources are now in
your Terraform state and will henceforth be managed by Terraform.

```
- now you can manage the existing EC2 instance in AWS.

----------------------------------------------------------------------------------------------------------------

### Managing the existing resource and adding more resources

- this is very basic modification of the existing terraform code that will add more EC2 instances.
- add the below code to the existing code in the `main.tf` file:
  ```
  provider "aws" {
    region = "us-east-1"
  }
  resource "aws_instance" "example" {
    ami = "ami-0f9cf087c1f27d9b1"
    instance_type = "t2.micro"
    count = "5"
  }

  ```
  
- the code will create 5 EC2 instances in US east region that have baseline level of CPU (t2.micro)
- execute `terraform plan` after modifying the code, the output should display the following:

```
An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  + aws_instance.example[1]
  + aws_instance.example[2]
  + aws_instance.example[3]
  + aws_instance.example[4]

Plan: 4 to add, 0 to change, 0 to destroy.

```
- as you can see terraform will create only 4 resources (EC2 instances) in this case, this is because the fifth resource was imported initially and terraform will not recreate it.
- next execute `terraform apply` to apply the changes, the output should display the following:

```
aws_instance.example[4]: Creation complete after 27s (ID: i-0e29c8f37a83e6e27)
aws_instance.example[1]: Creation complete after 38s (ID: i-0ff0f40bb02d23806)
aws_instance.example[3]: Creation complete after 38s (ID: i-0ee0e01f751fb9d2d)
aws_instance.example[2]: Creation complete after 48s (ID: i-07569e6e68f6f44af)

Apply complete! Resources: 4 added, 0 changed, 0 destroyed.
```
- next you can destroy all resources by executing `terraform destroy`, the output should display the following:

```
Terraform will perform the following actions:

  - aws_instance.example[0]
  - aws_instance.example[1]
  - aws_instance.example[2]
  - aws_instance.example[3]
  - aws_instance.example[4]

Plan: 0 to add, 0 to change, 5 to destroy.

aws_instance.example[4]: Destruction complete after 54s
aws_instance.example[3]: Destruction complete after 54s
aws_instance.example[1]: Destruction complete after 1m15s
aws_instance.example[0]: Destruction complete after 1m15s
aws_instance.example[2]: Destruction complete after 2m51s

Destroy complete! Resources: 5 destroyed.
```
----------------------------------------------------------------------------------------------------------------
### Terraform Provisioners - a Last Resort

Terraform includes the concept of provisioners as a measure of pragmatism, knowing that there will always be certain behaviors that can't be directly represented in Terraform's declarative model.

However, they also add a considerable amount of complexity and uncertainty to Terraform usage. Firstly, Terraform cannot model the actions of provisioners as part of a plan because they can in principle take any action. Secondly, successful use of provisioners requires coordinating many more details than Terraform usage usually requires: direct network access to your servers, issuing Terraform credentials to log in, making sure that all of the necessary external software is installed, etc.

The following sections describe some situations which can be solved with provisioners in principle, but where better solutions are also available. We do not recommend using provisioners for any of the use-cases described in the following sections.

Even if your specific use-case is not described in the following sections, we still recommend attempting to solve it using other techniques first, and use provisioners only if there is no other option.

For more details about provisioners and code examples check the link https://www.terraform.io/docs/provisioners/#provisioners-are-a-last-resort

-------------------------------------------------------------------------------------------------------------
### Terraform Runs in Terraform Cloud

Terraform Cloud has three main workflows for managing runs, and your chosen workflow determines when and how Terraform runs occur. For detailed information, see:
- The UI/VCS-driven run workflow, which is the primary mode of operation.
- The API-driven run workflow, which is more flexible but requires you to create some tooling.
- The CLI-driven run workflow, which uses Terraform's standard CLI tools to execute runs in Terraform Cloud.

In more abstract terms, runs can be initiated by VCS webhooks, the manual "Queue Plan" button on a workspace, the standard terraform apply command (with the remote backend configured), and the Runs API (or any tool that uses that API).
https://www.terraform.io/docs/cloud/run/index.html#starting-runs

-------------------------------------------------------------------------------------------------------------