Ideen was die freie Version tun sollte, und wie ist sie zu starten

### main Klasse: AnonJettyStarter
Zum Starten einfach C:\dev_anon\anon-repo\anon-gui\src\main\scripts\start.bat ausführen - vorher aber mvn install -P free machen

### Active Spring profile: free_edition

### Features
- in memory derby database
- in mem database is created at each start, and is not accessible via JDBC from outside
- no scheduled executions
- only one database can be configured
- max 20 tables can be anonymised

### How to build and start
* to build run "mvn install -P free" in /anon-repo/anon-build
* the artefact is in /anon-repo/anon-gui/target/assembly/anonimecsFree-bin.zip
* extract the zip an execute anon-repo/anon-gui/src/main/scripts/start.bat or start.sh


