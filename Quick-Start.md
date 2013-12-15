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


## Installation under Windows (MS Windows 7 recommended)
Note: All lines beginning with '>' (greater than) character are commands that must be run in Command Prompt window (_Start > Accessories > Command Prompt_ or _Start > type 'cmd' and hit 'Enter'_).

### Install VirtualBox
* download VirtualBox installer from https://www.virtualbox.org/wiki/Downloads (VirtualBox for Windows hosts version)
* install VirtualBox by running the installer with default settings

### Install Vagrant
* download Vagrant from http://www.vagrantup.com/downloads.html (Windows Universal version)
* install Vagrant by running the installer with default settings
* after installation you will be asked to restart your PC

### Install Vagrant Box
* open Command Prompt window and run command  
 `> vagrant box add precise32 http://files.vagrantup.com/precise32.box` (GIS.lab version 0.2)  
* or  
 `> vagrant box add precise32-canonical http://cloud-images.ubuntu.com/vagrant/precise/current/`  
`precise-server-cloudimg-i386-vagrant-disk1.box` (GIS.lab versions > 0.2)

### Download GIS.lab
* download latest GIS.lab package from https://github.com/imincik/gis-lab/releases
* unpack GIS.lab package in your desired directory

### Configure GIS.lab
* navigate to directory where you have extracted GIS.lab package
* edit configuration file _config.cfg_ using plain text editor (Notepad, Notepad++ recommended)
* add client computers MAC addresses to GISLAB_CLIENTS_ALLOWED (recommended)
* or set GISLAB_UNKNOWN_MAC_POLICY=allow

### Install GIS.lab
* navigate to directory where you have extracted GIS.lab package (you should already be there)
* open Command Prompt in that directory via _Shift + RightMouseClick_ on white space there and choose _'Open command window here'_
* run GIS.lab installation command (it can take from 20 minutes to 2 hours)  
`> vagrant up`

### Suspend or Halt GIS.lab
* in GIS.lab directory Command Prompt run  
`> vagrant suspend` for suspending your GIS.lab server  
`> vagrant halt` for stopping (halting) your GIS.lab server


## Client machines launch
* enable LAN PXE boot in BIOS
* boot client machine from LAN


## Create Your first GIS project
* log in to GIS.lab client machine using pre-installed _'lab1'_ account with password _'lab'_  
* copy example Natural Earth data to _~Share_ directory  

### Create GIS project
* launch 'GIS Project and Data Processing' application (QGIS) (GIS.lab > GIS Project and Data Processing)
* save empty project as  _~Share/lab1/first.qgs_  
* load Natural Earth data layers  
* set project projection to _EPSG:3857_ and activate on-the-fly CRS transformation in (File > Project Properties > CRS) and click _Apply_  
* set OWS server extent (File > Project Properties > OWS server) and click _Apply_  
* for better performance limit number of supported CRSs to _EPSG: 4326_ and _EPSG:3857_ (File > Project Properties > OWS server > CRS restrictions > Used) and click _Apply_  
* finally save project again (File > Save)

### Publish project on web with WebGIS
* open Your project in Firefox web browser by choosing URL _http://web.gis.lab/?project=lab1/first.qgs_

