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
$ ip addr add $GISLAB_NETWORK.199/24 dev eth0
```
remove it with
```
$ ip addr del $GISLAB_NETWORK.199/24 dev eth0
```