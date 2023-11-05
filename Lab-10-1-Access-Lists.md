Standard - 

`ip access-list standard xxxx`

Looks like 

R1(Config)# access=list [number] [permit/deny] [IP address] [wildcard mask]


Extended - 

Router(config)# access-list [number] [permit|deny] [protocol] [source] [wildcard mask] [destination] [wildcard mask] [operator] [port]

For the lab, all you have to do is 
'ip access-list extended xxx'
then deny IP addresses and what wildcard mask. Once that is configured, access the interface and enter 'ip access-group xxxx out'
