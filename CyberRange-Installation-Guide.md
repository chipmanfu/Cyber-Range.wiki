## Requirements:
* Hypervisor (instructions are based on ESXi or Proxmox)
* Cobalt Strike License (if you want to take advantage of some attack infrastructure automation)
* Commercial internet connection

## Overview
This section discusses pre-req's (above) and an overview of the CyberRange.  To make sure we are talking the same language, I want to cover some basic cyber range terminology.  For reference, the term grayspace will be considered the range “simulated internet” space and the term Target Domain is the blue space that will connect to the CyberRange.  The CyberRange is essentially a grayspace solution for a cyber range environment.  It provides common real world internet services like SSL, NTP, DNS, and global routing, but also includes several enhancements to help cyber exercise environments.  Here are some of the additional features that the CyberRange's grayspace provides;
* Attack infastructure automation
     * Scripted deployment of redirectors, Cobalt Strike Teamservers, Payload hosting, and Phishing attacks
     * The script will also automatically handle domain name registration and getting CA signed SSL certs for your infastructure.
* 150 hosted websites 
     * These are webscrapes of popular websites so you can have your blue space traffic agents set to browse to these sites for traffic stimulation.
* External to Internal Email generator
     * This will send emails from 5-6 different domains like gmail.com, msn.com to a user provide list of blue space email addresses.


The CyberRange is designed to emulate a “fake internet” environment with a focus on manned cyber attacks. The CyberRange doesn’t provide a target domain.  However, some lessons learned in build blue spaces and some guidance on building your blue space is included in the CyberRange documentation within the range.  Once you've installed it, within the CyberRange, browse to www.redbook.com for this.  It also explains how to connect a blue space to the CyberRange.  

## VM’s that make up the CyberRange. 
* **RootDNS** - Simulates real world DNS infrastructure, it will use the IPs of the 13 A-M real world root DNS servers.  Additionally it will use google’s DNS recursive server of 8.8.8.8.  This system will handle all your greyspace DNS needs.  When you build your Target Domains, set your external DNS to point to 8.8.8.8.  
* **CA-Server** - Provides SSL certs for grayspace web servers and the ability to code-sign binaries.  This will simulate a real world trusted Certificate Authority.  To do this, you just need to import its root and intermediate certificates into your target domain's trust store.  There is a how-to guide for this in the CyberRange documentation located in the CyberRange at www.redbook.com.  
* **SI-Router** - This will provide public IP routing for the simulated internet as well as the connection point for target domains.
* **IA-Proxy**- This will provide internet access to the real internet via a secondary NIC on all of the Grayspace VMs.  This secondary network is called the AdminNet network.
* **AdminNet-DHCP** - This will provide IPs for all VM’s secondary NICs.
* **Web-Services** - This VM will run the following common grayspace services in docker containers.
     * **NTP Server** - This is an NTP server that resolves to several well known NTP servers, like pool.ntp.org, time.windows.com, nist.gov, etc.
     * **Microsoft online test sites** - this resolves to a couple of websites microsoft uses to see if there windows OS is connected to the internet.
     * **dropbox.com** - This is an owncloud server to simulate an internet file sharing service.
     * **pastebin.com** - This is a hastebin server to simulate real world pastebin.com usage.
     * **redbook.com** - This is a BookStack server for CyberRange documentation. This site will contain documentation on the CyberRange along with how-to guides for using the CyberRange as well as advice for building Target Domains..
* **Traffic-EmailGen** - This is a specialized VM designed to send emails from various domains to users in a target domain.
* **Traffic-WebHost** - This is a specialized VM designed to host 100 websites as browsing targets for Target domain traffic simulation agents.
* **Kali-XX** - This is the standard kali distro.  You will probably want a few of these, as well as a windows based VM for exploit tool development like commando or flareVM for example.  There are several guides online that explain how to build this, so this guide will only include building a Kali VM to cover the need for 2 NICs on the VM to enable real internet access and to also use the Kali for build validation purposes.  The XX is for numbering assuming you’ll have more than one of these.
* **NRTS-XX** - Stands for “Not Red Team Server’.  This is a multi-use OPFOR infrastructure box that provides Cobalt Strike teamservers, redirectors, payload hosting, phishing, and OPFOR DNS registration management.  The XX is for numbering assuming this system will be cloned for multiple users.

Once you’ve built the CyberRange, you can add whatever you want to the CyberRange Greyspace, for example you will probably want several Kali, Flare, or Commando VMs for your OPFOR team or maybe you want to add some dynamic website or additional “simulated internet” services. 




## Build Instructions - VMWare ESXI or ProxMox

Note: Make sure that the host hypervisor has the current date/time.  This is crucial and the most reported issues when installing the CyberRange have traced back to VM's that were created that got inaccurate date/time from the host which results in initial builds unable to connect to linux repos.
ESXI doesn't play nicely with consumer grade hardware, aka Intel NUCs, and doesn't get an accurate hwclock reading, then by default set the host system time to Jan 1, 2022 00:00:00 UTC and then does a hwclock sync to force the hardware to the same date, thanks VMware.

Build out the following VMware Virtual Switches and port groups on ESXI or if ProxMox create Linux Bridges and use the names below in the comments.  Note if you are new to ProxMox - you will need to make sure you click "Apply Configuration" after adding the Linux Bridges. 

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
1. AdminNet-DHCP [AdminNet-DHCP build instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(01)-AdminNet_DHCP-Build-Instructions)
2. IA-Proxy [IA-Proxy Build Instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(02)-IA_Proxy-Build-Instructions)
3. Kali [Kali Build Instructinos](https://github.com/chipmanfu/Cyber-Range/wiki/(03)-Kali-Build-Instructions)

Next, we build the SI-router to handle routing for the remaining servers.

4. SI-Router [SI-Router Build Instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(04)-SI_Router-Build-Instructions)

Then the Root DNS server

5. Root DNS [RootDNS Build Instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(05)-RootDNS-Build-Instructions)

Then the Certificate Authority so we can create the SSL certs needed for other builds.

6. CA Server [CA Server Build Instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(06)-CA_Server-Build-Instructions)

From here you can build out the rest in any order.  For simplicity, this guide will build them in the following order;
* Web-Services [Web-Services Build Instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(08)-WebServices-Build-Instructions)
* NRTS [NTRS Build Instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(08)-NTRS-Build-Instructions)
* Traffic-EmailGen [Traffic-EmailGen Build Instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(09)-Traffic_EmailGen-Build-Instruction)
* Traffic-Webhost [Traffic-Webhost Build Instructions](https://github.com/chipmanfu/Cyber-Range/wiki/(10)-Traffic_Webhost-Build-Instructions)

Next, build out each VM according to the build instructions, make sure to follow this in order.