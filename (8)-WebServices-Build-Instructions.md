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
