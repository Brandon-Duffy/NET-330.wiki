Lab 8-1B OSPF PT Activity

Steps and explanation of configuring OSPF

Once the network is configured with the assigned addresses we can start the OSPF configuration.

On every configured router CLI, input 'router ospf 1'. The next line is to add the network address with an area of '0'. Example: "router ospf 1 network 10.12.1.0 0.0.0.7 area 0"

Complete this on every router with their specific addresses to allow OSPF to work.

The '0.0.0.7' is the wildcard mask, not a subnet mask. This is different for each subnet

A /24 subnet will use the wildcard mask 0.0.0.255 A /30 Subnet will use the wildcard mask 0.0.0.3


Lab 9-2 - BGP Build a network:

To use BGP we need to use the command 'router bgp 1010' which is the configuration mode for the BGP (Border Gateway Protocol) routing process.

If we use the network 'neighbor 192.168.12.99 remote-as 3033' this command is configuring a BGP neighbor relationship with a router at that IP address. 