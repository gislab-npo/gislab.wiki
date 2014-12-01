_This page describes GIS.lab installation in virtual machine using Vagrant and VirtualBox. Installation process will NOT modify anything on your host machine. Every operation is done inside of virtual machine._

**BIG FAT WARNING:** GIS.lab server contains its own DHCP server. DHCP server is used in almost every local network for automatic IP addresses assignment. Launching GIS.lab server without proper configuration can seriously break your network.   

Default _GISLAB_UNKNOWN_MAC_POLICY=deny_ configuration is used to restrict access to GIS.lab's DHCP server by MAC addresses. Do not change this configuration when you are connecting to your corporate LAN.  


Installation process will NOT modify anything on your host machine. Every operation is done inside of virtual machine.

All lines beginning with '$' (dollar) character are shell commands which must be run in command window. In most cases you can copy and paste commands from this page, but sometimes you will need to modify them little bit to suite to your conditions.  

**On Linux**, open terminal window in _Accessories > Terminal Emulator_ menu.  
![Terminal window on Linux](images/quick-start/installation/terminal-window-linux.png)

**On Windows**, open Command Prompt window in _Start > Accessories > Command Prompt_ or _Start > type 'cmd' and hit 'Enter'_ menu.  
You can open Command Prompt in chosen directory via _Shift + RightMouseClick_ on white space and choosing _'Open command window here'_.  
![RightClick and Paste command from here](images/quick-start/installation/cmd_windows.png)


## Terminology
* host machine - main machine where Vagrant, VirtualBox and GIS.lab package is installed
* GIS.lab server - GIS.lab server environment which runs as virtualized system on _host machine_
* client machine - machine which runs GIS.lab client system launched from LAN
* GIS.lab client - GIS.lab client environment which runs on _client machine_


## Installation on Linux and Windows 
### Software requirements
* host machine with working Linux, Windows or Mac OSX operating system (in our case Xubuntu 12.04.2 LTS and Windows 7)  
* VirtualBox (in our case ver. 4.3)  
* Vagrant 1.3.3 or higher (in our case ver. 1.4.1)  

### Install VirtualBox on Linux
* add VirtualBox repository’s key  
`$ wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -`
* add VirtualBox repository to system  
`$ sudo sh -c 'echo "deb http://download.virtualbox.org/virtualbox/debian precise contrib" >> /etc/apt/sources.list'`
* install Dynamic Kernel Module Support Framework  
`$ sudo apt-get update && sudo apt-get install dkms`
* install VirtualBox  
`$ sudo apt-get install virtualbox-4.3`

### Install VirtualBox on Windows
* download VirtualBox installer from https://www.virtualbox.org/wiki/Downloads (VirtualBox for Windows hosts version)
* install VirtualBox by running the installer wizard using default settings

### Install Vagrant on Linux
* remove previously downloaded Vagrant packages  
`$ rm -vf ~/Downloads/vagrant_*.deb`  
* download Vagrant from http://www.vagrantup.com/downloads.html
* install package  
`$ sudo dpkg -i ~/Downloads/vagrant_*.deb`  
`$ sudo apt-get -f install`

### Install Vagrant on Windows
* download Vagrant from http://www.vagrantup.com/downloads.html (Windows Universal version)
* install Vagrant by running the installer wizard using default settings
* after installation you will be asked to restart your PC

### Install Vagrant Box on Linux and Windows
* run command to download base operating system image (you can run this command from whatever directory)  

```
$ vagrant box add precise32-canonical \
http://cloud-images.ubuntu.com/vagrant/precise/current/precise-server-cloudimg-i386-vagrant-disk1.box
```

**Note:** remove backslash character _(\\)_ on Windows. On Linux, backslash character is used to split long commands for better readability.


### Download GIS.lab
* download latest GIS.lab package from https://github.com/imincik/gis-lab/releases/latest
* unpack GIS.lab package in your working directory

### Configure GIS.lab
* move to directory where you have extracted GIS.lab package
* open configuration file _config.cfg_ in plain text editor (Leafpad, Mousepad, Gedit on Linux or Notepad, Notepad++ on Windows)
* add client machines MAC addresses to GISLAB_CLIENTS_ALLOWED (recommended)  
![config.cfg - Linux](images/quick-start/installation/config.cfg.png)  
or  
set GISLAB_UNKNOWN_MAC_POLICY=allow to allow all MACs (see warning at a top of this page)  

