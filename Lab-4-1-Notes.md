How to setup DNS on PT

Go to the Services tab on the server and Enable DNS service

For an A record, type the name of the server (example: dns.com) and IPv4 address if it and then you can add it to the DNS server's records. It will then allow people with that DNS to ping the server using the name instead of having to type in the whole IPv4 address.

TIP: Go back to DHCP server pools and add DNS server IP to all the pools so that next time IPs are leased to them they will be able to use DNS.