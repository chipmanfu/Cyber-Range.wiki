### Build a Ubuntu 22 Server VM
* VM name:  **CA-Server**
* OS Image to use: **ubuntu-22.04-live-server-amd64.iso**   &nbsp;&nbsp;&nbsp;&nbsp;Available at (https://ubuntu.com/download/server)
* Guest OS Family: **linux**
* Guest OS version: **Ubuntu (x64)** (VMware)&nbsp;&nbsp;&nbsp;&nbsp; or **6.x - 2.6 Kernel** (ProxMox)
* Hardware settings:  **1 CPU / 2GB RAM / 16 GB HD  / 2 NIC**
     * Add 1 additional Network Adapter
          * Set the Network Adaptor 1:  “**AdminNet**”
          * Set the Network Adaptor 2:  “**ServicesNet**”

During install, accept all defaults, only add **OpenSSH** during install.  Also use the following for initial values; 
* Your name: **user**
* Server name: **ca-server**
* Username: **user**
* Password: **toor**
After the install finishes, disconnect the iso, reboot and log in as User. <br>

Then from the commandline, we’ll set up a password for the root account <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo bash` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`passwd`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# use **toor** for the password <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ip a`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Take note of the first interfaces IP, should be like _172.30.0.x_ <br>

### Copy the Cyber-Range folder from the IA-Proxy to the CA-server server
**On the IA-Proxy** <br>
Open a terminal as root. (NOTE: You should be non the IA-Proxy) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp -r Cyber-Range/ user@172.30.0.x:/home/user`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# _172.30.0.x _is IP from CA-Server <br> <br>
**On the CA-Server** <br>
**NOTE**: Take a snapshot of CA-Server at this point, so you can revert if something goes wrong with the build. <br>
After the snapshot continue on. (NOTE: you should be back on the CAServer VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user/Cyber-Range` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./ubuntubuild.sh` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;On the script menu select, “**3) CA server**", then enter “**y**” to confirm. <br>
	
When it finishes, reboot <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now` <br>
	
Log back in and check that the following files exist in the correct path. <br>
* /root/ca/certs/ca.globalcert.com.crt.pem
* /root/ca/intermediate/certs/chain.globalcert.com.crt.pem
* /root/ca/intermediate/certs/int.globalcert.com.crt.pem
* /root/scripts/certmaker.sh
* /root/scripts/codesigncertmaker.sh

This completes the CA-Server install.