### Install GIS.lab
* move to directory where you have extracted GIS.lab package (you should already be there)
* run installation command. It can take to run from 20 minutes to few hours, depending on your machine and Internet speed.  
If your machine contains multiple network adapters, you will be asked to choose one. Select one corresponding to your wired network adapter (on Linux it is usually 'eth0')    
`$ vagrant up`  
![vagrant up - Linux](images/quick-start/installation/vagrant_up.png)


## Client machines launch
It is possible to launch GIS.lab client in two modes - [Physical client](Physical-Client) or [VirtualBox client](VirtualBox-Client) mode.  

If you do not changed value of GISLAB\_UNKNOWN\_MAC\_POLICY in configuration file config.cfg to _allow_, you need to allow MAC address of each client in GISLAB\_CLIENTS\_ALLOWED configuration.  

If you do not know MAC addresses of client machines, good way to collect them, is to simply try to boot them from GIS.lab server and than run following command to get list of denied MAC addresses on server.   
`$ vagrant ssh -c "sudo grep -e 'DHCPDISCOVER.*no free leases' /var/log/syslog"`  

Add those addresses to GISLAB\_CLIENTS\_ALLOWED configuration and do not forget to run `$ vagrant ssh -c "sudo gislab-clients-allowed"` to load them.  


## GIS.lab project
**Following steps are created from the perspective of user _'lab1'_. If you choose to use another user account, replace string _'lab1'_ with your user name in all steps.**

* log in to GIS.lab client machine using pre-installed _'lab1'_ account with password _'lab'_  
* copy example Natural Earth data from _~/Repository_ directory to _~/Share/lab1_ directory    
![copy_data](images/quick-start/gis-project/01c_copy_data.png)  

### Create project
* launch 'GIS Project and Data Processing' application (QGIS) (GIS.lab > GIS Project and Data Processing)  
![Qgis](images/quick-start/gis-project/02_path_GisProject.png)  

* save empty project as _~Share/lab1/first.qgs_ (Project > Save as)  
![Save1](images/quick-start/gis-project/03_Save_as.png)  
![Save2](images/quick-start/gis-project/04_Save_as2.png)   

* add new SpatiaLite layers database connection (Layer > Add SpatiaLite Layer > New) and choose Natural Earth database in _~/Share/lab1/natural-earth/natural-earth.sqlite_  
![Add1](images/quick-start/gis-project/05_Add_data.png)    
![Add2](images/quick-start/gis-project/06_Add_data2.png)    
 
* load previously connected Natural Earth layers (Layer > Add SpatiaLite Layer > Connect) and select required layers (CTRL + left mouse click)  
![Add3](images/quick-start/gis-project/07_Add_data3.png)   
![View](images/quick-start/gis-project/08_Loading_data.png)   

* set project projection to _EPSG:3857_ and activate on-the-fly CRS transformation in (Project > Project Properties > CRS) and click _Apply_    
![Properties](images/quick-start/gis-project/09_Project_properties.png)    
![CRS1](images/quick-start/gis-project/10_Project_properties_CRS.png)  
![CRS1](images/quick-start/gis-project/11_Project_properties_CRS_filter.png)  
![CRS-view](images/quick-start/gis-project/12_project_WGS.png)   

* set OWS server extent (Project > Project Properties > OWS server > Advertised extent > Use Current Canvas Extent) and click _Apply_    (you can set-up optional "Service Capabilities" for title of OWS server)
![OWS1](images/quick-start/gis-project/13_Project_properties_OWS.png)    
![OWS2](images/quick-start/gis-project/14_Project_properties_OWS_capabilities.png)   
![OWS3](images/quick-start/gis-project/15_Project_properties_OWS_adv_extent.png)    

* for better performance limit number of supported CRSs to _EPSG: 4326_ and _EPSG:3857_ (Project > Project Properties > OWS server > CRS restrictions > Used) and click _Apply_    
![OWS4](images/quick-start/gis-project/16_Project_properties_OWS_CRS_restrictions.png)    

* finally save project again (Project > Save)  
![Save_project](images/quick-start/gis-project/17_Project_save.png)

### Publish project with WebGIS
* publish your project by clicking on WebGIS icon and pressing 'Publish' button in dialog window
![WebGIS](images/quick-start/gis-project/18_Project_publish.png)

* enjoy WebGIS application
![WebGIS](images/quick-start/gis-project/19_WebGIS.png)

### Shut down
* once you are done with your work, log out from client machine and choose _Shut down_ in _Preferences_ menu at login screen
* to shut down whole GIS.lab server run _$ vagrant halt_ command, which will take server virtual machine to _power off_ state.
Make sure that all client machines are off before running this command. You will be able to turn it on again by running _$ vagrant up_ command.
`$ vagrant halt`
