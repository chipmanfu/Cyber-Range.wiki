### Build a Ubuntu 22 Server VM
* VM Name:  **IA-Proxy**
* OS Image to use: **ubuntu-22.04.1-live-server-amd64.iso**  &nbsp;&nbsp;&nbsp;&nbsp;Available at (https://ubuntu.com/download/server)
* Guest OS Family: **linux**
* Guest OS version: **Ubuntu (x64)** (VMware)&nbsp;&nbsp;&nbsp;&nbsp; or **6.x - 2.6 Kernel** (ProxMox)
* Hardware settings:  **1 CPU / 2GB RAM / 16 GB HD  / 2 NIC**
     * Add a second Network adapter, then
          * Set the Network Adaptor 1:  “**AdminNet**”
          * Set the Network Adaptor 2:  “**InternetOut**”

During install, accept all defaults, only add **OpenSSH** during install.  Also use the following for initial server set up values;
* Your name:  **user**
* Server name: **ia-proxy**
* Username: **user**
* Password: **toor**

### Configuring the IA-Proxy
After the install finishes, disconnect the iso, reboot and log in as user.
Once logged back in do the following. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo bash` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`passwd`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# set the password to “**toor**” <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ip a` <br>

You should have two IPs set via DHCP.  Your first interface should be set to a 172.30.0.x/21 IP address provided by the AdminNet-DHCP server and an IP on the second interface provided by the internet service connection through your “internetOut” virtual switch.  If you don’t have this, you need to troubleshoot your internet connection before continuing.<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ping www.google.com`       to verify the VM has an active internet connection, if so continue. 

Next, pull down “Cyber-Range” from github.com with <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`git clone https://github.com/chipmanfu/Cyber-Range`

NOTE: Take a snapshot of IA-Proxy this point, so you can revert if something goes wrong with the build.  After the snapshot run the following.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd Cyber-Range` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./ubuntubuild.sh` <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In the script menu select **1) IA Proxy** <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enter **y** to confirm. <br>

The install will take a few minutes and will say “Installation Complete!" when it’s done. 

Run the following to validate it build successfully.<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ip a`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NOTE: Your 1st interface should now have an IP of 172.30.0.2. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`service squid status`<br>

If the above checks out, then run the following.<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now`<br>

After reboot, log back in as root.  Check squid service again, if good, move on to the next build.
