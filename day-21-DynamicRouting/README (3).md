# Practice Day 21 : Dynamic Routing 

## Objective
To get  to know about the Basics of Dynamic Routing 

## Tools used
Cisco Packet Tracer

## Task Given 
1. Check the routing tables of R1 and R2.  
    Which dynamic routing protocol is Enterprise A using?
    Which route will be used if PC1 tries to access SRV1?
    Which route will be used if PC1 tries to access remote server 1.1.1.1 over the Internet?
    Test by pinging SRV1 and 1.1.1.1

2. Configure floating static routes on R1 and R2 that
    allow PC1 to reach SRV1 if the link between R1 and R2 fails.
    Do the routes enter the routing tables of R1 and R2?

3. Shut down the G0/2/0 interface of R1 or R2.
    Do the floating static routes enter the routing tables of R1 and R2?
    Ping from PC1 to SRV1 to confirm.
    

## Steps in Performing the task 
Step 1 :
Commands Used 
1.show ip route - to identify which routing protocol the Enterprise A uses 
                  Enterprise A is using OSPF protocol which is confirmed by the code O in the output of the show ip route command
2.It uses the route PC1 -> R1 -> R2 -> SRV1 (use simulation mode to trace the packets from pc1 to srv1 by pinging the server from the PC1)
3.It uses the route PC1 - > R1(default route) -> ISPBR1 (use simulation mode to trace the packets from pc1 to 1.1.1.1 by pinging  1.1.1.1 from the PC1)
4.The ping to SRV1 and 1.1.1.1 is successfull 

Step 2 :
1.ip route 'network address' 'subnetmask' 'nextHop' - to configure the floating static routes 
2.intially after adding the floating static routes it will not show up in the output of the show ip route because the path between R1 and R2 is still working so it will prefer the OSPF route over the floating static route

Step 3;
1.shutdown - go into the g0/2/0 interface and apply shutdown command to it 
2.Yes now the floating static routes appear in the routing table because the path between the R1 and R2 is not working now 
3.The ping from the PC1 to SRV1 now follows the path through the SPR1 and SPR2 in the ISP A 

## Conclusion
Got a overview about the Floating Static Routes in a Router and when it is used

## Author

Jothika D


