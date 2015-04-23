### Release the Free version

First of all check in all your changes to `github/anon-repo`. You will also need to make sure, that you 
have cloned the [deployment repository from github](https://github.com/anonimecs/m2_deploymentRepository)

You need to do following changes manually
* check the license file `/anon-build/License/free/anonlicense.txt` is still valid for at least 3 months. 
* in `/anon-gui/src/main/resources/log4j.properties` change the log level to INFO
* ensure the logo and the name of the application is not suppressed in 
```
anon-gui/src/main/webapp/components/menuBar.xhtml
anon-gui/src/main/webapp/pages/security/login.xhtml
anon-gui/src/main/webapp/resources/images/anonimecs.png
anon-gui/src/main/webapp/resources/images/anonimecsOrig.png
```

Test the version
```
cd anon-repo
git status #must show no changes
mvn -Dskip.tests=false clean test deploy -P free # all tests should run
```
If all the junit tests run fine, you can proceed with the manual tests. Test the 2 release artifacts in `.\m2_deploymentRepository\org\anon\anon-build\*\` before publishing them anonimecs.com
* install and run on Windows
* start your local maria db and make sure the [employees sample database exists](https://dev.mysql.com/doc/employee/en/)
* create a configuration for the employees database
* anonymise some columns in the employess
* execute the anonymisations

* install on Unix and log in to the application

If the above test steps produce an error, fix the error and start anew.

### If all tests were fine you can proceed with the release.

The release can not be run from the coba, as ssh keys will not work.
You will need to set up the public-private key [ssh authentication to gitbhub](https://help.github.com/articles/generating-ssh-keys/), as this process only works with the git protocol and not with http or https
``` 
cd anon-repo
mvn release:prepare -P release
```
This should do the first step of the release and push the tags to github. On success run the second step 
```
mvn release:perform -P release
```
This will build the release artifacts to the deployment repository `m2_deploymentRepository`, and also push the release tags to github. Now you need to push the created atrefacts to github
```
cd ../m2_deploymentRepository
git add --all
git commit -m "your version info"
git push
```





