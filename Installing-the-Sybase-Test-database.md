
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