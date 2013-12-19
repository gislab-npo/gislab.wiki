WARNING: THIS IS A WORK IN PROGRESS !

**BIG FAT WARNING:** Server installed to virtual machine contains its own DHCP server. DHCP server access is restricted by MAC addresses when GISLAB_UNKNOWN_MAC_POLICY=deny. Do not change this configuration when you are connecting to your corporate LAN and always consult it with your sysadmin.  
You are absolutely safe to install with GISLAB_UNKNOWN_MAC_POLICY=allow on machine without ethernet connection to any existing LAN.

Installation will NOT modify anything on your host machine. Every operation is done inside of virtual.


## Software requirements
* VirtualBox (in our case ver. 4.3)
* Vagrant 1.3.3 or higher (in our case ver. 1.4.0)

## Installation under Linux, Windows 
* in our case Xubuntu 12.04.2 LTS and Windows 7

Note:  
All lines beginning with '$' (dollar) character are shell commands which must be run in terminal window (_Accessories > Terminal Emulator_) on Linux and in Command Prompt window (_Start > Accessories > Command Prompt_ or _Start > type 'cmd' and hit 'Enter'_) on Windows.  

On Windows you can open Command Prompt in chosen directory via _Shift + RightMouseClick_ on white space there and choose _'Open command window here'_

### Install VirtualBox (Linux)
* add VirtualBox repository’s key  
`$ wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -`
* add VirtualBox repository to system  
`$ sudo sh -c 'echo "deb http://download.virtualbox.org/virtualbox/debian precise contrib" >> /etc/apt/sources.list'`
* install VirtualBox  
`$ sudo apt-get update && sudo apt-get install virtualbox-4.3`

### Install VirtualBox (Windows)
* download VirtualBox installer from https://www.virtualbox.org/wiki/Downloads (VirtualBox for Windows hosts version)
* install VirtualBox by running the installer wizard using default settings


### Install Vagrant (Linux)
* download Vagrant from http://www.vagrantup.com/downloads.html
* install package  
`$ sudo dpkg -i ~/Downloads/vagrant-1.4.0-x86-64.deb` (replace with your filename)  
`$ sudo apt-get -f install`

### Install Vagrant (Windows)
* download Vagrant from http://www.vagrantup.com/downloads.html (Windows Universal version)
* install Vagrant by running the installer wizard using default settings
* after installation you will be asked to restart your PC

### Install Vagrant Box
* run command to download base operating system image  
`$ vagrant box add precise32 http://files.vagrantup.com/precise32.box` (version 0.2)  
or  
on Linux  
`$ vagrant box add precise32-canonical \`
`http://cloud-images.ubuntu.com/vagrant/precise/current/precise-server-cloudimg-i386-vagrant-disk1.box` (versions > 0.2)  
on Windows  
`$ vagrant box add precise32-canonical`
`http://cloud-images.ubuntu.com/vagrant/precise/current/precise-server-cloudimg-i386-vagrant-disk1.box` (versions > 0.2)
![RightClick and Paste command from here](images/quick-start/installation/cmd03_crop.png)  
![RightClick and Paste command from here](images/quick-start/installation/cmd04_crop.png)  

### Download GIS.lab
* download latest GIS.lab package from https://github.com/imincik/gis-lab/releases
* unpack GIS.lab package in your home directory

### Configure GIS.lab
* move to directory where you have extracted GIS.lab package
* open configuration file _config.cfg_ in plain text editor (Leafpad, Mousepad, Gedit on Linux or Notepad, Notepad++ on Windows)
* add client computers MAC address to GISLAB_CLIENTS_ALLOWED (recommended)
* or set GISLAB_UNKNOWN_MAC_POLICY=allow  
![config.cfg - Linux](images/quick-start/installation/config.cfg.png)

### Install GIS.lab
* navigate to directory where you have extracted GIS.lab package (you should already be there)
* run installation command. It can take to run from 20 minutes to 2 hours. If your computer contains multiple network adapters,
you will be asked to choose one. Select one corresponding to your wired network adapter (on Linux it is usually 'eth0')    
`$ vagrant up`  
![vagrant up - Linux](images/quick-start/installation/vagrant_up.png)


## Client machines launch
* enable LAN PXE boot in BIOS
* boot client machine from LAN


## GIS project
* log in to GIS.lab client machine using pre-installed _'lab1'_ account with password _'lab'_  
* copy example Natural Earth data from _~/Repository_ directory to _~/Share/lab1_ directory  

### Create GIS project
* launch 'GIS Project and Data Processing' application (QGIS) (GIS.lab > GIS Project and Data Processing)
* save empty project as _~Share/lab1/first.qgs_ (Project > Save as)
* add new SpatiaLite layers database connection (Layer > Add SpatiaLite Layer > New) and choose Natural Earth database in _~/Share/lab1/natural-earth/natural-earth.sqlite_
* load previously connected Natural Earth layers (Layer > Add SpatiaLite Layer > Connect) and select required layers (CTRL + left mouse click)
* set project projection to _EPSG:3857_ and activate on-the-fly CRS transformation in (Project > Project Properties > CRS) and click _Apply_  
* set OWS server extent (Project > Project Properties > OWS server > Advertised extent > Use Current Canvas Extent) and click _Apply_ 
* for better performance limit number of supported CRSs to _EPSG: 4326_ and _EPSG:3857_ (Project > Project Properties > OWS server > CRS restrictions > Used) and click _Apply_  
* finally save project again (Project > Save)

### Publish project on web with WebGIS
* open your project in Firefox web browser by choosing URL _http://web.gis.lab/?project=lab1/first.qgs_
![WebGIS](images/quick-start/gis-project/18_WebGIS.png)

### Shutting down client machine
* once you are done with your work, log out from client machine and choose _Shut down_ in _Preferences_ menu at login screen


## Shutting down GIS.lab
* to shut down whole GIS.lab server run halt command, which will take server virtual machine to _power off_ state. You will be able to turn it on again
by running _$vagrant up_ command. Make sure that you shut down GIS.lab server before shutting down your host machine.  
`$ vagrant halt`
