### Build a Vyos router VM
* VM name:  **SI-Router**
* OS Image to use: **vyos-rolling-latest.iso**  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Available at (https://support.vyos.io/en/support/solutions/)
* Guest OS Family: **linux**
* Guest OS version: **Debian GNU/Linux 11 (64-bit)** (VMware)&nbsp;&nbsp;&nbsp;&nbsp; or **6.x - 2.6 Kernel** (ProxMox)
* Hardware settings:  **1 CPU / 4GB RAM / 16 GB HD  / 4 NIC**
     * Add 3 additional Network Adapters
          * Set Network Adaptor 1:  **“AdminNet”**
          * Set Network Adaptor 2: **“RangeWAN”** 
          * Set Network Adaptor 3: **“ServicesNet”**
          * Set Network Adaptor 4: **“GraySpace”**
      
	
Then start the VM, connect the ISO via CD-ROM and install vyos.
During install, accept all defaults.  Defaults are shown in [ ], just press enter to accept.

### VYOS initial set up
Login with default creds  user: **vyos**  password: **vyos**
Next we need to install the image, the vyos iso install is live only, to make the install permanent we need to do the following. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`install image` <br>
Except all defaults until you reach “_This will destroy all data .._”, enter **yes** here. <br>
Then it will ask some more questions, just accept all defaults, until password request. <br>
Use: **toor** for the password. <br>
Then accept defaults.  <br>
When it’s finished, you need to reboot, remove the iso from the CD-rom before you do this.  Reboot with the following <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now` <br>
After the reboot, log back in using user: **vyos** password: **toor**.

### VYOS configuration
At the $ prompt, do the following to get into configuration mode.  <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`configure` <br>
At the # prompt, we’ll start setting the configuration, we'll set up the AdminNet first manually, so we can copy the rest of the configurations over from the IA-Proxy. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`set interfaces ethernet eth0 address 172.30.7.254/21` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`set service ssh` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`commit` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`save` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`exit` <br>
You should now be back at the $prompt.  

### Move the SI-Router config scripts from the IA-Proxy to the SI-Router
**On the IA-Proxy** <br>
Open a terminal as root. (**NOTE**: you should be on the IA-Proxy VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/user/Cyber-Range/SI-Router` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scp -r Scripts/ vyos@172.30.7.254:/home/vyos` <br>


**On the SI-Router** <br>
We'll run the config Scripts on SI-Router <br>
Open a terminal as root. (**Note**: you should now be back on the SI-Router VM) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd /home/vyos/Scripts` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bash` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./Eth1ServicesConfig.sh` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`./Eth2GrayConfig.sh `&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#NOTE: this script will take several minutes.. <br><br>
**NOTE**: In some VYOS builds, this script may not work by just calling the script in the command line.  If you run into this, try the following method

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sg vyattacfg -c ./Eth1ServicesConfig.sh` <br>


**NOTE**: There are two unused scripts in this directory <br>
**Eth0AdminConfig.sh** - this is in case you lose your Eth0 config. <br>
**Eth3RangeWAN.sh** - This is an example script for setting up a connection to a target domain network.  This can be renamed and configured based on what you want to set up and what target domains you ultimately connect to this environment.

This completes the SI-Router install, move on to the next system.


