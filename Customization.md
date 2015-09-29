## GIS.lab Desktop client customization
GIS.lab Desktop client can be customized by running standard Linux/Ubuntu commands in isolated environment called _chroot_. Two administrator scripts are used to perform this action - _gislab-client-shell_ to enter client's chroot and _gislab-client-image_ to rebuild updated image.  

Note, that client's chroot and resulting image are always restored to original state after every GIS.lab upgrade, so customization must be applied again (this behaviour is planed to be changed in future).

### Backup
It is very good idea to backup client's chroot and image in case if something will go wrong in process of customization or rollback is required. Backup operation can be done by simple backup of chroot directory and client image file. Approximate total backup size is 2 GB.

* create backup of client's chroot directory
```
$ sudo tar cjf /mnt/backup/client-desktop-root-`date -I`.tar.bz2 /opt/gislab/system/clients/desktop/root
```

* create backup of client's image
```
$ sudo cp -a /opt/gislab/system/clients/desktop/image /mnt/backup/client-desktop-image-`date -I`
```

### Example custom installation of latest GDAL version from source code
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

