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