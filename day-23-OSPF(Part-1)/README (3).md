# Practice Day 23 : OSPF Part-1

## Objective
To get  to know about the Basics of OSPF(Open Shortest Path First) Protocol/Algorithm

## Tools used
Cisco Packet Tracer

## Task Given 
1. Configure the appropriate hostnames and IP addresses on each device.  Enable router interfaces.
    (You don't have to configure ISPR1)
2. Configure a loopback interface on each router (1.1.1.1/32 for R1, 2.2.2.2/32 for R2, etc.)
3. Configure OSPF on each router.
    Enable OSPF on each interface (including loopback interfaces).
    (Do not enable OSPF on R1's Internet link)
    Configure passive interfaces where appropriate (including loopback interfaces).
4. Configure R1 as an ASBR that advertises a default route in to the OSPF domain.
5. Check the routing tables of R2, R3, and R4.  What default route(s) were added?The defau
  
    
## Steps in Performing the task 
Step 1 :
1.ip address 'ip-address' 'subnet-mask' - to configure the IP address
2.hostname 'hostname' - to configure the hostname for the devices
3.no shutdown - to enable the interfaces in the routers 

Step 2 :
1.interface loopback 0 - to enable the loopback interface 
2.ip address 'ip-address' 'subnet-mask' - to provide the ip address for the loopback interface subnet mask is usually 255.255.255.255 

Step 3 :
1.router ospf 'process-id' - to enable the ospf in the Router
2.network 'network-address' 'wildcard-mask' 'ospf-area' - to configure the ospf area in the routers and the networks in the routers
3.passive-interface 'interface' - to declare the interface as the passive interface to indicate that it doesnot have any of the ospf neighbors

Step 4 :
1.ip route 0.0.0.0 0.0.0.0 'nexthop-address' - to configure a default address 
2.DEFAULT-INFORMATION ORIGINATE - to advertise the default route into ospf 

Step 5 :
1.show ip route ospf - to verify the ospf routes in the router
2.The default routes were added in the R1,R2,R3,R4 also
O*E2 0.0.0.0/0 along with the next hop to reach the destination



## Conclusion
Got a overview about the OSPF Configurations 


## Author

Jothika D


