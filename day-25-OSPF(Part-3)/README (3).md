# Practice Day 25 : OSPF Part-3

## Objective
To get  to know about the  OSPF(Open Shortest Path First) Protocol/Algorithm

## Tools used
Cisco Packet Tracer

## Task Given 
The network has been pre-configured (IP addresses, OSPF)
1. The connection between R1 and R2 has been newly added.
  -Configure the serial connection between R1 and R2 (clock rate of 128000).
  -Configure OSPF on R1 and R2.

2. Only R3 has a route to 10.0.2.0/24.  Why?  Fix the problem.

3. R2 and R4 won't become OSPF neighbors with R5.  Why?  Fix the problem.

4. PC1 and PC2 can't ping the external server 8.8.8.8.  Why?  Fix the problem.

5. Examine the LSDB.  What LSAs are present?
  
    
## Steps in Performing the task 
Step 1 :
1.show controllers 'interfacec-id' - to identify whether the interface is DCE or DTE
2.clock rate 128000 - to configure the clock rate as 128000 in the DCE(Data communication equipment) of the serial connection
3.issue the show controllers 'interface-id' to check whether the clock-rate is changed or not
4.Assigning IP address to the s0/0/0 interface in both R1 and R2 using ip address 'ip-address' 'subnet-mask' command
5.Applying no shut command to enable the interface
6.show ip protocol - to check whether the interface runs ospf or not 
7. ip ospf 1 area 0 - to actualy activate ospf on the interface if not running 

Step 2:
The cause of the problem is the g0/1 interface of R3 has a point-to-point network type in such cases where the network type doesn't match between 
the routers the ospf connection is formed but the routes are not added 
Commands Used 
1.show ip ospf neighbor - to check the ospf neighbors
2.show ip ospf interface 'interface-id' - To get the brief overview about the ospf interface 
(Here is where in the R3 the interface g0/1 shows its network type as point-to-point)
3.no ip ospf network point-to-point - done in R3's g0/1 interface to remove the interface type after executing the command it will return to its default type which is broadcast
4.show ip route - executed in R4 to check whether the route to 10.0.2.0/24 is added or not 

Step 3:
The cause of the issure is that in R5 g0/0 interface the hello and dead timers doesn't match with the default of 10 and 40 
1.show ip ospf neighbor - to check which are the neighbors
2.show ip ospf interface 'interface-id' - to see the hello and dead timers of the interface 
3.no ip ospf hello-interval - resets the hello-interval to its default 
4.no ip ospf dead-interval - resets the dead-interval to its default 
5.show ip ospf neighbor - to check whether the R5 has become neighbors wiht R2 and R4.

Step 4 :
The cause of the problem is the R5 doesn't have an default route but it is advertising it 
1.do show run | section ospf - to check whether the default route is configured or not 
2.ip route 0.0.0.0 0.0.0.0 'nexthop' - to configure the default route to the internet in the R5
3.show ip route - to check whether the default route is added 
4.ping from pc1 to 8.8.8.8 to check the connectivity 

Step 5 :
1.show ip ospf databse - to check the LSDB's in the each routers which shows the type 1,type 2 and type 5 LSA's
2.The LSDB's are same for the all the routers in the 


## Conclusion
Got a overview about the OSPF Configurations 


## Author

Jothika D


