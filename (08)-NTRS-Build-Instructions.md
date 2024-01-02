**NOTE: you will need to have your Cobalt Strike License**

### Build a Ubuntu 22 Server VM
* VM Name: **NRTS-01**
* OS Image to use: **ubuntu-22.04-live-server-amd64.iso**  &nbsp;&nbsp;&nbsp;&nbsp;Available at (https://ubuntu.com/download/server)
* Guest OS Family: **linux**
* Guest OS version: **Ubuntu (x64)**
* Hardware settings:  **2 CPU / 4GB RAM / 40 GB HD  / 2 NIC**
     * Add 1 additional Network Adapter
          * Set the Network Adaptor 1:  “**AdminNet**”
          * Set the Network Adaptor 2:  “**Grayspace**”

During install, accept all defaults, only add **OpenSSH** during install.  Also use the following for initial values; <br>
* Your name: **user**
* Server name: **nrts-01**
* Username: **user**
* Password: **toor**
After the install finishes, disconnect the iso, reboot and log in as User. <br>

Then from the commandline, we’ll set the root password and get the AdminNet IP address. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo bash` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`passwd` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ip a`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Take note of the first interfaces IP, should be like _172.30.0.x_ <br>

### Copy the Cyber-Range folder from the IA-Proxy to the NRTS-01 server
**NOTE**:  You’ll need a valid Cobalt Strike license key for this install.  Have it ready, the script will ask for it. <br>
**On the IA-Proxy** <br>
Open a terminal as root. (NOTE: you should be on the IA-Proxy VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp -r Cyber-Range/ user@172.30.0.x:/home/user`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# _172.30.0.x_ is IP from NRTS-01 <br><br>
**On the NRTS-01** <br>
**NOTE**: Take a snapshot of NRTS-01 at this point, so you can revert if something goes wrong with the build.  After the snapshot continue on. <br>
Run the following (NOTE: you should be back on the NRTS-01 server) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user/Cyber-Range` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./ubuntubuild.sh` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;On the script menu select, “**4) Not Red Team Server (NRTS)**", then enter “**y**” to confirm. <br>
**NOTE**: The script will ask for your cobalt strike license during this install.  Enter it when it does.  <br> 

When it finishes, reboot <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now` <br>
When it comes back up, log in as root and run the following two commands to set it up for red team build automation. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ssh-keygen`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#  Accept default key save location.  Then leave passphrase blank. <br>
Next we'll set up SSH keys between the NRTS and the RootDNS server at 198.41.0.4, this enables DNS registration automation.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ssh-copy-id 198.41.0.4`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#  Use “**toor**” as the password. <br>
Next we'll set up SSH keys between the NRTS and the CAServer at 180.1.1.50, this enables SSL cert automation.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ssh-copy-id 180.1.1.50`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#  Use “**toor**” as the password. <br>

This completes the NRTS-01 install.