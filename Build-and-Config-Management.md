### Additional Maven Repo items

Download and install the following files to your local maven repo

http://apache.mirror.digionline.de/tomcat/tomcat-7/v7.0.61/bin/apache-tomcat-7.0.61.zip

mvn install:install-file -Dfile=/tmp/apache-tomcat-7.0.61.zip -DgroupId=org.apache -DartifactId=tomcat -Dversion=7.0.61 -Dpackaging=zip

http://mirror.serversupportforum.de/apache//db/derby/db-derby-10.11.1.1/db-derby-10.11.1.1-bin.zip

mvn install:install-file -Dfile=/tmp/db-derby-10.11.1.1-bin.zip -DgroupId=org.apache -DartifactId=derby -Dversion=10.11.1.1 -Dpackaging=zip


### Jenkins Build Server

Go to [https://ci.reicherdt.net](https://ci.reicherdt.net) and login with your personal user.
Automated Builds, for Enterprise and Free Edition triggered after every checkin.

TODO
- code obfuscation
- licensing
- run gui tests after build

Done
- run unit tests after build
- create copy/release script

### Eclipse 

In order to run the _free_ or the _enterprise_ version in Eclipse interchangeably, following must be done

Free: 
* anon-gui-> Project Properties ->  Maven -> Active Maven Profiles: enter _free_
* create and Tomcat server, name it Tomcat Free
* in the Launch configuration->Agruments tab->VM Arguments add _-Dspring.profiles.active=free_edition_

Enterprise: 
* anon-gui-> Project Properties ->  Maven -> Active Maven Profiles: enter _enterprise_
* create and Tomcat server, name it Tomcat Enterprise
* in the Launch configuration->Agruments tab->VM Arguments add _-Dspring.profiles.active=enterprise_edition_

Eclipse debug session without restarts
* in the Tomcat settings Overview Tab select _Automatically publish after a build event_
* in the Tomcat settings Modules Tab edit the anon-gui module, and disable the _Auto Reloading Enabled_


### Command Line
* mvn clean install -P free
* or mvn clean install -P enterprise
