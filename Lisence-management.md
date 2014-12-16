* used library https://github.com/verhas/License3j/releases
* tutorials file:///C:/java_thirdparty/License3j-license3j-1.0.5/tuto.html and http://projects.verhas.com/com.verhas.licensor/license3j/license3j/sample.html
* binaries downloaded from http://projects.verhas.com/com.verhas.licensor/license3j/license3j/
* gpg downloaded from https://www.gnupg.org/download/
* key pair created. key name: `AnonimecsGmbH <anonimecs@gmail.com>`
* private and public key exported to _/anon-core/src/main/license_
* to excypt the license files use: 

`cd C:\java_thirdparty\lincense3j-bin`

`license3j.bat encode --license-file=C:\dev_anon\anon-repo\anon-build\License\enterprise\license.txt --keyring-file="C:\dev_anon\anon-repo\anon-core\src\main\license\anon_priv.gpg" --key="AnonimecsGmbH <anonimecs@gmail.com>" --output=C:\dev_anon\anon-repo\anon-build\License\enterprise\license.coded --password=`

`license3j.bat encode --license-file=C:\dev_anon\anon-repo\anon-build\License\free\license.txt --keyring-file="C:\dev_anon\anon-repo\anon-core\src\main\license\anon_priv.gpg" --key="AnonimecsGmbH <anonimecs@gmail.com>" --output=C:\dev_anon\anon-repo\anon-build\License\free\license.coded --password=`

This will create a license.coded file in the license.txt directory. Joint the license in one line, and add it to the license file as licenseSignature. The free license file is then:
    edition=free
    email=abax.soraszem@gmail.com
    company=Free License
    valid-date=2015-04-01
