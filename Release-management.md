### Release the Free version

First of all check in all your changes to `github/anon-repo`. You will also need to make sure, that you 
have cloned the [deployment repository from github](https://github.com/anonimecs/m2_deploymentRepository)

Test your version
```
cd anon-repo
git status #must show no changes
mvn -Dskip.tests=false clean test -P free # all tests should run
```
If all the tests run fine, you can proceed with the maven release steps. 
You will need to set up the public-private key [ssh authentication to gitbhub](https://help.github.com/articles/generating-ssh-keys/), as this process only works with the git protocol and not with http or https
``` 
cd anon-repo
mvn release:prepare -P free
```
This should do the first step of the release and push the tags to github. On success run the second step 
```
mvn release:perform -P free
```
This will build the release artifacts to the deployment repository `m2_deploymentRepository`, and also push the release tags to github. Now you need to push the created atrefacts to github
```
cd ../m2_deploymentRepository
git add --all
git commit -m "your version info"
git push
```

### Testing the release
Test the 2 release artifacts in `.\m2_deploymentRepository\org\anon\anon-build\*\` before publishing them anonimecs.com




