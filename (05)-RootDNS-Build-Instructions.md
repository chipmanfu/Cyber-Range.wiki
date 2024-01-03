### Build a Ubuntu 22 Server VM
* VM name:  **RootDNS**
* OS Image to use: **ubuntu-22.04-live-server-amd64.iso**   &nbsp;&nbsp;&nbsp;&nbsp;Available at (https://ubuntu.com/download/server)
* Guest OS Family: **linux**
* Guest OS version: **Ubuntu (x64)** (VMware)&nbsp;&nbsp;&nbsp;&nbsp; or **6.x - 2.6 Kernel** (ProxMox)
* Hardware settings:  **1 CPU / 4GB RAM / 20 GB HD  / 2 NIC**
     * Add 1 additional Network Adapter
          * Set the Network Adaptor 1:  “**AdminNet**”
          * Set the Network Adaptor 2:  “**ServicesNet**”

During install, accept all defaults, only add **OpenSSH** during install. Also use the following for initial server set up values;<br>
* Your name:  **user**
* Server name: **rootdns**
* Username: **user**
* Password: **toor**
After the install finishes, disconnect the iso, reboot. <br>

Then log in as user and do the following, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo bash` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`passwd`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# set the password to “**toor**” <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ip a`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Take note of the first interfaces IP, should be like _172.30.0.x_ <br>	

### Copy the Cyber-Range folder from the IA-Proxy to the RootDNS server
**On the IA-Proxy** <br>
Open a terminal as root. (NOTE: you should be on the IA-Proxy VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp -r Cyber-Range/ user@172.30.0.x:/home/user`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# 172.30.0.x is IP from the RootDNS server <br> <br>
**On the RootDNS server** <br>
**NOTE**: Take a snapshot of the RootDNS server at this point, so you can revert if something goes wrong with the build. <br>
After the snapshot continue on. (NOTE: you should be back on the RootDNS VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user/Cyber-Range`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./ubuntubuild.sh` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;At the script menu select “**2) RootDNS**", and enter “**y**” to confirm. <br>

When it finishes, validate by doing the following <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`service bind9 status` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`nslookup pastebin.com` <br>
If validation is good, reboot.  You need to reboot to finish applying various changes, if not other points during the install will fail. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now` <br>

This completes the RootDNS install.

