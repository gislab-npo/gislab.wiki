_Added in version 0.3._

One of a goals of GIS.lab project is to provide clean, uniform and predictable environment which can be easily used for GIS software development and testing. To enable this feature set GISLAB_CLIENT_GIS_DEVELOPMENT_SUPPORT="yes" in configuration file, which will install compilers, some common build dependencies and developer tools like QtCreator (list of installed software is currently evaluated). If you are missing some software, you can still add it to GISLAB_CLIENT_INSTALL_PACKAGES.

### QGIS development
GIS.lab project is heavily based upon QGIS features, therefore it provides also some scripts to automate development and testing work flow. These scripts should be run on client machine. 
* _gislab-dev-qgis-install_ - this script will download latest QGIS source code and make install
* _gislab-dev-qgis_ - this script will run installed development version