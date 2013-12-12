## Software requirements:
* Virtualbox (in our case ver. 4.12)
* Vagrant 1.3.3 or higher (in our case ver. 1.3.5)
* Git

## Installation under Linux OS (our case Xubuntu 12.04.2 LTS):
**1. Install Virtualbox**
* install from Ubuntu Software Center

**2. Install Vagrant**
* download vagrant box from http://www.vagrantup.com/downloads.html and choose ubuntu architecture 32-bit or 64-bit 
* then install downloaded package _vagrant-1.3.5-x86-64.deb_
* open terminal (Super + T) and run command: _vagrant box add precise32 http://files.vagrantup.com/precise32.box_

**3. Install Git**
* open terminal and run command: _sudo apt-get install git_ 

**4.** Download latest GIS.lab package from https://github.com/imincik/gis-lab/releases or http://imincik.github.io/gis-lab/ click on Download ZIP File.

**5.** Extract given _gis-lab-0.2.0.zip_  or _gis-lab-0.2.0.tar.gz_ to your chosen directory (username/gis-lab-0.2.0).

**6.** Open  _config.cfg_  where you have two options to set-up allow client MAC addresses:
* add your MACs to GISLAB_CLIENTS_ALLOWED (recommended)
* or set GISLAB_UNKNOWN_MAC_POLICY=allow

**7.** Open terminal and type _cd gis-lab-0.2.0_  and press _Enter_.

**8.** Then type _vagrant up_ and wait approx. 40 minutes.
* For managing created virtual server type _vagrant_ in terminal.
* If you want to finish your work in server type command _vagrant halt_.
* For building new version of gis-lab (for example 0.3.0) type command _vagrant destroy_ and repeat 4th - 8th steps.

**9.** If you have running GIS.lab (you can check status typing command _vagrant status_), then you can connect client PCs by seting-up its BIOS for booting from LAN (PXE) (you can set-up this setting in Boot Menu – general by clicking F12 after power on client PC.

## Installation under Windows


## Working with GIS.lab on client PC
