HTTP boot is an alternative boot method for launching GIS.lab Desktop clients, which offers some advanced features and allows to boot if multiple DHCP boot servers or GIS.lab servers exists in network. Here is a list of notable advantages of HTTP boot over PXE:

* it is the only way to boot if multiple DHCP boot servers or GIS.lab servers exists in network
* it allows to manually choose target GIS.lab server which is very handy if multiple GIS.lab servers are running in one network
* on some machines it is easier to boot from HTTP (which is actually done by booting from USB stick) than to setup PXE boot
* boot process is faster
* it allows to use para-virtualized network adapter for Virtual clients (VirtualBox), which is many times faster than network adapter used for PXE

There are two possible choices to choose from - _Automatic GIS.lab server detection_ and _Manual GIS.lab server detection_.

![HTTP boot](images/http-boot/http-boot-menu.png)

## Automatic GIS.lab server detection
This mode will run DHCP request to set initial network DNS server configuration. It will use the first response from any DHCP server in network. Than it will try to boot from _http://boot.gis.lab_.
This means, that if DHCP server response was from GIS.lab server, it will boot from it. If that response was from some third-party DHCP server running in LAN, it will fail unless DNS server it provided will be aware of _boot.gis.lab_.
It also means, that if multiple GIS.lab server instances are running in LAN, it is not possible to predict which one will be used.

## Manual GIS.lab server detection
Manual GIS.lab server detection can be used for manual selection of GIS.lab server used for client machine boot.
This means, that it is not vulnerable from third-party DHCP responses and it is possible to choose particular GIS.lab server if multiple ones are running in LAN.

GIS.lab server selection is done by entering value of _GISLAB_NETWORK_ configuration variable from your GIS.lab configuration after choosing _Manual GIS.lab server detection_ in menu.
![HTTP boot](images/http-boot/http-boot-network-selection.png)