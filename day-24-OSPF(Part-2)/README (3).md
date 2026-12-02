# Practice Day 24 : OSPF Part-2

## Objective
To get  to know about the  OSPF(Open Shortest Path First) Protocol/Algorithm

## Tools used
Cisco Packet Tracer

## Task Given 
1. Configure the appropriate hostnames and IP addresses on each device.  Enable router interfaces.
    (You don't have to configure ISPR1)
2. Configure a loopback interface on each router (1.1.1.1/32 for R1, 2.2.2.2/32 for R2, etc.)
3. Enable OSPF directly on each interface of the routers.
    Configure passive interfaces as appropriate.
4. Configure the reference bandwidth on each router so a FastEthernet interface
    has a cost of 100.
5. Configure R1 as an ASBR that advertises a default route in to the OSPF domain.
6. Check the routing tables of R4.  What default route(s) were added?
    (watch the video for a brief explanation)
7. Use Simulation mode to view the OSPF Hello messages being sent by the routers.
    What fields are included in the Hello message?
  
    
## Steps in Performing the task 
Step 1 :
1.ip address 'ip-address' 'subnet-mask' - to configure the IP address
2.hostname 'hostname' - to configure the hostname for the devices
3.no shutdown - to enable the interfaces in the routers 

Step 2 :
1.interface loopback 0 - to enable the loopback interface 
2.ip address 'ip-address' 'subnet-mask' - to provide the ip address for the loopback interface subnet mask is usually 255.255.255.255 

Step 3 :
1.int g0/0 - to access the specified interface 
2.ip ospf 1 area 0 - to activate ospf on individual interfaces
3.passive-interface default - to declare the all the interface as the passive interface 
4.no passive-interface 'interface-id' - to configure specific interfaces as active

Step 4 :
1.router ospf 1 - to enter in to the ospf config mode of the router
2.auto-cost reference-bandwidth 'bandwidth in mbps' - in this it has to be 100000 for a fast ethernet to get a cost of 100.

Step 5 :
1.ip route 0.0.0.0 0.0.0.0 'nexthop-address' - to configure a default address 
2.DEFAULT-INFORMATION ORIGINATE - to advertise the default route into ospf 

Step 6 :
1.show ip route ospf - to verify the ospf routes in the router
2.The default routes were added in the R1,R2,R3,R4 also
O*E2 0.0.0.0/0 along with the next hop to reach the destination

Step 7 :
OSPF header (24 bytes / 192 bits)
Version (2) - 8 bits
Type (1 = Hello) - 8 bits
Packet length - 16 bits
Router ID - 32 bits
Area ID - 32 bits
Checksum - 16 bits
Auth type - 16 bits
Authentication - 64 bits

Hello body (20 bytes fixed + neighbors)
Network mask - 32 bits
Hello interval (10 s) - 16 bits
Options - 8 bits
Router priority - 8 bits
Router dead interval (40 s) - 32 bits
Designated router (DR) - 32 bits
Backup designated router (BDR) - 32 bits
Neighbor list (router IDs of neighbors heard) - 32 bits each

## Conclusion
Got a overview about the OSPF Configurations 


## Author

Jothika D


