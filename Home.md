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

## 6-1 More on Subnetting

(notes)


**Some useful tables:**
<img width="1200" height="721" alt="image" src="https://github.com/user-attachments/assets/de66a03e-654c-4372-87c6-31b0579cad93" />

<img width="940" height="297" alt="image" src="https://github.com/user-attachments/assets/77d3af38-56a8-4973-8b7f-d39742217fba" />


NAT (Network Address Translation) is used to "map" private to public IP's in an efficient manner.


## Lab 6.1 VLSM

**Summary**- In this lab we configured a network on packet tracer and assigned Subnets, Default Gateways, and IP's to multiple computers on multiple networks.

**Commands**- The VLSM table was VERY helpful during this lab, I had to check the corresponding subnets a lot and it make my life easier. Its also important to note that the first usable host address is not x.x.x.01, its x.x.x.02.

**Problems**- Thankfully I had no problems in this lab, it all went smoothly and I feel more confident in my subnetting abilities.


## Week 7 Notes:

network ids range form 8-30 bits

routers make decisions based on IP network address info

router tables must have: network address, subnet mask, next hop, interface

router can also add "default route" sends by default in destination network isn't in the table, commonly used to send all internet traffic to your ISP

**Routing tables can be built in different ways:**

direct connection: automatically added to table

static: what i did for VMs manual IP configuration very inefficient but good for small networks

dynamic: DHCP, automatic IP assignment

## Lab 8-1 Packet Tracer: Static Routing

**Summary-** In this lab we created a static network and configured routers for a few subnets, we then confirmed they work by sending pings. 

