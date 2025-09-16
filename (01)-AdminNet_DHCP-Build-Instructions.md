### Build a Vyos router VM
* VM name: **AdminNet-DHCP**
* OS Image to use: **vyos-rolling-latest.iso** &nbsp;&nbsp;&nbsp;&nbsp;Available at (https://support.vyos.io/en/support/solutions/)
* Guest OS Family: **linux**
* Guest OS version: **Debian GNU/Linux 11 (64-bit)** (VMware)&nbsp;&nbsp;&nbsp;&nbsp; or **6.x - 2.6 Kernel** (ProxMox)
* Hardware settings:  **1 CPU / 2GB RAM / 16 GB HD  / 1 NIC**
     * Set the Network Adaptor 1:  “**AdminNet**”

Build the VM and install vyos. <br>
During install, accept all defaults.  Defaults are shown in [ ], just press enter to accept.

### VYOS initial set up
Login with default creds  user: **vyos**  password: **vyos**

The vyos live install we just did is temporary, we need to make the install permanent.
To do this, run the following. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`install image` <br>
Except all defaults until you reach “_This will destroy all data .._”, enter **yes** here. <br>
Then it will ask some more questions, just accept all defaults, until the password request.

Use: **toor** for the password.

Then accept defaults. <br>
When it’s finished, disconnect the ISO from the CD-rom, then do the following to reboot the server. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`shutdown -r now` <br>
After the reboot, log back in using user: **vyos** and password: **toor**

### VYOS configuration
At the $ prompt, do the following to get into configuration mode. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`configure` <br>
At the # prompt, we’ll start setting the configuration. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`set interfaces ethernet eth0 address 172.30.0.1/21` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`set service dhcp-server shared-network-name adminnet subnet 172.30.0.0/21 subnet-id 1` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`set service dhcp-server shared-network-name adminnet subnet 172.30.0.0/21 range 1 start 172.30.0.3`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`set service dhcp-server shared-network-name adminnet subnet 172.30.0.0/21 range 1 stop 172.30.7.253` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`commit` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`save` <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`exit` <br>
This completes the configuration of the AdminNet-DHCP server.
