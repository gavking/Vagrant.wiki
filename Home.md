##Requirements for Vagrant

Download and install VirtualBox. Do not open VirtualBox or create a virtual machine. This will be handled by Vagrant.  
Download and install Vagrant. Linux package managers may install an older version so use the download page.

##Setting up a new vagrant box

Go to http://www.vagrantbox.es/ to see all the available boxes and to get the URL for them

`vagrant box list`  //shows you which boxes are on the local machine

`vagrant box add {title} {url}`  //grabs the iso from the URL. Be sure to give the new box a meaningful title!

`vagrant box list`  //list all current boxes and check the box was added

Create a new folder and cd into it

Ordinarily at this point you would run `vagrant init`. Instead clone this repo which has a good starter vagrantfile, which is a config file:
`git clone https://github.com/gavking/Vagrant.git`

Copy the vagrantfile and vm_provision folders up a level and delete the repo folder created by git

Makes these edits to vagrantfile:
* change config.vm.box = "trusty64" to reflect the name of the new vagrant box
* change the IP address as necessary

The vagrantfile references a bash script which will run once the box is started. Edit this to customise the box further.

##Starting the vagrant box

`vagrant up`  //run this form the directory. The first time you run this it will setup the box which takes a little while, after that this command will simply start the box

##Managing files with vagrant box

During the setup the host local folder was linked to a "vagrant" folder at the root level in the vagrantbox. 
(you can see this folder by ssh’ing into the box and doing “cd /” and an “ls”). You can now simply put project files in your local folder (e.g. index.html) and they will be transferred auto-magically to the vagrant box. No need to ftp them over to the box.

##SSH into vagrant box

`vagrant ssh`  //if you have ssh client in your path, otherwise this will give you the connection details for use with pUTTY. These are the usual connection details which use Port Forwarding from the local host:

Hostname: 	127.0.0.1
Port: 		2222
Username:	vagrant
Password:	vagrant

##Managing Vagrant Boxes

`vagrant global-status`  //lists all vagrant boxes including their ID and status
`vagrant suspend boxID`  //suspends a specific box by its ID. Suspended boxes are quicker to start.
`vagrant up boxID` //starts a specific box
`vagrant provision`  //if config changes were made then run this to update the box
`vagrant halt`  //gracefully shutdown the machine but slower to restart


##Deleting a box

`vagrant box list`  //to get the name of the box
`vagrant box remove box-name`  //to remove the box
`vagrant destroy`  // removes all trace of machine

If a box has multiple providers, the exact provider must be specified with the --provider flag. If a box has multiple versions, you can select what versions to delete with the --box-version flag e.g.
`vagrant box remove laravel/homestead --box-version=0.1.7`

