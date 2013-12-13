WARNING: THIS IS A WORK IN PROGRESS !

## Software requirements
* VirtualBox (in our case ver. 4.2)
* Vagrant 1.3.3 or higher (in our case ver. 1.3.5)

Note: All lines beginning with '$' (dollar) character are shell commands which must be run in terminal window in _Accessories > Terminal Emulator_.

## Installation under Linux OS (Xubuntu 12.04.2 LTS)

### Install VirtualBox
* download supported VirtualBox version (4.1, 4.2, 4.3) from https://www.virtualbox.org/wiki/Linux_Downloads
* install package  
`$ sudo dpkg -i ~/Downloads/virtualbox-4.2_4.2.18-88780~Ubuntu~precise_amd64.deb` (replace with your filename)  
`$ sudo apt-get -f install`

### Install Vagrant
* download Vagrant from http://www.vagrantup.com/downloads.html
* install package  
`$ sudo dpkg -i vagrant-1.3.5-x86-64.deb` (replace with your filename)  
`$ sudo apt-get -f install`

### Install Vagrant Box
* run command to download base operating system image  
`$ vagrant box add precise32 http://files.vagrantup.com/precise32.box`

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
`$ vagrant up`


## Installation under Windows
## Working with GIS.lab on client PC
