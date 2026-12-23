# Practice Day 27 : Ipv6 (Part-1)

## Objective
To get  to know about the  basic configurations of the IPv6.

## Tools used
Cisco Packet Tracer

## Task Given 
The IPv4 configuration of each device is complete.
Perform the following IPv6 configurations to create an 
IPv4/IPv6 'dual-stack' network.

1. Enable IPv6 routing on R1.

2. Configure the appropriate IPv6 addresses on R1.

3. Confirm your configurations.
    What IPv6 addresses are present on each interface?

4. Configure the appropriate IPv6 addresses on each PC.
    Configure the correct default gateway.

5. Attempt to ping between the PCs (IPv4 and IPv6)
  
    
## Steps in Performing the task 
Step 1 :
1.IPV6 UNICAST-ROUTING - to enable IPv6 in the router(entered in global config mode)


Step 2:
1.IPv6 address 'ipv6 address/mask' - to configure the IPv6 address on each interface
2.no shut - to enable the interfaace 

Step 3:
1.show ipv6 interface brief - to confirm the configurations of IPv6 of the router 
2.There are two IP address present for a single interface one is the IPv6 address we configured and the other is the link-local address they are automatically configured on an interface when you configure an IPv6 address

Step 4 :
1.PC>Desktop>IP configurations - Enter the IPv6 address subnetmask and the default gateway as per the diagram

Step 5 :
1.ping 'IPv4 address'
2.ping 'IPV6 address' 
The ping was Successfull.

## Conclusion
Got a overview about the assignment of IPv6 address to the interfaces and PC's


## Author

Jothika D


