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
* 