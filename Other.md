## GIS.lab upgrade
GIS.lab upgrade procedure consists from three steps - _server software upgrade_, _client images upgrade_ and _GIS.lab system itself upgrade_. Although, it is possible to run each step separately by hand, GIS.lab provisioner is designed as idempotent task, which is capable of both, GIS.lab installation and also upgrade. This means, that GIS.lab upgrade is performed by the same provisioner command as used for GIS.lab installation. Using GIS.lab provisioner for upgrade is recommended to keep all parts of GIS.lab in consistent state.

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


## GIS.lab client customization
Desktop client customization can be performed in two ways:
* by installation of additional software from Ubuntu repositories
* by direct customization of client's system in chroot 

### Installation of additional software from Ubuntu repositories
To install additional software from Ubuntu repositories add custom repositories to GIS.lab installation by _GISLAB_APT_CUSTOM_REPOSITORIES_ variable and list of desired software by _GISLAB_CLIENT_INSTALL_PACKAGES_.  

Note, that adding repository to _GISLAB_APT_CUSTOM_REPOSITORIES_ also affects server installation, which means that if added repository contains newer versions of packages than original repositories used in GIS.lab, this software will be upgraded on server.

### Direct customization of client's system in chroot
Direct client's system customization in chroot is more powerful method, which allows to perform any possible system modification. Two administrator scripts are used to complete this action - _gislab-client-shell_ to enter client's chroot and _gislab-client-image_ to rebuild updated image.  

Note, that client's chroot and resulting image are always restored to original state after every GIS.lab upgrade, so customization must be applied again.

#### Example custom installation of latest GDAL version from source code
* backup client's chroot and image (total backup size is 2 GB, can take long time)
```
$ sudo cp -a /opt/gislab/system/clients/desktop/image /mnt/backup/client-desktop-image-`date -I`
$ sudo tar cjf /mnt/backup/client-desktop-root-`date -I`.tar.bz2 /opt/gislab/system/clients/desktop/root
```

* enter client's chroot
```
$ sudo gislab-client-shell -i
```

* compile and install GDAL
```
$ apt-get -y install g++ subversion
$ cd /tmp
$ svn checkout https://svn.osgeo.org/gdal/trunk/gdal gdal
$ cd gdal
$ ./configure
$ make
$ make install
```

* leave client's chroot
```
$ exit
```

* build updated image
```
$ sudo gislab-client-image
```

Do not forget to set LD_LIBRARY_PATH variable on client before running GDAL commands
```
$ export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
$ /usr/local/bin/ogr2ogr --version
GDAL 2.0.0dev, released 2014/04/16
```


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