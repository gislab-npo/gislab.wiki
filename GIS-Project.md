GIS.lab projects are created in application called _GIS.lab Desktop_, which is our fork of QGIS improved with bug fixes and features. GIS.lab Web application will automatically load all project's configuration and will try its best to produced equivalent project in web.

Following steps will create simplest possible GIS project and will publish it on web.


## Log in
* log in to GIS.lab session using 'lab1' user credentials

![client-login](images/quick-start/gis-project/client-login.png)  


## Data preparation
* create working directory called _my-first-project_ in _~/Projects_ directory
* copy example SpatiaLite database file _~/Repository/gislab-project/natural-earth/natural-earth.sqlite_ to _~/Projects/my-first-project_ directory

![first-project-copy-data](images/quick-start/gis-project/first-project-copy-data.png)


## Project creation
* launch _GIS.lab Desktop_ (_GIS.lab > GIS.lab Desktop_ applications menu). New project will be automatically created

![gislab-desktop-applications-menu](images/quick-start/gis-project/gislab-desktop-applications-menu.png)


* add SpatiaLite database file to _GIS.lab Desktop_ project (_Layer > Add SpatiaLite layer > New_)
* connect to database by pressing _Connect_ button

![first-project-connect-data](images/quick-start/gis-project/first-project-connect-data.png)


* load _counties_ layer by mouse selection and pressing _Add_ button

![first-project-countries-layer](images/quick-start/gis-project/first-project-countries-layer.png)


* set project title to _Countries of Central Europe_ (_Project > Project Properties > Project title_)

![first-project-title](images/quick-start/gis-project/first-project-title.png)


* save project as _~/Projects/my-first-project/europe.qgs_ (_Project > Save_)

![first-project-save-europe](images/quick-start/gis-project/first-project-save-europe.png)
