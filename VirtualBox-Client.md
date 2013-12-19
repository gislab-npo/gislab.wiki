_Added in version 0.3._

Since GIS.lab 0.3 (currently under development) there is a full support for launching GIS.lab client in VirtualBox. This feature is very useful when you do not want to switch your machine to GIS.lab client system and still want to use GIS.lab. VirtualBox client is provided for Windows, Linux or Mac OSX operating systems.

## Installation
Download and install VirtualBox for your system from https://www.virtualbox.org/wiki/Downloads .

Create new virtual machine in VirtualBox (Machine > New) with following configuration:
* you do not need to create any virtual hard drive  
* configure boot order to boot only from network (and enable IO APIC) (Settings > System)
* configure network adapter in bridged mode; make sure you select the PCnet-FAST III (Am79C973) as the adaptor type; allow promiscuous mode for all (Settings > Network)

![VirtualBox client](images/gislab-vb-client-qgis.jpg)
