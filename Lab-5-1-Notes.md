Configuring Static NAT

Defining Inside and Outside NAT interfaces:

#interface fastEthernet 0/0

#ip nat inside

#exit

#interface serial 0/0/0

#ip nat outside

#exit

Setting up the Static NAT rule

#ip nat inside source static [inside IP] [outside IP]