### Prerequisites
* VM with 2 GB mem, 2 Kernels, 20 GB file space, 64 bit
* bridged network adapter - port forward to 1433 is not sufficient

### Installation steps
* download the 64 Win 7 Pro edition [ISO](https://www.google.de/search?q=win+7+professional+download+64+bit+image&ie=utf-8&oe=utf-8&gws_rd=cr&ei=spbTVMqSLYnYava5gdAK)
* install it in the VM
* make sure you name your machine sqlserver - this will help to use the `sqlserver.test.url=jdbc:sqlserver://sqlserver:1433`
* turn off the windows firewall
* download the SqlServer 2008 Developer Edition from [here](http://www.microsoft.com/en-us/download/details.aspx?id=30437)
* important during the installation is to choose the Mixed mode in the Account Provisioning install step
* enter ```secret``` as the password for the ```sa``` user - you will only use this, and not the windows authenticated user

### After the installation
* in the Sql Server Configuration Manager->Network Config->Protocols enable the TCP/IP protocol
* in the properties of the TCP/IP protocol->IP Addresses, enter 1433 in all Port settings, and delete all Dynamic port settings
* restart the server

### Test the installation
Test the installation with the following code [snippet](https://gist.github.com/abaxsoraszem/719d0df0103711c22182)