**Commands-** (example) R1(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.2  network ID, subnet, next hop. show ip route was also used to show the table which had been created through the network connections.

**Problems-** configuring router 3 took some thinking and understanding the show ip route response took some time. 

**Static IP Setup**

enable
configure terminal
ip route <dest network> <subnet mask> <next-hop IP>

Dest network = the remote LAN/subnet

Next hop = IP of the neighbor router's interface on the shared link

Every router needs a route to every network it isn't directly connected to


Example: 

R1: ip route 192.168.30.0 255.255.255.0 10.10.20.2

    ip route 192.168.10.0 255.255.255.0 10.10.10.2

R2: ip route 192.168.10.0 255.255.255.0 10.10.20.1

    ip route 10.10.10.0   255.255.255.0 10.10.20.1

    ip route 192.168.20.0 255.255.255.0 10.10.20.1

R3: ip route 192.168.20.0 255.255.255.0 10.10.10.1

    ip route 192.168.30.0 255.255.255.0 10.10.10.1

    ip route 10.10.20.0   255.255.255.0 10.10.10.1


## Lab 8-2 Packet Tracer Static Routing Part II 

**Summary** - in this lab we configured a network with 2 subnets on different routers, setting up IP addresses for end devices and the routing tables for both routers

**Commands** - ip route command, enable, configure terminal.

**Problems** - i had a typo in my original configuration commands because im stupid and it took me like 15 minutes to figure out what was happening but nothing else besides human error. I also forgot default gateways!!!!!!!! im so smart!!!!!!!

**Edge Router Static Routing** - edge routers are the last routers in a LAN before it has to connect to other LANs. Routers learn directly connected routes automatically, so you only need to configure ones for remote networks.

# Dynamic Routing Lecture Notes

routing tables will have, network address subnet mask, next hop, interface

switch tables just have mac addresses and port info (typically)

static routing is manual and takes time

dynamic routing is automatic and more efficient, routers 'talk to each other', and if something happens it automatically re routes

RIP is a routing protocol, routers send which networks they have on the LAN

IGP - used to refer to the process running on routers inside an organizations network

Interior Gateway Protocol, used within an organization, carries info about internal infrastructure prefixes. Ex: RIPv2 OSPF ISIS

EGP - used to refer to the process running between routers bordering directly connected ISP networks

Exterior Gateway Protocol, used to convey routing info between organizations, decoupled from the IGP. Ex: BGP (border gateway protocol)

Why use EGP? Scalable for large networks, small scope of failure. Definitive administrative boundary, good for enforcing policy, merging separate organizations, and connecting multiple IGP's

Dynamic IGP Types: Distance vector like RIP v2. Routers send our broadcasts with their routing table, other routers listen and update their table accordingly. Tables get sent every 30-60 seconds

Routing preference is based solely on Hops. It is very easy to configure... **but** is noisy, slow to converge, and does not scale to large or complex networks

Link State IGP's are the alternative on distance vector protocols like RIP. It's the more popular method for IGP, routers figure out who their neighbors are, and then just sends hellos (keep alives) and link state updates with changes. It uses more advanced routing metrics, like bandwidth. Open Shortest Path First(OSPF) is the most common IGP, we'll go more into that.

## Lab 9-1 Packet Tracer - RIP Lab

**Summary** - In this lab we used the same packet tracer file as last time but instead of manually configuring a static network we set up RIP v2 and learned what that process is like.

**Commands** - We used a few new commands, like: router rip, version 2, network 192.168.30.0, network 10.10.20.0

**Problems** - no problems!!! im flawless!! perfection!!!! jk actually i was confused when looking at the RIP route packet but that's it


## Lab 9-2 OSPF Lab

**Summary** - In this lab we configured the same network in packet tracer, but this time we used OSPF. We then viewed information regarding the automatic routing, like the neighbor and routing table. We used show ip ospf 1 to view more specific information like the ID, amount of interfaces, number of areas, amount of LSA's

**Commands** - router ospf 1 - set the router to OSPF.  network 192.168.30.0 0.0.0.255 area 0 - defining the networks and area.  show ip ospf neighbor - show the closest network for a given router. show ip route ospf - view all the connections made by OSPF, basically all the other networks.  show ip ospf 1 - shows information regarding the OSPF process

**Problems** - i forgot to save router 3 to NVRAM and i had to re configure it, no real problems though.

How to configure OSPFv2 (packet tracer): enable it through the router config terminal, set the network (network, wildcard mask, area) for each connected network. Do it for every router, then check the ospf neighbor and routing table to ensure the correct connections have been made.

## Lab 10-1 - Simple Routing Lab

**Summary** - In this lab we configured a multi layer switch with IPs and default gateways for a network of 3 computers.

**Commands** - no commands were used thankfully

**Problems** - no real problems 


How do you set the IP and subnet mask on different interfaces of a multilayer switch?: Same as a typical router, each device needs its default gateway and subnet mask set.


How do you enter simulation mode in Packet Tracer?: you click simulation(?)


How do you set which types of packets you want to see in Simulation Mode?: you click on show all/none to clear, then click edit filters and pick what you wanna see.



## Lab 10-2: ARP Packet Tracer Lab

**Summary** - in this lab we created a small network using a switch and 4 PCs, then configured their IPs and ensured connections. we then looked at the switches MAC table.

**Commands** -  arp -a   and   show mac-address-table

**Problems** -  no problems with this lab thankfully



## Lab 10-3: Simple 2 Network Packet Tracer Lab

**Summary** - In this lab we configured a simple network with 2 subnets containing a laptop and a server. From the laptop, we accessed the servers web address and analyzed the HTML packets.

**Commands** - no commands were used in this lab

**Problems** - thankfully i had no problems with this lab


**Document the use of "Simulation Mode"**

click on the simulation button in the bottom right, click play or forward to make time pass

**Document how to save configurations on routers**

click save nvram

**Enter useful Packet Tracer Tips/Tricks you pick up**

idk man...


## Lab 10-4 - DHCP and Sniffing HTTP Traffic

**Summary** - In this lab we created a network with 2 subnets, one with a server and one with two PCs. We configured the two PCs using DHCP, and used them to access the servers web address and ping the server with the goal of sniffing the packets and analyzing them.

**Commands** - Few new commands this lab.  

How to exclude IPs: ip dhcp excluded-address [ip address]

How to exclude a range of IPs: ip dhcp excluded-address [ip address start] [ip address end]

How to define the pool: ip dhcp pool [pool name]

How to define a network within the pool: network [network address] [subnet mask]

How to assign default gateway: default-router [ip address]

How to view the pool: show ip dhcp pool (from admin mode)

**Problems** - no real problems this lab, some of the instructions were messed up which stumped me for a bit but didn't cause any problems in the end.


**Document how to configure a DHCP pool on a Cisco router**

Go into config mode in the CLI tab, exclude any IPs you need to (default gateway), define the DHCP network using ip dhcp pool [pool name], assign a network to that pool using network [network address] [subnet mask], then assign a default gateway using default-router [ip address].

**Document how to set up a sniffer (or two) on a network in Packet Tracer**

Link them in between the switch in the router, if you have two, link between them using the copper cross-over cable and straight through to the router and switch. Once placed, ensure you have the ports assigned correctly(if you're using eth1 on the sniffer), sniff port 1. If you only want to view specific packets, change the filter.

**What are legitimate reasons a company may set up a sniffer on their organization? Provide at least 2.**

They seem very useful for troubleshooting any network problems, they can provide a lot of information you wouldn't normally have.

Another reason that would make sense to me would be for security. Again, there's a lot of extra information about where the network traffic is coming from so it's good for detecting abnormalities.

## VLAN Homework/Notes

VLAN: a group of devices that talk as if they were on the same wire, even though they’re on different LAN segments. It’s based on logical connections instead of physical ones, so it’s very flexible.

**Broadcast domains**

Each VLAN is its own broadcast domain at Layer 2.
A broadcast domain is every device that receives a broadcast frame sent from inside it.
Routers bound broadcast domains because they don’t forward broadcasts.
Broadcast, multicast, and unknown traffic from VLAN A only reaches other VLAN A members, never VLAN B.
One switch can run multiple VLANs that behave like physically separate LANs.

**VLANs across switches**

A VLAN can span multiple switches.
Frames between switches get a VLAN tag (a header holding the VLAN ID), so the receiving switch knows which VLAN they belong to.
Tagging is defined by the IEEE 802.1Q standard (Cisco also has its own proprietary version, ISL).
The link between the switches is a trunk link.
Keep VLANs small: a few hundred devices max per broadcast domain.

**VLANs and Layer 3**

Traffic can’t go directly from one VLAN to another, even on the same switch.
Moving traffic between VLANs needs a router or a Layer 3 switch (inter-VLAN routing).
Each VLAN usually gets its own IP subnet (Engineering, Marketing, and Accounting each get a different one).

**Switch port types**

Access port: connects end devices and is assigned to one VLAN only.
Trunk port: connects switches, carries multiple VLANs, and tags frames with the VLAN ID.
VLAN ID numbers have to match on every switch.
Example: the blue PCs are on access ports in VLAN 10 and the red PCs are on access ports in VLAN 20, while the link between the switches is a trunk carrying both 10 and 20.

who can ping who?: devices on the same VLAN can ping each other, even across a trunk. Devices on different VLANs can’t without a router.


## Lab 11-1: VLANs in Packet Tracer

**Summary** - In this lab we set up a VLAN in packet tracer. It was pretty simple, but good to reinforce good habits as its easy to make mistakes.

**Commands** - No commands were used in this lab, but we did use the VLAN database to add our VLANs and configure the ports so it all links up.

**Problems** - The only problem I had in this lab was when I was linking the switches. I accidentally used the fast ethernet and not the gig ethernet so my computers weren't able to connect, quickly realized my mistake.


**Entry for creating VLANs on a switch**

Click on the switch, go to Config, click VLAN Database, enter your VLAN number and name, click add.

**Entry for configuring an interface as an Access port**

Click on the interface you want to configure, under 'duplex' you can select the VLANs its connected to and select trunk.

**Entry for configuring an interface as a Trunk port**

Click on the interface you want to configure, under 'duplex' you can select the VLANs its connected to and select access.


## Intro to Wireless Networking Notes

A typical computer network uses twisted pair and fiber optic cable to interconnect the LANs.  Another media competing for use in higher data-rate LANs is wireless, based on the IEEE 802.11 wireless standard.

A lot of benefits: more mobility and collaboration, easier to expand networks, installation speed and simplicity, easy to scale, and very cost effective

**What is IEEE 802.11 Standard?** 

The Institute of Electrical and Electronics Engineers, two main standards:

Physical (PHY) layer: How the 1’s and 0’s move through the air

Medium Access Control (MAC) Layer: Layer 2 addressing and Collision Avoidance

For the physical layer technologies, there is four main technologies in use:

DSSS – Direct Sequence Spread Spectrum: 802.11 b

FHSS – Frequency Hopping Spread Spectrum (Not widely Used)

OFDM – Orthogonal Frequency Division Multiplexing: 802.11a/g/n

Infrared (special cases)

There are a few 'wireless standards', acronyms used for different 'flavors' of wifi networks, mostly interested in, how far can the wireless signal reach, how much data can the signal send, is it backwards compatible with other standard

Here's a few diagrams with info on the standards:

<img width="1450" height="530" alt="image" src="https://github.com/user-attachments/assets/344149b0-9475-4d87-94fc-34cb84a372e8" />

<img width="1450" height="500" alt="image" src="https://github.com/user-attachments/assets/cbec3abf-22c0-45d9-b9a9-9665d2539d26" />

Everything's compatible, standards are kind of like variants of cars. Fast cars can go fast but not for very long (limited range) Slower cars are more efficient can go longer, etc

There's a wifi naming standard:

<img width="1400" height="500" alt="image" src="https://github.com/user-attachments/assets/2e75c00c-5030-4a5b-aa30-a080d0c89a10" />

Wireless management protocols, Authentication, Association, Data Delivery, Privacy

Access points are common hardware used for wireless networks (transmitter/receiver, or tranceiver), they interconnect data from the wireless LAN to the whole network

**Service Set Identifier (SSID)**

The SSID is basically the name of the network (ex: student, FacStaff, ChampStudent), its used to identify what wireless data is allowed to connect to the network. Access points use SSID to determine if the client is going to become a member of the wireless network. Term used when connected is usually an 'association'.

SSIDs are like VLANs for wireless LANs, determining what traffic gets sent and who it gets sent to

Wifi 'Channels' are important when networks get crowded and bandwidth is used up, they help find a clear path. Wifi interference can occur when multiple objects connected to the network are in close proximity.

The main channels are 2.4 and 5 Ghz

There are 11 channels each 20 MHz wide, but only 1, 6, and 11 are really usable.

Channel Placement can be determined using special software, there is an right and wrong for the most part you want minimal interference between channels.

Wifi Security:

Wifi Protected Access (WPA2) provides authentication and encryption

It authenticates either through a Pre Shared Key (PSK, wifi password), or through enterprise verification like the Champlain login.

AP Control Methods:

Direct Control: Standalone AP's that are configured independently, "Fat AP" good for small business or home.

Controller Based: AP's get their configuration from a central controller, a piece of hardware in the network of a VM in the data center. Good for larger scale networks.

Methods to Manage the AP's:

Cluster: Newer method, AP’s connect to each other over the network - form P2P/Mesh, make configurations on 1 AP and distributed to others, no controller, great for installations with a few AP’s and relatively simple config

Controller Less: AP's get their configuration from a cloud based service, managed through an admin portal which can be remote, software is used like Cisco Meraki and Aruba Central


## LAB 12-1 - Building a WLAN in Packet Tracer

**Summary** - In this lab, we configured an access point for a wireless network and set up multiple devices to wirelessly connect to a web server. We used the internet config GUI in the router to set up the DHCP and other things which needed configuration.

**Commands** - Didn't use any commands this lab, but this table was very helpful:
<img width="1880" height="250" alt="image" src="https://github.com/user-attachments/assets/45be6a90-11dd-4b2a-a646-8372fe45e180" />

Important to note the internet IP is different then the LAN IP, they cannot overlap.


**Problems** - When I connected the web server to the router I used the wrong ports which was confusing for a moment, but other then that I had no problems this lab.


## Network Defense Notes

Steps of a cyber attack are: Reconnaissance (finding the targets), probing (finding the vulnerability) and exploit (take advantage of the  vulnerability), these aren't necessarily in this exact order, reconnaissance and probing can be swapped

You can learn a lot about a 'target' from just looking at their registered domains, admin contacts including phone numbers, emails, their name, and more

IP addressed have been separated in 5 main regions (AFRINIC APNIC ARIN LACNIC RIPE), each one has its own whois lookup service, which provides more specific information

NAT, using private IPs internally and translating to public IPs to communicate with internet, private IPs are 10.0.0.0, 192.168.0.0, 172.16.0.0

Firewalls are a versatile tool to sort/block network traffic, rules can be IP dependent (layer 3) or Port dependent (layer 4)

In recent times, layer 7 firewalls have been used. they can inspect the entire packet and set rules specific to layer 3 and 4, and also can block specific URLs.

IDS and IPS: Intrusion Detection Systems monitor network traffic for patterns that look like cyber attacks and alert to notify network and system admins, Intrusion Prevention Systems are the same as IDS but can block/drop traffic identified as an attack.

Different Types of Detection: Signature Based IPS inspect packets and look for known bad activity (known exploits or vulnerabilities etc.). Anomaly Based IPS inspects 'traffic flows', and blocks abnormalities like email spams, network scans, port scans, or Denial of Service (DoS) attacks.

**Troubleshooting**

There are 6 steps to troubleshooting:

1. Gathering Information - look around, search for other people having same problems

2. Analyzing Information - determine the implications of what you see, what other people have said, etc.

3. Eliminating Possible Causes - 

4. Formulating a Hypothesis

5. Testing the Hypothesis

6. Solve/Pray


There are also 6 unique approaches:

1. The Top-Down Approach - find the highest layer of OSI that isn't working

2. The Bottom-Up Approach - find the lowest layer of OSI that isn't working

3. Divide and Conquer Approach - trying to isolate where the problem is then using another approach (trying to ping the router as client/server to determine which side the error sits on)

4. Follow the Path Approach - a variation of divide and conquer, start on one side and test each hop on the way to the other

5. Spot the Difference Approach - compare configurations, software versions, hardware or device properties, etc.

6. Move the Problem Approach - physically swap components and observe, does the problem still exist? does it follow the hardware?

Takeaway: not one approach will work in every situation, you need to think quickly and stay organized.



## Lab 13-1 Network Troubleshooting

**Summary** - In this lab we were given 5 packet tracer files with a variety of problems and had to troubleshoot them and record what we were doing.

**Commands** - I used show ip route for #3, aswell as ip config to create the route. Most of this was in the GUI.

**Problems** - There was a lot of time where I was misdirected, but not getting stuck and trying new things to try and specify the problem made it easier to just keep moving. 









