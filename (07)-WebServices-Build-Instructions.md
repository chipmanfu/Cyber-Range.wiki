### Build a Ubuntu 22 Server VM
VM_Name:  **WebServices**
* OS Image to use: **ubuntu-22.04-live-server-amd64.iso**   &nbsp;&nbsp;&nbsp;&nbsp;Available at (https://ubuntu.com/download/server)
* Guest OS Family: **linux**
* Guest OS version: **Ubuntu (x64)** (VMware)&nbsp;&nbsp;&nbsp;&nbsp; or **6.x - 2.6 Kernel** (ProxMox)
* Hardware settings:  **1 CPU / 4GB RAM / 200 GB HD  / 2 NIC**
     * Add 1 additional Network Adapter
          * Set the Network Adaptor 1:  “**AdminNet**”
          * Set the Network Adaptor 2:  “**ServicesNet**”

During install, accept all defaults, only add **OpenSSH** during install.  Also use the following for initial values; 
* Your name: **user**
* Server name: **webservices**
* Username: **user**
* Password: **toor** 

After the install finishes, disconnect the iso, reboot and log in as User. <br>
Then from the commandline, we’ll set the root password and get the IP for the WebServices VM. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo bash` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`passwd` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ip a`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Take note of the first interfaces IP, should be like _172.30.0.x_ <br>
### Copy the Cyber-Range folder from the IA-Proxy to the WebServices server
**On the IA-Proxy** <br>
Open a terminal as root. (**NOTE**: You should be on the IA-Proxy VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp -r Cyber-Range/ user@172.30.0.x:/home/user`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# _172.30.0.x _is IP from WebServices <br><br>

**On WebServices** <br>
**NOTE**: Take a snapshot at this point, so you can revert if something goes wrong with the build.  After the snapshot continue on. <br>
Run the following.  (NOTE: You should be back on the WebServices VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user/Cyber-Range` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./ubuntubuild.sh` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;On the script menu select, “**4) Web Services**", then enter “**y**” to confirm. <br>
	
When it finishes, reboot <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now` <br>

When it comes back up, on the Kali VM browse to the following sites to validate the Webservices VM is working.  However, we first need to import the CA-server's root and intermediate SSL certs and add that to the kali trust store.  Below are the steps to do this.<br>
**On Kali-01** <br>
  Open a terminal and type in the following;<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/kali`<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp root@180.1.1.50:/root/ca/certs/ca.globalcert.com.crt.pem .`<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp root@180.1.1.50:/root/ca/intermediate/certs/int.globalcert.com.crt.pem .`<br>
  Then open the Firefox browser and open settings.  Go to "Privacy & Security" and find "Certificates".  Then click "View Certificates.."<br>
  In the certificate Manager window - under the "Authorities" tab, click on "Import"<br>
    Navigate to /home/kali/ca.globalcert.com.crt.pem and click "open"<br>
  In the downloading certificate window - Check the box for "Trust this CA to identify Websites", then click "OK"<br>
  Repeat the above steps for the int.globalcert.com.crt.pem<br>

Now that we've imported these SSL certs, we should be able to navigate to the following websites hosted on the webservices VM.<br>
(Note: make sure you remove the proxy settings from the Kali Browser)
* https://redbook.com
* https://dropbox.com
* https://pastebin.com

This completes the Webservices VM install.
