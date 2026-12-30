# Practice Day 27 : Ipv6 (Part-2)

## Objective
To get  to know about the detailed  configurations of the IPv6.

## Tools used
Cisco Packet Tracer

## Task Given 
Interfaces are enabled and configured with IPv4.
You will configure IPv6 in the network.

1. Use EUI-64 to configure IPv6 addresses on G0/1 of R1/R2
   *Before configuring the addresses, calculate the EUI-64 interface ID that will be 
     generated on each interface.

2. Configure the appropriate IPv6 addresses/default gateways on PC1 and PC2.

3. Enable IPv6 on G0/0 of R1/R2 without explicitly configuring an IPv6 address.

4. Configure static routes on R1/R2 to enable PC1 to ping PC2.
    Use the 'ipv6 route' command with '?' to learn how to use the command.
   *We will study IPv6 static routes in depth in Day 33.
  
    
## Steps in Performing the task 
Step 1 :
1.ipv6 address 'network-prefix' eui-64 - to configure the IPV6 address on interface using eui instead of manually configuring 
for,
R1's g0/1 : 0030.f236.4502 ipv6 address : 2001:DB8::230:F2FF:FE36:4502
R2's g0/1 : 0001.63b0.b802 ipv6 address : 2001:DB8:0:1:201:63FF:FEB0:B802
2.show ipv6 interface brief : check the configuration of ipv6 address

Step 2 :
1.PC>Desktop>IP config - enter the proper ipv6 address and default gateway address as per the given network informations

Step 3 :
1.ipv6 enable - to enable the ipv6 in the particular interface 
2.we can use the command IPV6 ENABLE to  enable IPv6 on an interface without actually configuring an IPv6 address on it. 
3.show ipv6 interface brief : to check the whether the ipv6 link local address is assigned 

Step 4 :
1.ipv6 route <network/prefix> <interface> <next-hop> - to configure the ipv6 static route in the router
2.ipv6 unicast-routing - used to make the router forward IPv6 packets from one network to another.

Step 5 :
1. ping 'ip-address' - ping the PC2 from PC1 and vice versa 


## Conclusion
Got a overview about the configuration of the IPv6 addresses in the routers and EUI configurations 


## Author

Jothika D


