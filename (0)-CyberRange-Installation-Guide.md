## Requirements:
* Hypervisor (instructions are based on ESXi)
* Cobalt Strike License (if you want to take advantage of some attack infrastructure automation)
* Commercial internet connection

## Overview
This guide is designed to walk through installing the CyberRange.  For reference, the term grayspace will be considered the range “simulated internet” space and the term Target Domain is the blue space that will connect to the CyberRange.  Additionally, the CyberRange is designed to automate Red Team or Opposing Forces (OPFOR) infrastructure builds.  There are several opinions on what the difference is between Red Team and OPFOR and rather than get into, I’ll just use the term OPFOR from here onward for... reasons.  

The CyberRange is designed to emulate a “fake internet” environment with a focus on manned cyber attacks.  There are systems built-in to help automate attack infrastructure systems like redirectors, cobalt strike teamservers, phishing attacks, and payload hosts.  Additionally there are features to help generate Traffic to assist in creating a more realistic environment.  The CyberRange doesn’t provide a target domain, but provides the connection points and instructions on how to connect one.  Target Domains connect to the CyberRange the a similar fashion as any company or organization connects their network to the real internet.  It should have an edge router or firewall with a public IP and several systems behind a NAT.  

## VM’s that make up the CyberRange. 
* **RootDNS** - Simulates real world DNS infrastructure, it will use the IPs of the 13 A-M real world root DNS servers.  Additionally it will use google’s DNS recursive server of 8.8.8.8.  This system will handle all your greyspace DNS needs.  When you build your Target Domains, set your external DNS to point to 8.8.8.8.  
* **CA-Server** - Provides SSL certs for grayspace web servers and the ability to code-sign binaries.  This will simulate a real world trusted Certificate Authority.  To do this, you just need to import its root and intermediate certificates into your target domain's trust store.  There is a how-to guide for this in the CyberRange documentation located in the CyberRange at www.redbook.com.  
* **SI-Router** - This will provide public IP routing for the simulated internet as well as the connection point for target domains.
* **IA-Proxy**- This will provide internet access to the real internet via a secondary NIC on all of the Grayspace VMs.  This secondary network is called the AdminNet network.
* **AdminNet-DHCP** - This will provide IPs for all VM’s secondary NICs.
* **Web-Services** - This VM will run the following common grayspace services in docker containers.
     * **dropbox.com** - This is an owncloud server to simulate an internet file sharing service.
     * **pastebin.com** - This is a hastebin server to simulate real world pastebin.com usage.
     * **redbook.com** - This is a BookStack server for CyberRange documentation. This site will contain documentation on the CyberRange along with how-to guides for using the CyberRange as well as advice for building Target Domains..
* **Traffic-EmailGen** - This is a specialized VM designed to send emails from various domains to users in a target domain.
* **Traffic-WebHost** - This is a specialized VM designed to host 100 websites as browsing targets for Target domain traffic simulation agents.
* **Kali-XX** - This is the standard kali distro.  You will probably want a few of these, as well as a windows based VM for exploit tool development like commando or flareVM for example.  There are several guides online that explain how to build this, so this guide will only include building a Kali VM to cover the need for 2 NICs on the VM to enable real internet access and to also use the Kali for build validation purposes.  The XX is for numbering assuming you’ll have more than one of these.
* **NRTS-XX** - Stands for “Not Red Team Server’.  This is a multi-use OPFOR infrastructure box that provides Cobalt Strike teamservers, redirectors, payload hosting, phishing, and OPFOR DNS registration management.  The XX is for numbering assuming this system will be cloned for multiple users.

Once you’ve built the CyberRange, you can add whatever you want to the CyberRange Greyspace, for example you will probably want several Kali, Flare, or Commando VMs for your OPFOR team or maybe you want to add some dynamic website or additional “simulated internet” services. 




## Build Instructions 
(This guide is designed for VMware ESXI, however it should be fairly straightforward to modify this guide for use with other virtualization solutions.)

Build out the following VMware port groups on the ESXI server that will contain the CyberRange.

* **AdminNet** - Used for real internet access within the range as well as administrative tasks.
* **Grayspace** - Used for most things, simulated internet.
* **ServicesNet** - Used for core simulated internet services.
* **RangeWAN** - Used for connecting to a target domains.
     * Connect this port group to a physical NIC via Uplink on the ESXI server and connect that to your Target Domain assuming it resides on another ESXI server.
* **InternetOut** - Provides internet access to the AdminNet through a proxy.  
     * Connect this port group to a physical NIC via Uplink on the ESXI server and connect that to your ISP internet connection. 

## Building the VMs.
Below is an overview of the build order, certain things need to be built first for other things to work.

**Build order**
First we’ll build the IA-proxy, AdminNet-DHCP, and a Kali server.  Once these are built, the installation of the remaining servers will utilize the IA-proxy to access the real internet.
1. AdminNet-DHCP
2. IA-Proxy
3. Kali

Next, we build the SI-router to handle routing for the remaining servers.

4. SI-Router

Then the Root DNS server

5. Root DNS

Then the Certificate Authority so we can create the SSL certs needed for other builds.

6. CA Server 

From here you can build out the rest in any order.  For simplicity, this guide will build them in the following order;
* Web-Services
* NRTS
* Traffic-EmailGen
* Traffic-Webhost

Next, build out each VM according to the build instructions, make sure to follow this in order.