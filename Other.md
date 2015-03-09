## Upgrade
GIS.lab upgrade procedure consists from three stepe - _server software upgrade_, _client images upgrade_ and _GIS.lab system itself upgrade_. Although, it is possible to run each step separately by hand, GIS.lab provisioner is designed as idempotent task, which is capable of both, GIS.lab installation and also upgrade. This means, that GIS.lab upgrade is performed by the same provisioner command as used for GIS.lab installation. Using GIS.lab provisioner for upgrade is recommended to keep all parts of GIS.lab in consistent state.

GIS.lab source code update (development version)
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


## Desktop client customization
Desktop client customization can be performed by updating client's system in chroot and rebuilding client image. Two administrator scripts are used to complete this action - _gislab-client-chroot_ to enter client's chroot and _gislab-client-image_ to rebuild updated image.

TODO: Example custom installation 


## Tests
Run tests with Vagrant
* set _GISLAB_TESTS_ENABLE: yes_ in _system/host_vars/gislab_vagrant_
```
$ vagrant provision --provision-with test
```

Run tests with Ansible
```
$ ansible-playbook --inventory=gislab-unit.inventory --private-key=<private-SSH-key-file> system/test.yml
```


## Tips
Add secondary IP address to host machine to enable connection from host machine to client machines
```
$ ip addr add $GISLAB_NETWORK.199/24 dev eth0
```
remove it with
```
$ ip addr del $GISLAB_NETWORK.199/24 dev eth0
```