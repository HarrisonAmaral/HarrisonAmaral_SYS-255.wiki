[Linux Commands](https://github.com/HarrisonAmaral/HarrisonAmaral_SYS-255/wiki/Linux-Commands)

# Adding DHCP

**Cable the VM!**

Start the dhcp01 VM

Login using the *champuser* account (Default password was Ch@mpl@1n!26)

Configure the network and _hostname_ (Use the nmcli command, more detail on _Linux Commands_ page)

Make sure to set the method to _manual_, the DHCP can't really ask itself for it's own info

Add a privileged user (Use user commands, more detail on _Linux Commands_ page)

Add the user to the _wheel_ group (Group for administrators)

Add _dhcp01-harrison_ to the DNS records