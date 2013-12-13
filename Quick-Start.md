WARNING: THIS IS A WORK IN PROGRESS !

## Software requirements
* VirtualBox (in our case ver. 4.3)
* Vagrant 1.3.3 or higher (in our case ver. 1.4.0)

## Installation under Linux OS (Xubuntu 12.04.2 LTS)
Note: All lines beginning with '$' (dollar) character are shell commands which must be run in terminal window  (_Accessories > Terminal Emulator_).

### Install VirtualBox
* add VirtualBox repository’s key  
`$ wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -`
* add VirtualBox repository to system  
`$ sudo sh -c 'echo "deb http://download.virtualbox.org/virtualbox/debian precise contrib" >> /etc/apt/sources.list'`
* install VirtualBox  
`$ sudo apt-get update && sudo apt-get install virtualbox-4.3`

### Install Vagrant
* download Vagrant from http://www.vagrantup.com/downloads.html
* install package  
`$ sudo dpkg -i ~/Downloads/vagrant-1.4.0-x86-64.deb` (replace with your filename)  
`$ sudo apt-get -f install`

### Install Vagrant Box
* run command to download base operating system image  
`$ vagrant box add precise32 http://files.vagrantup.com/precise32.box` (version 0.2)  
or  
`$ vagrant box add precise32-canonical \`
`http://cloud-images.ubuntu.com/vagrant/precise/current/precise-server-cloudimg-i386-vagrant-disk1.box` (versions > 0.2)

### Download GIS.lab
* download latest GIS.lab package from https://github.com/imincik/gis-lab/releases
* unpack GIS.lab package in Your home directory

### Configure GIS.lab
* move to directory where You have extracted GIS.lab package
* open configuration file _config.cfg_ in plain text editor (Leafpad, Mousepad, Gedit)
* add client computers MAC address to GISLAB_CLIENTS_ALLOWED (recommended)
* or set GISLAB_UNKNOWN_MAC_POLICY=allow

### Install GIS.lab
* run installation command (it can take from 20 minutes to 2 hours)  
`$ vagrant up`

### Halt GIS.lab
* run halt command  
`$ vagrant halt`


## Installation under Windows
## Working with GIS.lab on client PC
