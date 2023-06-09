## Requirements:
* Hypervisor (instructs are based on ESXI)
* Cobalt Strike License (if you want to take advantage of some attack infrastructure automation)
* Commercial internet connection

## Overview
This guide is designed to walk through installing the CyberRange.  For reference, the term grayspace will be considered the range “simulated internet” space and the term Target Domain is the blue space that will connect to the CyberRange.  Additionally, the CyberRange is designed to automate Red Team or Opposing Forces (OPFOR) infrastructure builds.  There are several opinions on what the difference is between Red Team and OPFOR and rather than get into, I’ll just use the term OPFOR from here onward for... reasons.  

The CyberRange is designed to emulate a “fake internet” environment with a focus on manned cyber attacks.  There are systems built-in to help automate attack infrastructure systems like redirectors, cobalt strike teamservers, phishing attacks, and payload hosts.  Additionally there are features to help generate Traffic to assist in creating a more realistic environment.  The CyberRange doesn’t provide a target domain, but provides the connection points and instructions on how to connect one.  Target Domains connect to the CyberRange the a similar fashion as any company or organization connects their network to the real internet.  It should have an edge router or firewall with a public IP and several systems behind a NAT.  

## VM’s that make up the CyberRange. 
* **RootDNS** - Simulates real world DNS infrastructure, it will use the IPs of the 13 A-M real world root DNS servers.  Additionally it will use google’s DNS recursive server of 8.8.8.8.  This system will handle all your greyspace DNS needs.  When you build your Target Domains, set your external DNS to point to 8.8.8.8.  
* **CA-Server** - Provides SSL certs for grayspace web servers and the ability to code-sign binaries.  This will simulate a real world trusted Certificate Authority.  To do this, you just need to import its root and intermediate certificates into your target domain's trust store.  There is a how-to guide for this in the CyberRange documentation located in the CyberRange at www.redbook.com.  
* **SI-Router** - This will provide public IP routing for the simulated internet as well as the connection point for target domains.
* **IA-Proxy **- This will provide internet access to the real internet via a secondary NIC on all of the Grayspace VMs.  This secondary network is called the AdminNet network.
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
Connect this port group to a physical NIC via Uplink on the ESXI server and connect that to your Target Domain assuming it resides on another ESXI server.
* **InternetOut** - Provides internet access to the AdminNet through a proxy.  
Connect this port group to a physical NIC via Uplink on the ESXI server and connect that to your ISP internet connection. 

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
	

# AdminNet-DHCP Build instructions (1)

Build a Vyos router VM
* VM name: AdminNet-DHCP
* OS Image to use: vyos-rolling-latest.iso
* Guest OS Family: linux
* Guest OS version: Debian GNU/Linux 11 (64-bit)
* Hardware settings:  1 CPU / 2GB RAM / 16 GB HD  / 1 NIC
* * Set the Network Adaptor 1:  “AdminNet”

Then start the VM, connect the ISO via CD-ROM and install vyos.
During install, accept all defaults.  Defaults are shown in [ ], just press enter to accept.

VYOS initial set up
Login with default creds  user: vyos  password: vyos
The vyos live install we just did is temporary, we need to make the install permanent.
To do this, run the following.
install image
Except all defaults until you reach “This will destroy all data ..”, enter yes here.
Then it will ask some more questions, just accept all defaults, until the password request.
Use: toor for the password.
Then accept defaults.  
When it’s finished, disconnect the ISO from the CD-rom, then do the following to reboot the server.
shutdown -r now
After the reboot, log back in using user: vyos and password: toor

VYOS configuration
At the $ prompt, do the following to get into configuration mode.
configure
At the # prompt, we’ll start setting the configuration. 
set interfaces ethernet eth0 address 172.30.0.1/21
set service dhcp-server shared-network-name adminnet subnet 172.30.0.0/21
set service dhcp-server shared-network-name adminnet subnet 172.30.0.0/21 range 1 start 172.30.0.3
set service dhcp-server shared-network-name adminnet subnet 172.30.0.0/21 range 1 stop 172.30.7.253
commit
save
exit

This completes the configuration of the AdminNet-DHCP server.


IA-Proxy Build instructions  (2)

Build a Ubuntu 22 Server VM
VM Name:  IA-Proxy
OS Image to use: ubuntu- 22.04.1-live-server-amd64.iso
Guest OS Family: linux
Guest OS version: Ubuntu (x64)
Hardware settings:  1 CPU / 2GB RAM / 16 GB HD  / 2 NIC
	Add a second Network adapter, then
