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

