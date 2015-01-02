This page tries to document some of the most common network configurations used for GIS.lab deployment. We also assume, that in all cases, machines are connected to Ethernet network with Gigabit switch and at least _CAT5 e_ Ethernet cables.

# GIS.lab server running in VirtualBox
We assume, that GIS.lab is installed on Linux laptop to VirtualBox virtual machine using Vagrant as it is documented on [Quick Start](Quick-Start) page.

## Existing LAN with DHCP server
**Description**: GIS.lab is deployed in existing LAN, which already contains DHCP server and many non GIS.lab machines and network is connected to Internet.

## Separate network
**Description**: GIS.lab is deployed in network specially created by GIS.lab vendor, where only GIS.lab machines are connected. Internet access is provided by host laptop's WiFi connection and it is connected to GIS.lab network via Ethernet cable. Network contains only GIS.lab machines.


# GIS.lab Unit
We assume, that GIS.lab Unit machine it is installed as it is documented on [GIS.lab Unit](GIS.lab-Unit) page.

## Existing LAN with DHCP server
**Description**: GIS.lab Unit is deployed in existing LAN which already contains DHCP server and many non GIS.lab machines and network is connected to Internet.

## Separate network
**Description**: GIS.lab Unit is deployed in network specially created by GIS.lab vendor, where only GIS.lab machines are connected. Internet access is provided by laptop running Linux which is connected to Internet via WiFi and to GIS.lab network via Ethernet cable. Network contains only GIS.lab machines.