Set the Network Adaptor 1:  “AdminNet”
Set the Network Adaptor 2:  “InternetOut”

During install, accept all defaults, only add OpenSSH during install.
Your name:  user
Server name: ia-proxy
Username: user
Password: toor
After the install finishes, disconnect the iso, reboot and log in as User.
Once logged back do the following.
sudo bash
passwd             # set the password to “toor”
ip a
You should have two IPs set via DHCP.  Your first interface should be set to a 172.30.0.x/21 IP address provided by the AdminNet-DHCP server and an IP on the second interface provided by the internet service connection through your “internetOut” virtual switch.  If you don’t have this, you need to troubleshoot your internet connection before continuing.

Ping [www.google.com](http://www.google.com/), to verify the VM has an active internet connection, if so continue.

Next, pull down “Cyber-Range” from github.com with
	git clone https://github.com/chipmanfu/Cyber-Range

NOTE: Take a snapshot of IA-Proxy this point, so you can revert if something goes wrong with the build.  After the snapshot run the following.
cd Cyber-Range
./ubuntubuild.sh
     In the script menu select 1) IA Proxy
     Enter y to confirm.
The install will take a few minutes and will say “Installation Complete when it’s done. 
Run the following to validate it build successfully.
ip a 		NOTE: Your 1st interface should now have an IP of 172.30.0.2. 
service squid status
If the above checks out, then run the following.
shutdown -r now
After reboot, log back in as root.  Check squid service again, if good, move on to the next build.


Kali Build instructions (3)

Build a Kali VM
OS Image to use: kali-linux-2022.4-installer-amd64.iso (or whatever the latest is)
Hardware settings:  1 CPU / 4GB RAM / 100 GB HD  / 2 NIC
Guest OS Family: linux
Guest OS version: Debian GNU/Linux 12 (64-bit)
Set the Network Adaptor 1:  “AdminNet”
Set the Network Adaptor 2:  “Grayspace”

During install, select “Install”
When it asks which network interface to select as primary, select eth1
The network will try to establish an IP via DHCP and this will fail.
ON the next screen select “Do not configure the network at this time”
For user, enter kali
For password, enter toor
Then accept all defaults until you get to “write changes to disk”, change this to yes and hit continue
At “choose software to install” accept defaults and continue
At “Install the GRUB boot loader to your primary drive” select yes
At “Device for boot loader install”, select /dev/sda.
At install finished, select continue to reboot.

Configure networking
We didn’t set up networking during install, so we need to do that now.
Open a terminal, and do the following
	sudo zsh
	passwd 
	vi /etc/network/interfaces
Set “interfaces” to the following.
		auto lo
		iface lo inet loopback

		auto eth0
		iface eth0 inet dhcp

		auto eth1
		iface eth1 inet static
			address 5.29.2.2/20
			gateway 5.29.0.1
		
Save changes.

Next, you need to set the DNS resolver
	vi /etc/resolv.conf
Set “resolve.conf”  to the following.
		Nameserver 8.8.8.8
	
Save Changes.

Next, restart networking and check if you got a DHCP lease on eth0
	service networking restart
ip a
You should see that eth0 was given an IP in the 172.30.0.x/21 range via dhcp.

Then test the proxies ability to reach the internet from the kali box.  
On kali open the firefox browser, edit settings, go to “Network Settings” and click “Settings.
Then put in a proxy of 172.30.0.2  port 9999, make sure to check “Also use this proxy for HTTPS”



