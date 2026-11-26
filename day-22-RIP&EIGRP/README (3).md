# Practice Day 22 : RIP and EIGRP

## Objective
To get  to know about the Basics of Routing Information Protocol and Enhanced Interior Gateway Routing Protocol

## Tools used
Cisco Packet Tracer

## Task Given 
1. Configure the appropriate hostnames and IP addresses on each device.  Enable router interfaces.
2. Configure a loopback interface on each router (1.1.1.1/32 for R1, 2.2.2.2/32 for R2, etc.)
3. Configure EIGRP on each router.
    Disable auto-summary.
    Enable EIGRP on each interface (including loopback interfaces).
    Configure passive interfaces where appropriate (including loopback interfaces).
4. Configure R1 to perform unequal-cost load-balancing 
    when sending network traffic to 192.168.4.0/24
  
    
## Steps in Performing the task 
Step 1:
Commands Used
1.ip address 'ipaddress' 'subnetmask' - to assign the ip address to the Routers 
2.no shut - to enable the interfaces so that the link light turns green 
3.PC>Desktop>Ipconfig - manually configure the Ip address subnetmask and default gateway for the PC 
Step 2:
Commands Used on all the Router
1.interface loopback 0 - to enable the loopback interface 
2.ip address 'ip-address' 'subnet-mask' - to provide the ip address for the loopback interface subnet mask is usually 255.255.255.255 
3.show ip interface brief - to verify whether the loopback interface is added or not 
Step 3 :
Commands used 
1.router eigrp 100 - create a eigrp process if not exists or to configure the eigrp
2.network 'network -address' 'wildcard-mask' - tells eigrp which interfaces to run on 
3.passive-interface 'interface' - to declare a interface as passive 
4.no auto-summary - to disable the auto summary 
5.show ip protocol - to verify the details of the eigrp 
Step 4 :
Commands Used 
1.router eigrp 100: enters EIGRP configuration mode for AS 100.
2.variance 2: lets EIGRP use any feasible successor whose metric is within 2 times the best metric (28672 × 2 = 57344), so the R3 path (30976) gets installed alongside the R2 path.
Additional commands 
1.show ip eigrp interface - to overview the neighbors of eigrp 
2.show ip route eigrp - to view the routes of the eigrp 
3.show ip eigrp interface - to  overview the interfaces of eigrp 
4.show ip eigrp topology - has every route EIGRP has learned from its neighbors

## Conclusion
Got a overview about the EIGRP Configurations 


## Author

Jothika D


