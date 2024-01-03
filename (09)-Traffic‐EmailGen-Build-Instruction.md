### Build a Ubuntu 22 Server VM
* VM Name: **Traffic-EmailGen**
* OS Image to use: **ubuntu-22.04-live-server-amd64.iso**  &nbsp;&nbsp;&nbsp;&nbsp;Available at (https://ubuntu.com/download/server)
* Guest OS Family: **linux**
* Guest OS version: **Ubuntu (x64)** (VMware)&nbsp;&nbsp;&nbsp;&nbsp; or **6.x - 2.6 Kernel** (ProxMox)
* Hardware settings:  **1 CPU / 2GB RAM / 25 GB HD  / 2 NIC**
     * Add 1 additional Network Adapter
          * Set the Network Adaptor 1:  “**AdminNet**”
          * Set the Network Adaptor 2:  “**ServicesNet**”

During install, accept all defaults, only add **OpenSSH** during install.  Also set use the following initial values. <br>
* Your name: **user**
* Server name: **traffic-emailgen**
* Username: **user**
* Password: **toor**

After the install finishes, disconnect the iso, reboot and log in as User. <br>
Then from the commandline, we’ll set the root password and get our IP. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo bash` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`passwd` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ip a`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Take note of the first interfaces IP, should be like _172.30.0.x_ <br>
### Copy the Cyber-Range folder from the IA-Proxy to the Traffic-EmailGen server
**On the IA-Proxy** <br>
Open a terminal as root. (**NOTE**: You should be on the IA-Proxy VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp -r Cyber-Range/ user@172.30.0.x:/home/user`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# _172.30.0.x _is IP from traffic-emailgen <br> <br>
**On the Traffic-EmailGen** <br>
**NOTE**: Take a snapshot at this point, so you can revert if something goes wrong with the build.  After the snapshot continue on. <br>
Run the following. (NOTE: You should now be back on the Traffic-EmailGen VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user/Cyber-Range` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./ubuntubuild.sh` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;On the script menu select, “**6) Traffic-EmailGen**" server, then enter “**y**” to confirm. <br>
	
When it finishes, reboot <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now` <br>
When it comes back up, log in as root, you should now see the following files in the /root directory.
* /root/buildcompose.sh
* /root/DockerFile
* /root/emailerlist.txt
* /root/killtrafficgen.sh
* /root/starttrafficgen.sh
* root/TG         # This is a folder

This completes the Traffic-EmailGen install.