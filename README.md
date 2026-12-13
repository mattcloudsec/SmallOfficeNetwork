<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Small Office Network in Packet Tracer

**Project Link:** [View Project](https://nextwork.ai/projects/4223570e-7897-4eed-be81-fadfb23af8c6)

**Author:** MatthewHarris

---

![](https://nextwork.ai/matthewharris/uploads/4223570e-7897-4eed-be81-fadfb23af8c6_j58juzc2)

## Project Overview: Simulating a Multi-Subnet Office Network

### Goals and approach

In this step, I'm setting up my NetAcad credentials so that I can download and install Cisco Packet Tracer.

![Project Overview: Simulating a Multi-Subnet Office Network](https://nextwork.ai/matthewharris/uploads/4223570e-7897-4eed-be81-fadfb23af8c6_9tgai180)

## Building the Physical Network Topology

### Placing and cabling devices

In this step, I'm building a two-department small office network so that I can practice setting up and configuring a network.

![Building the Physical Network Topology](https://nextwork.ai/matthewharris/uploads/4223570e-7897-4eed-be81-fadfb23af8c6_md1e1us4)

### Understanding link light states

The router lights are red because routers are in an administratevly down state by default.  The switch lights are green because switches activate ports automatically.

## Configuring IP Addressing on the Router

### Setting up router interfaces via IOS CLI

In this step, I'm configuring the IP addresses so that the router can come online and connect to the internet.

![Configuring IP Addressing on the Router](https://nextwork.ai/matthewharris/uploads/4223570e-7897-4eed-be81-fadfb23af8c6_xc6amdbh)

## Setting Up DHCP for Automatic Address Assignment

### Configuring DHCP pools on the router

In this step, I'm setting up a DHCP pool so that the PCs can receive IP addresses.

![Setting Up DHCP for Automatic Address Assignment](https://nextwork.ai/matthewharris/uploads/4223570e-7897-4eed-be81-fadfb23af8c6_ofc9661n)

### Understanding subnet separation

PC3 received 192.168.2.2 because it is connected to a different subnet because the subnets seperate the departments.  PC1 and PC2 are part of the Engineering Department and PC3 and PC4 are part of the Sales Department.  The departments have their own subnets to seperate their access and traffic.

## Testing Connectivity and Visualizing Packet Flow

### Verifying end-to-end communication

In this step, I'm testing the connectivity between same subnet devices and cross subnet devices so that I can confirm that the network works.

![Testing Connectivity and Visualizing Packet Flow](https://nextwork.ai/matthewharris/uploads/4223570e-7897-4eed-be81-fadfb23af8c6_2h9afagb)

### How routing enables cross-subnet communication

The cross-subnet ping needs the router because it has to check its routing table to forward the packets to the Sales subnet.

## Secret Mission: Extending the Network with a Web Server Subnet

![Secret Mission: Extending the Network with a Web Server Subnet](https://nextwork.ai/matthewharris/uploads/4223570e-7897-4eed-be81-fadfb23af8c6_z2g83czo)

### Comparing ICMP and TCP/HTTP in Simulation mode

In this project extension, I observed that ICMP packets send a single ICMP message while HTTP packets require a full TCP three-way handshake.

## Reflections and Key Takeaways

### Tools and concepts mastered

The key tools I used include Cisco Packet Tracer. Key concepts I learnt include subnetting, IP addressing, and three-way handshakes.

### Time and challenges

This project took me approximately 40 minutes.  The most challenging part was getting used to the CLI.

### Looking ahead

I did this project today to learn how to setup and test a network.  Another skill I want to learn is how cross-subnets communicate.
