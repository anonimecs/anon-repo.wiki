http://vabsnanoti.wordpress.com/2012/12/07/installation-configuration-of-sybase-db-15-7-server-on-linux/

afterwards 

create the anontest login
create the anontest user
bind the anontest user to pubs2

1> use master
2> go
1> create login anontest with password anontest default database pubs2
2> go
1> use pubs2            
2> go
1> sp_adduser anontest
2> go
1> grant create function to anontest
2> go
1> grant create procedure to anontest 
2> go
1> grant all to anontest
2> go
1> grant role sa_role to anontest
use master 
go
sp_dboption pubs2, 
"select into/bulkcopy", true 
go
use pubs2 
go
checkpoint 
go