# Installation under linux OS – Xubuntu 12.04.2 LTS

## SOFTWARE REQUIREMENTS:
* Virtualbox (in our case ver. 4.12)
* Vagrant 1.3.3 or higher (in our case ver. 1.3.5)
* Git

## INSTALLATION:
**1. Install Virtualbox**
* install from Ubuntu Software Center

**2. Install vagrant**
* download vagrant box from http://www.vagrantup.com/downloads.html and choose ubuntu architecture 32-bit or 64-bit 
* then install downloaded package  vagrant_1.3.5_x86_64.deb 
* open terminal (Super + T) and run command: vagrant box add precise32 http://files.vagrantup.com/precise32.box

**3. Install Git**
open terminal and run command: sudo apt-get install git 

**4.** Download latest GIS.lab package from https://github.com/imincik/gis-lab/releases or http://imincik.github.io/gis-lab/ click on  Download ZIP File.

**5.** Extract given  gis-lab-0.2.0.zip  or  gis-lab-0.2.0.tar.gz  to your chosen directory (username/gis-lab-0.2.0).

**6.** Open  config.cfg  where you have two options to set-up allow client MAC addresses:
* add your MACs to GISLAB_CLIENTS_ALLOWED (recommended)
* or set GISLAB_UNKNOWN_MAC_POLICY=allow

**7.** Opent terminal and type cd gis-lab-0.2.0  and press  Enter.

**8.** Then type  vagrant up  and wait approx. 40 minutes.
* For managing created virtual server type  vagrant  in terminal.
* If you want to finish your work in server type command  vagrant halt.
* For building new version of gis-lab (for example 0.3.0) type command  vagrant destroy and repeat steps 4. - 8..

**9.** If you have running GIS.lab (you can check status typing command  vagrant status ), then you can connect client PCs by seting-up its BIOS for booting from LAN (PXE) (you can set-up this setting in Boot Menu – general by clicking F12 after power on client PC.


# WORKING WITH GIS.lab ON CLIENT PC
