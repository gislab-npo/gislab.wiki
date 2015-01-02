This page tries to document some of the most common network configurations used when deploying GIS.lab.

# GIS.lab server running in VirtualBox
We assume, that GIS.lab is installed to VirtualBox using Vagrant as it is documented on [Quick Start](wiki/Quick-Start) page.

# GIS.lab Unit
We assume, that GIS.lab Unit machine it is installed as it is documented on [GIS.lab Unit](wiki/GIS.lab-Unit) page.

## Existing LAN with DHCP server
**Description**: GIS.lab Unit is deployed in existing LAN which already contains DHCP server and it is connected to Internet.

## Separate network
**Description**: GIS.lab Unit is deployed in separate network with only GIS.lab members are connected. Internet access is provided by laptop running Linux which is connected to Internet via wifi and to GIS.lab network via Ethernet cable. Network contains only GIS.lab machines.