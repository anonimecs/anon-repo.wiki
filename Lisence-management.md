* used library https://github.com/verhas/License3j/releases
* tutorials file:///C:/java_thirdparty/License3j-license3j-1.0.5/tuto.html and http://projects.verhas.com/com.verhas.licensor/license3j/license3j/sample.html
* binaries downloaded from http://projects.verhas.com/com.verhas.licensor/license3j/license3j/
* gpg downloaded from https://www.gnupg.org/download/
* key pair created. key name: `AnonimecsGmbH <anonimecs@gmail.com>`
* private and public key exported to _/anon-core/src/main/license_

### Generating new licenses
* to encrypt the license files use the checked in Eclipse launch configs in `/anon-build/License/launchConfig`
* set the `license3j.install.dir` to the installation directory, for example `C:\java_thirdparty\lincense3j-bin`
* EncodeEnterpriseLicense.launch
`license3j.bat encode --license-file=C:\dev_anon\anon-repo\anon-build\License\enterprise\license.txt --keyring-file="C:\dev_anon\anon-repo\anon-core\src\main\license\anon_priv.gpg" --key="AnonimecsGmbH <anonimecs@gmail.com>" --output=C:\dev_anon\anon-repo\anon-build\License\enterprise\license.coded --password=`
* EncodeFreeLicense.launch
`license3j.bat encode --license-file=C:\dev_anon\anon-repo\anon-build\License\free\license.txt --keyring-file="C:\dev_anon\anon-repo\anon-core\src\main\license\anon_priv.gpg" --key="AnonimecsGmbH <anonimecs@gmail.com>" --output=C:\dev_anon\anon-repo\anon-build\License\free\license.coded --password=`

This will create a license.coded file in the license.txt directory. Joint the license from the generated license.coded in one line, and add it to the license file as licenseSignature. The free license file is then:

    edition=free
    email=abax.soraszem@gmail.com
    company=Free License
    valid-date=2015-04-01
    licenseSignature=owJ4nJvAy8zAxOixTupN/tWbhxhPr0gSz8lMTs0rTnXLzEn1S8xN1fVMz8svSk0JmaBspqyrqwCVVkgDyvNyKYeUpiq4pCYrGJopGBpbGVpaGRgpOLuGKBgZGJrwciXn5xYk5lXauhWlpir4QHTycqXmJmbm2CYmJVboFecXJRZXpeY6pIPE9IDqgdIpmSWZ+Xm2aUBNvFxliTmZKbopiSWptkAzTXUNTHQNDHm5OhkdWRgYmRi0WZlALlORcczLz8vMTU0uds9N8lCwSYRxESbbMXBxCsC82ruPg+Hqaccdpe29d2dymeU/bEqf/d3uz8uPF+YEVESuF3580kH9x62jR22LyoR+vYr+eqBqfYLw7AvOAd/nS+zd4Vkpt/DfU7mEKe9EBP9r5dqURiz4K/lrgSFrhvvSFYqpVoXH3pk9mCHP6/yh67TV9YC+DUlSjjeO1kXpc1z7Z7izQXLqke632zddeRdfnHbFbH5vrL3y37m1TKxtlZsyuo/rt4fN2nzf3DjjKU9Snoyyqmn5Nd1Xa7OEW38vFBL3Sd9mxGpzzPjRnP6VhauKl07RlJWNYhbannitSd1trz/3W66U60e0U0od1+dWzlnZ1Mn9SWPHzLzktCP3uuM+KPHu27Ao2aT+yPLNboZsXQB6jc/k=DCBd

### Runtime
There are 2 license files checked in, one for the free edition and one for the enterprise edition. They are in `/anon-build/License`, and will be placed to the final artifact by a maven build command in `anon-gui/pom.xml`

    