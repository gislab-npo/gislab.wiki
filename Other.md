## Upgrade
Update GIS.lab sources
```
$ git pull
```

Upgrade with Vagrant
```
$ vagrant provision
```

Upgrade with Ansible
```
$ ansible-playbook --inventory=gislab-unit.inventory --private-key=<private-SSH-key-file> system/gislab.yml
```


### Tips
Add secondary IP address to host machine to enable connection from host machine to client machines
```
$ ip addr add $GISLAB_NETWORK.199/24 dev eth0
```
remove it with
```
$ ip addr del $GISLAB_NETWORK.199/24 dev eth0
```