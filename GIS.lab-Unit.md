# Hardware
* Intel NUC CPU Intel Core i5 Ivy Bridge DC53427HYE
* 8 GB RAM KINGSTON KVR16S11/8
* mSata SSD 525 Series, 60GB

# Software requirements
* latest GIS.lab source code from Git repository

# Installation
## Basic operating system installation
GIS.lab runs only with Ubuntu 12.04 Precise. Following steps will guide you to install basic operating system with default 'ubuntu' user, password 'ubuntu' created. Network setting is configured to automatically obtain IP address from DHCP server.

* download latest Ubuntu 12.04 Precise AMD 64 server installation ISO image from http://releases.ubuntu.com/precise

* go to directory _gislab-unit_ and use script _gislab-unit-iso.sh_ to create GIS.lab Unit installation ISO image from Ubuntu image downloaded in previous step. Run _gislab-unit-iso.sh -h_ to see required options

* prepare bootable installation USB stick from GIS.lab Unit ISO image created in previous step. In Ubuntu you can use _Startup Disk Creator_ application.

* insert USB stick prepared in previous step to GIS.lab Unit machine, power it on, press ?? key to run boot manager and select boot from USB. Then, fully automatic installation should start. When finished, machine will be turned of.

* remove USB stick used for installation
