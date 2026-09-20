# Disabling Administrator _ssh_ Priveliges

Make a backup of `/etc/ssh/sshd_config` named _sshd_config.bak_

Edit the original file to configure the _ssh daemon_

**How to Configure**

`DenyUsers <user> <user>`

Denies users to login through _ssh_

`AllowUsers <user> <user>`

Permits users to login through _ssh_

`DenyGroups <user> <user>`

Denies groups to login through _ssh_

`AllowGroups <user> <user>`

Permits groups to login through _ssh_

**Important Commands**

`sshd -t`

Outputs any found configuration errors with the _sshd_config_ file

Reload the _sshd_ service

# Setting Up DHCP

Install _dhcp-server_ using the _dnf update manager_

Make a backup of `/etc/dhcp/dhcpd_config` named _dhcpd_config.bak_

Edit the original file to configure the _dhcp daemon_

**Configuring:**
```
subnet <subnet> netmask <netmask> {
   option <option-name> <option-data>;
   option <option-name> <option-data>;
   option <option-name> <option-data>;
   range <start> <end>;
}
```

Use `man dhcp-options` to list all possible options

**Remember:** Some options such as _range_ don't use the _option_ header

For this lab you set options for:

* routers
* subnet-mask
* domain-name
* domain-name-servers
* range

Start the _dhcpd_ service

**Make sure to set dhcp to start on boot!**

# Configure the Firewall

Configure the firewall to allow _dhcp-service_ packets

`firewall-cmd --add-service=dhcp --permanent`

**_--permanent_ keeps the firewall configuration persistent through reboots!**

Reload the firewall for all changes to apply

# Having the Workstation Use DHCP

Toggle the workstation to automatically assigned the DNS server and IP address

# Other DHCP Items

**Release**

When running the `ipconfig /release` command, the host unicasts a singular packet to the DHCP server. The DHCP packet has the "release" DHCP Message Type. This tells the DHCP to return source hosts' IP address back to the pool of available IP addresses, as well as to no longer associate the host with the IP address.

**Negative Acknowledgement**

A negative acknowledgement is a packet sent by the server, when the client acknowledges an invalid IP address.  Following a negative acknowledgement, the client normally would proceed to send out a discover packet.

**Decline**

A decline is a packet sent by the client, when it determines that the offered IP address is already in use. A decline packet requires that the server is unaware the IP address is already in use, resulting in an offer being sent. A host can then send an ARP request for the IP, and if it finds it is already in use, it will decline the offer.