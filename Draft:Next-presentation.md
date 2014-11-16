# GIS.lab - rapidly deployed free and collaborative GIS data processing and publication system

### Situation
* Great opportunity to solve a lot of current problems in every corner of the world using spatially based technologies
* Every such solution is essentially based on processing amount of spatial and non-spatial data where effective collaboration can provide huge benefit
* Lot of big problems must be solved in very hard conditions (missing or bad Internet connection, electric power outages, bad or old hardware)
* Problems must be solved quickly and without unnecessary money spending 
* Usage of FOSS software seems to be logical decision
* Education is a key word to move forward

### Problems
* Preparation of suitable spatial data is very complex task (data capturing and processing; conversions between multiple formats, coordinate systems; usage of many different sources - databases, web services)
* Multiple tools with  inconsistent behavior are needed to solve ONE problem
* It is still complicated even to install and configure some FOSS GIS software (mostly server software)
* FOSS software bugs are sometimes fixed only in NEXT version which is introducing another bugs - missing long term support versions (QGIS)

* Expert knowledge and experience is needed to design complex solutions
* Effective solutions must be well integrated and consistent, not based on mixture of independent single applications
* Maintenance is expensive
* Horizontal computing power scaling and personal scaling is still a challenge

* Solving all problems with specialized web apps is nice idea, but it is expensive for short-term projects and not suitable for power users or scientists or in places without Internet connection
* Cloud technologies are definitely big step forward, but it is clever to have full control of our technology and have possibility use cloud when needed

* If we want to promote usage of OS software it must be presented in very attractive and comfortable way

### Solution
* System, which offers consistent and highly integrated server and desktop solution
* Requires no installation and runs out-of-box
* Provides GIS data storage, OWS services, authentication service, remote connection, full desktop office suite, desktop GIS software for data processing and analysis and automatic web publication service   
* Server hardware can fit in to pocket
* Can be deployed in LAN or cloud
* Has a desktop and mobile GIS clients
* Doesn't require Internet connection to run
* Automatically scales up and down by adding and removing plain hardware
* Automatically shares computing resources between all connected network members
* Is self-contained without any dependency on other technologies
* Is self-maintained
* Supports rapid replacement of failed hardware 
* Is build on top of proven FOSS GIS tools
* Is extensible by using containers (Docker)
* It is free and available for everybody at no cost