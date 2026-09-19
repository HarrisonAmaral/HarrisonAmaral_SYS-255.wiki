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

`systemctl reload sshd`

Reloads the ssh daemon with the current configuration file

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
}
```

Use `man dhcp-options` to list all possible options

For this lab you set options for:

* routers
* subnet-mask
* domain-name
* domain-name-servers
* range