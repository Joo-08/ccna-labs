# Practice Day 26 : FHRP (First Hop Redundancy Protocol)

## Objective
To get  to know about the  FHRP and its Types and the configuration of it 

## Tools used
Cisco Packet Tracer

## Task Given 
1. Ping external server 8.8.8.8 from PC1/PC2.
    What is the default gateway configured as?

2. Configure HSRPv2 on R1/R2.
    Raise R1's priority above the default, lower R2's priority below the default.
    Enable preemption.

3. Configure the VIP as the default gateway of PC1/PC2.
    Ping 8.8.8.8 from the PCs.  Check the PCs' ARP table.
    What MAC address is mapped to the VIP?

4. Turn off R1 (save the config first!).
    After it restarts, ping from PC1 to 8.8.8.8 again.
    Is R2 used as the default gateway?

5. Turn on R1 again.  
    Does it become the active router again?
  
    
## Steps in Performing the task 
Step 1 :
1.ping 8.8.8.8 - to ping to the 8.8.8.8 from a PC1 and PC2 comand prompt 
2.In both PC1 and PC2, R1's g0/0 (10.0.1.253) is cofigured as default gateway to reach outside the local network


Step 2:
1.standby version 2 - to configure HSRP(Hot Standby Router Protocol) version 2
2.standby 1 ip 'virtual-ip' - to configure the virtual IP inside the router's interface that connects to the LAN
3.standby 1 priority 'priority' - to configure the priority <0-255>
4.standby 1 preempt - to enable the preemption so that during the failure and recovery of R1 the R1 takes back the active router state instead of R2 continuing to be the active router.

Step 3:
1.ping 8.8.8.8 - to ping to the 8.8.8.8 from a PC1 and PC2 comand prompt 
2.PC1>commandprompt>arp -a - to view the arp table in the PC's 
3.The MAC address mapped to the VIP is 0000 0c9F F001(0000 0c9F Fxxx is the default format where XXX represents the group number which is in this case is 1)

Step 4 :
1.write memory - to save the configurations in both R1 and R2
2.Inside the g0/0 interface of R1 run the shutdown command 
3.In the simulation mode ping the 8.8.8.8 to trace the route the packet takes to reach the destination 
4.It does take R2 to reach the destination since R2 is a standby router which operated after the active router(R1) fails.

Step 5 :
1.In the g0/0 interface of R1 run the no shut command 
2.In the simulation mode ping the 8.8.8.8 to trace the way the packet takes to reach the destination 
3.It does take the route through the R1 
4.Since the preemption is enabled the R1 return to be the active router after it became active after failure  


## Conclusion
Got a overview about the HSRP(Hot Standby Router Protocol) Configurations 


## Author

Jothika D


