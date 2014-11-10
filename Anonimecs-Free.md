Ideen was die freie Version tun sollte, und wie ist sie zu starten

### main Klasse: AnonJettyStarter
Zum Starten einfach C:\dev_anon\anon-repo\anon-gui\src\main\scripts\start.bat ausführen - vorher aber mvn install machen

### Active Spring profile: free_edition

### Features
- in memory derby database
- in mem database is created at each start, and is not accessible via JDBC from outside
- no scheduled executions
- only one database can be configured
- max 20 tables can be anonymised

### How to build and start
* to build run mvn install in /anon-repo/anon-build
* the artefact in /anon-repo/anon-gui/target/anon-gui-0.1-SNAPSHOT.war can be run
* just execute anon-repo/anon-gui/src/main/scripts/start.bat

### TODO: package the WAR ans the start script to a downloadable zip, that is reachable on the anonimecs.com website
