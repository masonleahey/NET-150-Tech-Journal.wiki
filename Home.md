# Welcome to the NET-150-Tech-Journal wiki!
Here I will keep track of my Labs and Notes from NET-150, Network Fundamentals. Some of the materials here will likely be copied from my notes, online sources, textbooks, or other Champlain resources.




## Lab 1-1 Network Connectivity Testing
In this lab we set up both our VM's, changed our passwords, and messed around with command prompt in the windows VM.

VM Set Up Steps: 

1. Go to [prox01.cyber.local](http://prox01.cyber.local/) and login using your cyber.local credentials (same credentials you use to login to the computer!)

2. In the top-left, change the menu from Server View to Pool View. You should see a folder with your name available.

3. Expand the folder. There should be two virtual machines - wks01-[your username] and kali01-[your username]

4. Click on each VM and select the "Start" button in the top right.

5. Select the "Console" tab - this is where you will interact with the VMs.

> All labs that require Windows 10 Admin privileges will be done using the wks01 VM.

> Make sure windows defender/firewall is set up as intended.



## (TEMP NOTES) Assignment 2-1 Considering Home Networks






**Topologys:**

Bus: (pros)very simple, strings one device to the next and used very little cable
     (cons) if one cable breaks the whole network is down...
mostly outdated, used for old ethernet systems

Ring: (pros) every system gets their turn, there's no collisions and it's very predictable
      (cons) many systems are idle, can be inefficient on "bursty" nets
maybe found in factories or other specialized networks

Mesh: (pros) highly redundant paths, fault tolerant (network stays up even if a cable fails)
      (cons) complicated cabling and uses a lot (expensive), doesn't scale well at all
these devices are heavily connected, good for core infrastructure (routers, firewall, canvas servers) things that should ALWAYS be up

Star: (pros) cable break only affects one node, nodes don't have to share a cable to the central device
      (cons) uses a lot of cabling and if the central device goes down the entire network goes with it
very common in modern LANs

Star-Mesh Hybrid: (pros) good balance of efficiency and redundancy, star is used to connect user devices
                  (cons) backbone devices are meshed (not really a con)
in the modern enterprise network, we see this

**Networks:**

Local (LAN)  > The important one, wide definition (a computer network that interconnects computers within a limited area such as a residence, campus, or an office building)

Common Technologies: Ethernet and Wifi

These networks have an archetype called topology's (circle, star, mesh, bus, we talked about these above)

Metropolitan (MAN) > connects computers and local networks across a city, town, or large campus to share data quickly and reliably (google)

Regional (RAN) > idek...

Wide (WAN) > connection between data centers n stuff

Near-Field (NFC) > tap to pay and stuff

Quick recap: The OSI model has 7 layers: Physical (bits, hubs), Data Link (frames, MACs, switches), Network (packets, IP, routers), Transport (TCP/UDP), Session, Presentation, Application. The most common topology is star, where everything connects to a central switch; bus, ring, mesh, tree and hybrid are the others. A MAC address is 48 bits written as 12 hex digits. The first half (the OUI) identifies the manufacturer, and the broadcast address is FF:FF:FF:FF:FF:FF. MACs deliver frames within the local network and change at every hop, while IP addresses stay the same end to end. A hub (Layer 1) repeats traffic out every port. A switch (Layer 2) learns MAC addresses and forwards each frame only to the right port.

ARP sits between Layers 2 and 3 and turns an IP address into a MAC address. The request is a broadcast asking "who has this IP?" and the reply is a unicast. For a destination on another network, the host ARPs for the default gateway (the router) instead. The frame then goes out with the final destination IP but the router's MAC. ARP requests can't cross routers because routers don't forward broadcasts, and each router interface is its own broadcast domain. Switches and hubs don't split broadcast domains unless you use VLANs.


## Lab 2-1 Intro to Packet Tracer and Deploying/Pinging Devices

**Summary** - In this lab we were introduced to packet tracer and showed how to build and interact with a simple network using its tools.

**Commands** - We didn't use any specific commands this lab (besides ping) but we are starting to become familiar with packet tracer and its UI. We used the different categories of devices (Network Devices, End Devices, Connections) to build a network, then used packet tracer's built in PC interfaces to send a ping from one PC to another 

**Important Instructions**- Ensure packet tracer can get past your firewall!

No real problems this time around! Informative lab though.


## Lab 2-2 Observing LAN Activity

**Summary**-In this lab we went deeper into Wireshark and used it to further our understanding networking paths and learn more about packets. We focused specifically on MAC addresses and their role in the networking system.

**Commands** - We used Ping and ipconfig /all again in command prompt, and in Wireshark I used the filter system to find the packets from the pings. Overall getting more familiar with Wireshark.

**Problems** - I had no real problems this lab, some of the questions took me a bit because it was a lot to take in but in the end it made sense.

### Things to Consider 
What is a MAC address and what are its components? -> A MAC address is the unique identifier which provides layer 2 routing, it acts as a physical address for the computer.

How to get a MAC address. -> You can look at packets on Wireshark or another tool and it'll tell you the Request and Response MAC address.

What is Wireshark and how to use it. -> Wireshark is a tool you can use to look deeper into packets sent through your network. There are a ton of uses I can imagine, but so far we've used it to find MAC addresses, IP addresses, and other info from our packets.
 
How to find a protocol in Wireshark. -> When you're actively scanning on Wireshark, there's a column in the table of information dedicated to telling oyu the protocol of that specific packet.


(temp lecture notes)

Networked devices have an electronic hardware interface to the LAN called a network interface card (NIC)
The NIC contains a unique address called the MAC address

MAC addresses consist of 6 bytes, displayed by 12 hexadecimal digits (e.g. 33:c4:d8:90:e2:fb)
string of 48 1's and 0's

First 6 hexadecimal values are indicating the vendor of the network interface

Last 6 hexadecimal values are unique numbers assigned by the manufacturer

MAC addresses provide layer 2 addressing
(Layer 2 has the MAC address of the source and the next hop, or destination)
(Layer three would have the IP addreses of sender and receiver)
(on the OSI model, Data Link)

<img width="425" height="580" alt="image" src="https://github.com/user-attachments/assets/a77808ec-2581-4ce4-a546-1b8d12069e2c" />

MAC addresses provide he physical address for the network interface card, but no information for it's network location, what LAN it's on, which building, city, etc. The IP address provides this.

3 parts of computers network address:
Network ID: First part of IP address, think a zip code
Host ID: Second part of IP address, think a street address
MAC address: Unique to every network adapter, also like a street address.

An IP address is a 32 bit number, displayed as four 8 bit numbers with dots in between. It breaks 32 ones and zero's into 4 chunks of 8 bits and translates them to decimal.

The Net ID and the Host ID can be different lengths, Net ID ranges from 8-30 bits, and the Host ID fills whatever's left.

Subnet mask is /24 -> first 24 bitsa are network ID

If a company owns 129.170.0.0/16, they can assign any IP address from 129.170.0.1 to 129.170.255.254

Subnet masks also are written in dotted decimal

/16 is also 255.255.0.0

/24 is 255.255.255.0

Essentially, all 1's for the Network ID

The more bits assigned to the subnet mask, the less bits assigned to the Net ID


## Lab 3-1 ARP Observation

**Summary** - In this lab we analyzed ARP requests using Wireshark on Linux.

**Commands** - (sudo ip -s -s neigh flush all) clears the ARP cache on Linux. Filtering by ARP on Wireshark to see those specific packets.

**Problems** - The command (arp -d) didn't work for me. This lab definitely tested what I know about MAC addresses and helped me make some realizations which was cool. Overall, I feel much more comfortable in Wireshark and have an understanding of ARP now.


## Lab 3-2 Exploring Broadcast Domains

**Summary** - In this lab we used Wireshark to analyze packets from pings to determine my partner and I's MAC addresses.

**Commands** - We used the Ping command and filtered Wireshark by ICMP. Things we've done before but it's good to drill in the basics.

**Problems** - Thankfully I didn't run into any problems this lab.


## Lab 4-2 Intro to Subnetting

**Summary** - In this lab we used packet tracer to create a subnetted network and send signals from computer to computer.

**Commands** - Used a few new features in packet tracer like IP Configuration in the PC GUI, sending PDU's, and I had to redo some of the wiring (i messed up).

**Problems** - No problems other then me accidentally deleting something and having to rewire.



(Lab 5-1 review notes)


## Lab 5-1 Routing Lab

**Summary** - In this lab we went deeper into packet tracer and built a simple routed network.

**Commands** - Assigning IP's: Config -> Default Gateway | FastEthernet -> IPv4 | Router -> FastEthernet -> IPv4 for assigning default gateways. | We also installed ethernet modules using the Physical tab. For viewing the routers routing table, we used 'show ip route', and for viewing the computers, we used netstat -r

**Problems** - Didn't have too many problems. I forgot to save the router settings to NVRAM originally, so I had to go back through. We also had to enable the ports we installed into the router which I forgot to do.