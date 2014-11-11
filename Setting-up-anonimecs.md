### Prerequisites
Create the following directory structure
* dev_anon
* dev_anon/anon-repo
* dev_anon/m2_repository
* dev_anon/workspace

What you need to install before starting
* JDK 1.7.0_40 (install to dev_anon/jdk17)
* Maven 3.0.5 (install to dev_anon/maven)
* [git 1.9.x](http://git-scm.com/download/win) (install to dev_anon/git)
* apache-tomcat 7.0.52 (install to dev_anon/apache-tomcat)
* eclipse [kepler ee](https://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplersr2)(install to dev_anon/eclipse)
* derby 10.4.2 (install to dev_anon\db-derby-10.4.2.0-bin)

### Installation
* Set your paths to include the [jdk, maven, git](https://gist.github.com/abaxsoraszem/1736130501495f7fb32c)
* Edit your dev_anon\maven\conf\settings.xml maven config to your local repo  
`<localRepository>c:\dev_anon\m2_repository</localRepository>`

* Test maven:  
`mvn -version`  
`Apache Maven 3.0.5 (r01de14724cdef164cd33c7c8c2fe155faf9602da; 2013-02-19 14:51:28+0100)`  
`Java version: 1.7.0_40, vendor: Oracle Corporation`

* Clone the repo from github to dev_anon/anon-repo  
`cd dev_anon/anon-repo`  
`git clone https://github.com/anonimecs/anon-repo`

* compile with maven  
`cd dev_anon/anon-repo/anon-build`  
`mvn install`

* Start eclipse
* configure eclipse to use dev_anon/maven and not the embedded maven
* import existing maven projects from dev_anon/anon-repo
* create the required tomcat runtime

### Starting the application
* git clone the database project to dev_anon\anon-repo-db  
`git clone https://github.com/anonimecs/anon-repo-db`

* start the network server by
`c:\dev_anon\anon-repo-db\startDerby.bat`

* start tomcat from eclipse after adding -Dspring.profiles.active=enterprise_edition to its startup params



