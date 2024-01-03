### Build a Ubuntu 22 Server VM
* VM Name: **Traffic-Webhost**
* OS Image to use: **ubuntu-22.04-live-server-amd64.iso**   &nbsp;&nbsp;&nbsp;&nbsp;Available at (https://ubuntu.com/download/server)
* Guest OS Family: **linux**
* Guest OS version: **Ubuntu (x64)** (VMware)&nbsp;&nbsp;&nbsp;&nbsp; or **6.x - 2.6 Kernel** (ProxMox)
* Hardware settings:  **1 CPU / 2GB RAM / 80 GB HD  / 2 NIC**
     * Add 1 Network Adapter
          * Set the Network Adaptor 1:  “**AdminNet**”
          * Set the Network Adaptor 2:  “**ServicesNet**”

During install, accept all defaults, only add **OpenSSH** during install. Also use the following for initial values; <br>
* Your name: **user**
* Server name: **traffic-webhost**
* Username: **user**
* Password: **toor**

After the install finishes, disconnect the iso, reboot and log in as User. <br>

Then from the commandline, we’ll set the root password and get the IP. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo bash` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`passwd` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ip a`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Take note of the first interfaces IP, should be like _172.30.0.x_ <br>

### Copy the Cyber-Range folder from the IA-Proxy to the Traffic-Webhost server
**On the IA-Proxy VM** <br>
Open a terminal as root. (**NOTE**: you should be on the IA-Proxy VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp -r Cyber-Range/ user@172.30.0.x:/home/user`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# _172.30.0.x _is IP from Traffic-Webhost <br>

**On the Traffic-Webhost VM** <br>
**NOTE**: Take a snapshot at this point, so you can revert if something goes wrong with the build.  After the snapshot continue on. <br>
Run the following.  (NOTE: You should be back on the Traffic-Webhost VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user/Cyber-Range` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./ubuntubuild.sh` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;On the script menu select, “**7) Traffic-WebHost**", then enter “**y**” to confirm. <br>
	
When it finishes, reboot <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now` <br>

When it comes back up, log in as root and do the following <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ls /var/www/html`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# you should see several directories. <br>

This completes the Traffic-Webhost install and the Cyber Range install.  <br> 
From Kali go to https://redbook.com/ to see the Cyber Range documentation.