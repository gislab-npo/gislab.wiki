Physical client mode is preferred way of launching GIS.lab client, because it provides best performance. It will run GIS.lab client session on client machine instead of original operating system installed (if any) on hard drive. Original operating system will stay untouched and will be ready to run again after GIS.lab client is shut down.

To run physical client steps below:  
* connect host machine (GIS.lab server) and client machines via gigabit switch and cable (CAT 5e or higher)  
* on client machines enable LAN PXE boot in BIOS. Often you can find this option under _Network Boot_ or _Boot Services_. On newer computers you have to enable _Legacy Mode_.  
* boot client machines from LAN. On most computers you can launch LAN boot by pressing F12 key at start.