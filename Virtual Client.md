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
_Paravirtualizad Network (virtio-net)_ provides much more better performance over _PCnet-FAST III (Am79C973)_, but requires to boot with different method (HTTP boot) (TODO: add HTTP boot howto).
![VirtualBox client](images/virtualbox-client/vb-client-system-network.png)

Open _Advanced_ options and make a note of assigned _MAC Address_. It will be needed in next step.

Log in to GIS.lab server and allow your client machine to connect. 
```
$ vagrant ssh gislab_vagrant
$ gislab-machine -a <MAC-address-of-virtual-client-machine>
```

Start _GIS.lab client_ virtual machine, log in and enjoy.
![VirtualBox client](images/virtualbox-client/gislab-vb-client-qgis.jpg)

## Additional configuration
To set custom client display resolution run following command on host machine  
`$ VBoxManage controlvm "GIS.lab client" setvideomodehint <xresolution> <yresolution> 32`  
for example  
`$ VBoxManage controlvm "GIS.lab client" setvideomodehint 1000 660 32`


Continue with [Physical client](Physical-Client).


