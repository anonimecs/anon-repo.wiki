* used library https://github.com/verhas/License3j/releases
* tutorials file:///C:/java_thirdparty/License3j-license3j-1.0.5/tuto.html and http://projects.verhas.com/com.verhas.licensor/license3j/license3j/sample.html
* gpg downloaded from https://www.gnupg.org/download/
* key pair created. key name: `AnonimecsGmbH <anonimecs@gmail.com>`
* private and public key exported to _/anon-core/src/main/license_

* to excypt a license file use: `C:\java_thirdparty\lincense3j-bin>license3j.bat encode --license-file=C:\dev_anon\anon-repo\anon-core\src\main\resources\license.txt --keyring-file="C:\dev_anon\anon-repo\anon-core\src\main\license\anon_priv.gpg" --key="AnonimecsGmbH <anonimecs@gmail.com>" --output=C:\dev_anon\anon-repo\anon-core\src\main\resources\license.coded --password=`

This will create a license.coded file in the license.txt directory

* To decode use `license3j.bat decode --license-file=C:\dev_anon\anon-repo\anon-core\src\main\resources\license.coded --keyring-file="C:\dev_anon\anon-repo\anon-core\src\main\license\anon_pub.gpg"`

