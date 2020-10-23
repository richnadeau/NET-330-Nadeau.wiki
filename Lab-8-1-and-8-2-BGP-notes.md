To configure BGP, follow these steps. (Assuming everything up to BGP routing is completed in the lab as it was review)

# enable

#config t

#router bgp [AS number]

When in the configuration for BGP on a router make sure to identify your directly connected networks as well as directly connected AS's

#network [directly connected network address] mask [subnet mask]

Repeat that for each network

#neighbor [ip of connected AS/peer/router using BGP] remote-as [AS number of their router]

Repeat that for each BGP using router your router is connected to

NOTE: AS numbers are unique and cannot be the same for any other router, unlike OSPF where the OSPF instance number can be all the same.