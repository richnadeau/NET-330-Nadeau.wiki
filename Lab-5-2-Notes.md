PAT configuration

After setting inside outside interfaces (look at lab 5-1 notes) create address pool, access-list, and assigning an access list to a nat pool

#ip nat pool [pool name] [ip first address] [ip last address] netmask [netmask]

#access-list 1 permit [internal IP network address] [netmask backwards (0.0.0.255 for example)]

#ip nat inside source list 1 pool [pool name] overload

TIP: To look at the nat tranlastions happening on the network exit config mode and type in "#show ip nat translations" to see all the nat tranlations the router is doing via NAT table.