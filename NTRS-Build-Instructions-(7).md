**NOTE: you will need to have your Cobalt Strike License**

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