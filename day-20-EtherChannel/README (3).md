# Practice Day 20 : EtherChannel 

## Objective
To get  to know about the Ether channel 

## Tools used
Cisco Packet Tracer

## Task Given 
*End host and SVI IP addresses are pre-configured*
1. Configure Layer 2 EtherChannel between ASW1 and DSW1 using LACP.
    Configure it as a trunk.

2. Configure Layer 2 EtherChannel between ASW2 and DSW2 using PAgP.
    Configure it as a trunk.

3. Configure Layer 3 EtherChannel between DSW1 and DSW2 using static EtherChannel.

4. Configure routes to allow the PCs to reach SRV1.

5. What is the default EtherChannel load-balancing method used on each switch?

6. Configure the switches to load-balance based on source and destination IP addresses.

 


## Steps in Performing the task 
Step 1 :
Commands used
In ASW1 : 
1.channel-group 1 mode active : to configure a etherchannel between ASW1 and DSW1 using LACP's active mode
2.show etherchannel summary : to view the summary about the ether channel in the switch 
3.switchport mode trunk - to configure it as a trunk
4.show interfaces trunk - to view the configurations related to the trunk 
In DSW1
1.channel-group 1 mode active : to configure a etherchannel between ASW1 and DSW1 using LACP's active mode
2.show etherchannel summary : to view the summary about the ether channel in the switch 
3.switchport mode trunk - to configure it as a trunk
4.show interfaces trunk - to view the configurations related to the trunk 

Step 2 :
Commands used
In ASW2 : 
1.channel-group 1 mode desirable : to configure a etherchannel between ASW2 and DSW2 using PAgP's active mode
2.show etherchannel summary : to view the summary about the ether channel in the switch 
3.switchport mode trunk - to configure it as a trunk
4.show interfaces trunk - to view the configurations related to the trunk 
In DSW2
1.channel-group 1 mode active : to configure a etherchannel between ASW2 and DSW2 using PAgp's active mode
2.show etherchannel summary : to view the summary about the ether channel in the switch 
3.switchport mode trunk - to configure it as a trunk
4.show interfaces trunk - to view the configurations related to the trunk

Step 3 :
Commands used 
In DSW1 :
1.no switchport : to make the interfaces work as layer 3 routed interfaces
2.channel-group 3 mode on : to configure static ether channel 
3.ip address 'ip-address' : to assign ip address to the port channel of the layer 3 interface as given
4.show etherchannel summary : to view the summary about the ether channel in the switch 
In DSW2 :
1.no switchport : to make the interfaces work as layer 3 routed interfaces
2.channel-group 3 mode on : to configure static ether channel 
3.ip address 'ip-address' : to assign ip address to the port channel of the layer 3 interface as given
4.show etherchannel summary : to view the summary about the ether channel in the switch 

Step 4 :
Commands used 
In DSW1 
1.ip route 'network addess' 'netmask' 'nexthop' - to mention the nexthop for routing of messages (eg : 172.16.2.0 255.255.255.252 10.0.0.1)
In DSW2 
1.ip route 'network addess' 'netmask' 'nexthop' - to mention the nexthop for routing of messages (eg : 172.16.1.0 255.255.255.252 10.0.0.2)

Step 5 :
1.The default load-balancing method on each switch is based on the src-mac method 
2.show etherchannel load-balance : to verify which load-balance method does the switch uses

Step 6 :
1.port-channel load-balance 'method' : to change the ether channel method and it can be 
    1.src mac
    2.destn mac
    3.src and destn mac
    4.src IP
    5.destn IP
    6.src and destn IP
2.port-channel load-balance 'method'








   
## Conclusion
Got a overview about the CLI details that is represented in switches for the Rapid STP



## Author

Jothika D


