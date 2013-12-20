### IP addresses
GIS.lab server: $GISLAB_NETWORK.5  
GIS.lab clients: $GISLAB_NETWORK.100-250


### User accounts
By default, user accounts specified in GISLAB_USER_ACCOUNTS_AUTO are created automatically after installation. For now, password of every user account is _'lab'_.
You can also create or delete additional accounts manually:
* '$ vagrant ssh -c "sudo gislab-adduser <username>"' - create account
* '$ vagrant ssh -c "sudo gislab-deluser <username>"' - delete account


### File sharing
GIS.lab offers out-of-box file sharing solution inside its LAN. All client users can find three different shared
directories in their home directory, each one with different access policy:
* Repository: directory with read-only permissions for users
* Share: directory with read permissions for anybody and write permissions for file owner
* Barrel: directory with read and write permissions for all files for all users

It is possible to mount 'Barrel' shared directory from host machine using 'utils/mount-barrel.sh' script. It is always good idea to umount it before shutting down GIS.lab server. If forgotten try to umount it with '-fl' options.


### Upgrade
Currently, in this phase of development we provide only hard upgrade process where whole system including data is going to be replaced. Later we will add much more sophisticated approach. Please backup your data !

Update GIS.lab sources
```
$ git pull
```

Shutdown all client machines and destroy server
```
$ vagrant destroy
```

Install new version
```
$ vagrant up
```


### Tips
Add secondary IP address to host machine to enable connection from host machine to client machines
```
$ ip addr add $GISLAB_NETWORK.2/24 dev eth0
```
remove it with
```
$ ip addr del $GISLAB_NETWORK.2/24 dev eth0
```