Then open a new tab and go to [www.google.com](http://www.google.com/) and see if it loads.  If it does then the Admin-net-DHCP server and IA-Proxy are both working correctly.  Move on to the next build.


SI-Router Build instructions (4)
Build a Vyos router VM
VM name:  SI-Router
OS Image to use: vyos-rolling-latest.iso
Guest OS Family: linux
Guest OS version: Debian GNU/Linux 11 (64-bit)
Hardware settings:  1 CPU / 4GB RAM / 16 GB HD  / 4 NIC
Add 3 additional Network Adapters
Set Network Adaptor 1:  “AdminNet”
Set Network Adaptor 2: “ServicesNet”
Set Network Adaptor 3: “GraySpace”
Set Network Adaptor 4: “RangeWAN”    
	Then start the VM, connect the ISO via CD-ROM and install vyos.
During install, accept all defaults.  Defaults are shown in [ ], just press enter to accept.

VYOS initial set up
Login with default creds  user: vyos  password: vyos
Next we need to install the image, the vyos iso install is live only, to make the install permanent we need to do the following.
install image
Except all defaults until you reach “This will destroy all data ..”, enter yes here.
	Then it will ask some more questions, just accept all defaults, until password request.
	Use: toor for the password.
Then accept defaults.  
When it’s finished, you need to reboot, remove the iso from the CD-rom before you do this.  Reboot with the following
shutdown -r now
After the reboot, log back in using user: vyos password: toor.

VYOS configuration
At the $ prompt, do the following to get into configuration mode. 
configure
At the # prompt, we’ll start setting the configuration, we'll set up the AdminNet first manually, so we can copy the rest of the configurations over from the Kali box we built earlier.
set interfaces ethernet eth0 address 172.30.7.254/21
set service ssh
commit
save
exit 
You should now be back at the $prompt.  

Move the SI-Router config scripts from the IA-Proxy to the SI-Router
On the IA-Proxy
Open a terminal as root. (NOTE: you should be on the IA-Proxy VM)
	cd /home/user/Cyber-Range/SI-Router
	scp -r Scripts/ vyos@172.30.7.254:/home/vyos

Run config Scripts on SI-Router
On the SI-Router box
Open a terminal as root. (Note: you should now be back on the SI-Router VM)
	cd /home/vyos/Scripts
	bash
./Eth1ServicesConfig.sh
	./Eth2GrayConfig.sh                         #NOTE: this script will take several minutes..

NOTE: There are two unused scripts in this directory
Eth0AdminConfig.sh - this is in case you lose your Eth0 config.
Eth3RangeWAN.sh - This is an example script for setting up a connection to a target domain network.  This can be renamed and configured based on what you want to set up and what target domains you ultimately connect to this environment.


RootDNS Build Instructions (5)
Build a Ubuntu 22 Server VM
VM name:  RootDNS
OS Image to use: ubuntu- 22.04-live-server-amd64.iso
Guest OS Family: linux
Guest OS version: Ubuntu (x64)
Hardware settings:  1 CPU / 4GB RAM / 20 GB HD  / 2 NIC
	Add 1 additional Network Adapter
Set the Network Adaptor 1:  “AdminNet”
Set the Network Adaptor 2:  “ServicesNet”

During install, accept all defaults, only add OpenSSH during install.
Your name:  user
Server name: ia-proxy
Username: user
Password: toor
After the install finishes, disconnect the iso, reboot.

Then log in as user and do the following,
sudo bash
	passwd 		# set the password to “toor”
	ip a			# Take note of the first interfaces IP, should be like 172.30.0.x	

Copy the Cyber-Range folder from the IA-Proxy to the RootDNS server
On the IA-Proxy
Open a terminal as root. (NOTE: you should be on the IA-Proxy VM)
	cd /home/user
	scp -r Cyber-Range/ user@172.30.0.x:/home/user    # 172.30.0.x is IP from the RootDNS server
On the RootDNS server
NOTE: Take a snapshot of the RootDNS server at this point, so you can revert if something goes wrong with the build.  
After the snapshot continue on. (NOTE: you should be back on the RootDNS VM)
	cd /home/user/Cyber-Range
	./ubuntubuild.sh
At the script menu select “2” - RootDNS, and enter “y” to confirm.

When it finishes, validate by doing the following
	service bind9 status
	nslookup pastebin.com
If validation is good, reboot.  You need to reboot to finish applying various changes, if not other points during the install will fail.
	shutdown -r now

This completes the RootDNS install.

CA Server Build Instructions (6)
Build a Ubuntu 22 Server VM
	VM name:  CAServer
OS Image to use: ubuntu- 22.04-live-server-amd64.iso
Guest OS Family: linux
Guest OS version: Ubuntu (x64)
Hardware settings:  1 CPU / 2GB RAM / 16 GB HD  / 2 NIC
	Add 1 additional Network Adapter
Set the Network Adaptor 1:  “AdminNet”
Set the Network Adaptor 2:  “ServicesNet”

During install, accept all defaults, only add OpenSSH during install.
Your name: user
Server name: ca-proxy
Username: user
Password: toor
After the install finishes, disconnect the iso, reboot and log in as User.

Then from the commandline, we’ll set up a password for the root account
	sudo bash
passwd           		# use toor for the password
	ip a			# Take note of the first interfaces IP, should be like 172.30.0.x	

Copy the Cyber-Range folder from the IA-Proxy to the RootDNS server
On the IA-Proxy
Open a terminal as root. (NOTE: You should be non the IA-Proxy)
	cd /home/user
	scp -r Cyber-Range/ user@172.30.0.x:/home/user    # 172.30.0.x is IP from CAServer
On the CAServer
NOTE: Take a snapshot of CAServer at this point, so you can revert if something goes wrong with the build.  
After the snapshot continue on. (NOTE: you should be back on the CAServer VM)
cd /home/user/Cyber-Range
./ubuntubuild.sh
	On the script menu select, “3” for CA server, then enter “y” to confirm.
	
When it finishes, reboot
	shutdown -r now
	
Log back in and check that the following files exist in the correct path.
/root/ca/certs/ca.globalcert.com.crt.pem
/root/ca/intermediate/certs/chain.globalcert.com.crt.pem
/root/ca/intermediate/certs/int.globalcert.com.crt.pem
/root/scripts/certmaker.sh
/root/scripts/codesigncertmaker.sh

This completes the CAServer install.

NRTS Build Instructions (7)   (NOTE: you will need to have your Cobalt Strike License)
Build a Ubuntu 22 Server VM
	VM Name: NRTS-01
OS Image to use: ubuntu- 22.04-live-server-amd64.iso
Guest OS Family: linux
Guest OS version: Ubuntu (x64)
Hardware settings:  1 CPU / 2GB RAM / 20 GB HD  / 2 NIC
	Add 1 additional Network Adapter
Set the Network Adaptor 1:  “AdminNet”
Set the Network Adaptor 2:  “ServicesNet”

During install, accept all defaults, only add OpenSSH during install.
Your name: user
Server name: ca-proxy
Username: user
Password: toor
After the install finishes, disconnect the iso, reboot and log in as User.

Then from the commandline, we’ll set the root password and get out adminnet IP address.
	sudo bash
	passwd
	ip a			# Take note of the first interfaces IP, should be like 172.30.0.x	

Copy the Cyber-Range folder from the IA-Proxy to the NRTS-01 server
NOTE:  You’ll need a valid Cobalt Strike license key for this install.  Have it ready, the script will ask for it.
On the IA-Proxy
Open a terminal as root. (NOTE: you should be on the IA-Proxy VM)
	cd /home/user
	scp -r Cyber-Range/ user@172.30.0.x:/home/user    # 172.30.0.x is IP from NRTS-01
On the NRTS-01
NOTE: Take a snapshot of NRTS-01 at this point, so you can revert if something goes wrong with the build.  After the snapshot continue on.
Run the following (NOTE: you should be back on the NRTS-01 server)
      	cd /home/user/Cyber-Range
	./ubuntubuild.sh
On the script menu select, “4” for Not Red Team Server, then enter “y” to confirm.
NOTE: The script will ask for your cobalt strike license during this install.  Enter it when it does.  

When it finishes, reboot
	shutdown -r now
When it comes back up, log in as root and run the following two commands to set it up for red team build automation.
	ssh-keygen   	      		#  Accept default key save location.  Then leave passphrase blank.
	ssh-copy-id 198.41.0.4 	#  Use “toor” as the password.
	ssh-copy-id 180.1.1.50	#  Use “toor” as the password.

This completes the NRTS-01 install.

Webservices Build Instructions (8)
Build a Ubuntu 22 Server VM
VM_Name:  WebServices
OS Image to use: ubuntu- 22.04-live-server-amd64.iso
Guest OS Family: linux
Guest OS version: Ubuntu (x64)
Hardware settings:  1 CPU / 2GB RAM / 100 GB HD  / 2 NIC
	Add 1 additional Network Adapter
Set the Network Adaptor 1:  “AdminNet”
Set the Network Adaptor 2:  “ServicesNet”

During install, accept all defaults, only add OpenSSH during install.
Your name: user
Server name: ca-proxy
Username: user
Password: toor
After the install finishes, disconnect the iso, reboot and log in as User.

Then from the commandline, we’ll pull the github in
	sudo bash
	passwd
	ip a			# Take note of the first interfaces IP, should be like 172.30.0.x
  Copy the Cyber-Range folder from the IA-Proxy to the WebServices server
On the IA-Proxy
Open a terminal as root. (NOTE: You should be on the IA-Proxy VM)
	cd /home/user
	scp -r Cyber-Range/ user@172.30.0.x:/home/user    # 172.30.0.x is IP from WebServices

On the WebServices 
NOTE: Take a snapshot at this point, so you can revert if something goes wrong with the build.  After the snapshot continue on.
Run the following.  (NOTE: You should be back on the WebServices VM)
      	cd /home/user/Cyber-Range
./ubuntubuild.sh
		On the script menu select, “5” for webservice server, then enter “y” to confirm.
	
When it finishes, reboot
	shutdown -r now

When it comes back up, on the Kali VM browse to the following sites to validate the Webservices VM is working;  (Note: make sure you remove the proxy settings from the Kali Browser)
	https://redbook.com
	https://dropbox.com
	https://pastebin.com

This completes the Webservices VM install.
Traffic-EmailGen Build Instructions (9)
Build a Ubuntu 22 Server VM
VM Name: Traffic-EmailGen
OS Image to use: ubuntu- 22.04-live-server-amd64.iso
Guest OS Family: linux
Guest OS version: Ubuntu (x64)
Hardware settings:  1 CPU / 2GB RAM / 25 GB HD  / 2 NIC
Add 1 additional Network Adapter
Set the Network Adaptor 1:  “AdminNet”
Set the Network Adaptor 2:  “ServicesNet”

During install, accept all defaults, only add OpenSSH during install.
Your name: user
Server name: ca-proxy
Username: user
Password: toor
After the install finishes, disconnect the iso, reboot and log in as User.

Then from the commandline, we’ll pull the github in
sudo bash
	passwd
	ip a			# Take note of the first interfaces IP, should be like 172.30.0.x
  Copy the Cyber-Range folder from the IA-Proxy to the Traffic-EmailGen server
On the IA-Proxy
Open a terminal as root. (NOTE: You should be on the IA-Proxy VM)
	cd /home/user
	scp -r Cyber-Range/ user@172.30.0.x:/home/user    # 172.30.0.x is IP from WebServices
On the Traffic-EmailGen
NOTE: Take a snapshot at this point, so you can revert if something goes wrong with the build.  After the snapshot continue on
Run the following. (NOTE: You should now be back on the Traffic-EmailGen VM)
      	cd /home/user/Cyber-Range
	./ubuntubuild.sh
On the script menu select, “6” for Traffic-Gen server, then enter “y” to confirm.
	
When it finishes, reboot
	shutdown -r now
	
When it comes back up, log in as root, you should now see the following files in the /root directory.

/root/buildcompose.sh
/root/DockerFile
/root/emailerlist.txt
killtrafficgen.sh
starttrafficgen.sh
root/TG   folder

This completes the Traffic-EmailGen install.
Traffic-Webhost Build Instructions (10)
Build a Ubuntu 22 Server VM
VM Name: Traffic-Webhost
OS Image to use: ubuntu- 22.04-live-server-amd64.iso
Hardware settings:  1 CPU / 2GB RAM / 80 GB HD  / 2 NIC
Guest OS Family: linux
Guest OS version: Ubuntu (x64)
Set the Network Adaptor 1:  “AdminNet”
Set the Network Adaptor 2:  “ServicesNet”

During install, accept all defaults, only add OpenSSH during install.
Your name: user
Server name: ca-proxy
Username: user
Password: toor
After the install finishes, disconnect the iso, reboot and log in as User.

Then from the commandline, we’ll pull the github in
	sudo bash
	passwd
ip a			# Take note of the first interfaces IP, should be like 172.30.0.x

  Copy the Cyber-Range folder from the IA-Proxy to the Traffic-Webhost server
On the IA-Proxy VM
Open a terminal as root. (NOTE: you should be on the IA-Proxy VM)
	cd /home/user
	scp -r Cyber-Range/ user@172.30.0.x:/home/user    # 172.30.0.x is IP from Traffic-Webhost

On the Traffic-Webhost VM
NOTE: Take a snapshot at this point, so you can revert if something goes wrong with the build.  After the snapshot continue on.
Run the following.  (NOTE: You should be back on the Traffic-Webhost VM)
      	cd /home/user/Cyber-Range
	./ubuntubuild.sh
		On the script menu select, “7” for webservice server, then enter “y” to confirm.
	
When it finishes, reboot
	shutdown -r now

When it comes back up, log in as root and do the following
	ls /var/www/html		# you should see several directories.

This completes the Traffic-Webhost install and the Cyber Range install.  
From Kali go to https://redbook.com/ to see the Cyber Range documentation.
