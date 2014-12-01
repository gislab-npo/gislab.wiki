Running GIS.lab virtual client mode is very useful when you want to keep working in your favorite operating system (for example your favorite Windows 7 OS) and still want to use GIS.lab environment. Virtual client runs in VirtualBox software, which is capable to run on Windows, Linux or Mac OSX operating systems.

## Installation
Download and install VirtualBox for your system from https://www.virtualbox.org/wiki/Downloads .

Create new virtual machine in VirtualBox (Machine > New) with following configuration:  
![VirtualBox client](images/virtualbox-client/vb-client-new.png)

Do not create any virtual hard drive  
![VirtualBox client](images/virtualbox-client/vb-client-hard-drive.png)

Configure boot order to boot only from network and enable IO APIC (Settings > System)  
![VirtualBox client](images/virtualbox-client/vb-client-system.png)

Configure network adapter in bridged mode, make sure you select _PCnet-FAST III (Am79C973)_ as the adapter type and allow promiscuous mode for all (Settings > Network).  
_Paravirtualizad Network (virtio-net)_ provides much more better performance over _PCnet-FAST III (Am79C973)_, but requires to boot over HTTP (TODO: add HTTP boot howto).

Set MAC address of network adapter to '020000000000'. This MAC address is always allowed to connect to GIS.lab server, even without explicit configuration (Settings > Network > Advanced).  
![VirtualBox client](images/virtualbox-client/vb-client-system-network.png)

Start _GIS.lab client_ virtual machine, log in and enjoy.
![VirtualBox client](images/virtualbox-client/gislab-vb-client-qgis.jpg)

## Additional configuration
To set custom client display resolution run following command on host machine  
`$ VBoxManage controlvm "GIS.lab client" setvideomodehint <xresolution> <yresolution> 32`  
for example  
`$ VBoxManage controlvm "GIS.lab client" setvideomodehint 1000 660 32`


Continue with [Physical client](Physical-Client).


