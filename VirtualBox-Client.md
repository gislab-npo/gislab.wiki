_Added in version 0.3._

Since GIS.lab 0.3 (currently under development) there is a full support for launching GIS.lab client in VirtualBox. This feature is very useful when you want to keep working in your favorite operating system (for example your favourite Windows 7 OS) and still want to use GIS.lab. VirtualBox client is provided for Windows, Linux or Mac OSX operating systems.

## Installation
Download and install VirtualBox for your system from https://www.virtualbox.org/wiki/Downloads .

Create new virtual machine in VirtualBox (Machine > New) with following configuration:  
![VirtualBox client](images/virtualbox-client/vb-client-new.png)

Do not create any virtual hard drive  
![VirtualBox client](images/virtualbox-client/vb-client-hard-drive.png)

Configure boot order to boot only from network and enable IO APIC (Settings > System)  
![VirtualBox client](images/virtualbox-client/vb-client-system.png)

Configure network adapter in bridged mode, make sure you select the PCnet-FAST III (Am79C973) as the adaptor type and allow promiscuous mode for all (Settings > Network)  
![VirtualBox client](images/virtualbox-client/vb-client-system-network.png)

Enjoy  
![VirtualBox client](images/virtualbox-client/gislab-vb-client-qgis.jpg)

## Additional configuration
To set custom client display resolution run following command on host machine  
`$ VBoxManage controlvm "GIS.lab client" setvideomodehint <xresolution> <yresolution> 32`  
for example  
`$ VBoxManage controlvm "GIS.lab client" setvideomodehint 1000 660 32`


