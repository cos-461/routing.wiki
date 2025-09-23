# Welcome to the Routing Project!

This wiki contains all the information you’ll need for the Routing Project, part of the [Computer Networks Course](https://www.cs.princeton.edu/courses/archive/fall25/cos461/index.html) at Princeton University, taught by Prof. Maria Apostolaki of the [NetΣyn Group](https://netsyn.princeton.edu/).


## Introduction

In this project, you and your classmates will build and operate your own miniature Internet.  

Your primary goal? **Achieving end-to-end connectivity** across 70 Autonomous Systems (ASes) composed of hundreds of network devices. Along the way, you will:

- Experiment with core switching and routing technologies used on today’s Internet.
- Face the same challenges real-world network operators encounter.
- Learn to analyze networks, localize problems, and implement fixes.

The project is structured in two phases:

1. **Within your AS**  
   Configure IPv4/IPv6 addressing and run OSPF to establish internal connectivity.  

2. **Across ASes**  
   Use BGP—the Internet’s only inter-domain routing protocol—to connect with other student-run ASes.  
   You’ll also enforce **business relationships** and ensure **secure routing**.

By the end, hosts across the mini-Internet should be able to communicate, and you’ll even connect your laptop via VPN to experience it firsthand.  

To support your work, we’ve pre-built a base topology using:  
- [Open vSwitch](https://www.openvswitch.org/) for virtual Layer 2 switching  
- [FRRouting](https://frrouting.org/) for software routing  

You’ll configure these devices through a CLI that closely mirrors what professional operators use.

---

## Table of Contents

This wiki has three main parts: **Assignments**, **Tutorials**, and **FAQ**.

### Assignment
- [General Instructions](./1.1-General-Instructions): includes submission details.  
- [Your Mini Internet](./1.2-Your-mini-Internet): an overview of the network you’ll configure.  
- [Assignment Questions](./1.3-Questions): problems to solve.  
- [Tools to Help You](./1.4-Tools-to-help-you): testing and verification utilities.  

### Tutorial
- [Accessing Devices](./2.1-Accessing-your-devices) — routers, switches, and hosts.  
- [Configuring a Host](./2.2-Configuring-a-host) — e.g., assigning IP addresses.  
- [Configuring Open vSwitch](./2.3-Configuring-Open-vSwitch) — enabling Layer 2 connectivity.  
- [6in4 Tunnels](./2.4-Configure-6in4-tunnels) — forwarding IPv6 traffic over IPv4.  
- Configuring IP Routers (Layer 3 connectivity):  
  - [FRRouting CLI](./2.5.1-The-FRRouting-CLI)  
  - [Interface Configuration](./2.5.2-Configuring-router-interfaces)  
  - [Static Routes](./2.5.3-Configure-static-routes)  
  - [OSPF](./2.5.4-Configure-OSPF)  
  - [BGP](./2.5.5-Configure-BGP)  
  - [BGP Policies](./2.5.6-Configure-BGP-policies)  
  - [RPKI](./2.5.7-RPKI-configuration)  

### FAQ
- [Frequently Asked Questions](./3.-Frequently-Asked-Questions) — updated throughout the project.  

---

## Project Website

In addition to this wiki, you can access the project website at [hecate.princeton.edu](http://hecate.princeton.edu).  

If DNS resolution fails, try loading it via IP: [http://140.180.20.11:9000](http://140.180.20.11:9000) (note: use **HTTP**, not HTTPS).  

The site provides:  
- **Connectivity Matrix** — shows AS reachability and whether business relationships are respected.  
- **AS Connections** — lists inter-AS links.  
- **BGP Looking Glass** — lets you inspect routing tables across the mini-Internet.  
- **Krill (RPKI CA)** — your certificate authority for issuing Route Origin Authorizations (ROAs).  

See the [Tools](./1.4-Tools-to-help-you) section for detailed explanations of when and how to use these services.

---

## Credits

This project is adapted from the [Networked Systems Group](https://nsg.ee.ethz.ch/) led by Prof. Laurent Vanbever at ETH Zürich.