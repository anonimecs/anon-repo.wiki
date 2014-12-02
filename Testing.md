## Manual tests

### Distribution tests Windows
Download the latest distributions from Jenkins
* Enterprise: https://ci.reicherdt.net/job/Anonimecs%20-%20Enterprise/lastBuild/org.anon$anon-build/ (Build artifacts zip)
* Free: https://ci.reicherdt.net/job/Anonimecs%20-%20Free/lastBuild/org.anon$anon-build/ (Build artifacts zip)

**On Windows**  
Extract the downloaded zips to C:\Temp\anon  
Start the anonimex\startEnterpise.bat or anonimex\startFree.bat
Checks the running GUI in the started internet explorer

**On Linux**
Extract the downloaded zips to ~\anon  
Start the ~\anon\anonimex\startEnterpise.sh or ~\anon\anonimex\startFree.sh
Checks the running GUI in your browser

## Unit tests
Unit tests are not executed by default at build time. To run them, you must do the following  
* create test databases for Oracle and Sybase
* create and fill the file `/anon-test/src/main/resources/local.test.properties` from `/anon-test/src/main/resources/local.properties.sample`. 
* run the test from eclipe manually one by one or
* run all test via maven: `mvn -Dskip.tests=false test`   
anon-build project will run the test on all projects, otherwise run the rest for each project

## GUI tests
GUI tests are not executed by default at build time, too (atm). You have to start them manually, while application server is running.

**Setup from scratch**
* Download pahntomjs here: [Windows](https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.8-windows.zip) or [OSX](https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.8-macosx.zip)
* Extract to dev_anon/phantomjs
* Executable should located here
`Windows: anon_dev\phantomjs\phantomjs.exe`
`OSX/Linux: anon_dev/phantomjs/bin/phantomjs`

**Run the tests**
* run the test via script in anon-test: 
`Windows: gui-test.bat`
`OSX/Linux: gui-test.sh`
* results and reports are found in `anon-test\target\robotframework-reports`
