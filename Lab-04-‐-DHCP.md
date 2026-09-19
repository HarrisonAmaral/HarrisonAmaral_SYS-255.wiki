# Disabling Administrator _ssh_ Priveliges

Edit the `/etc/ssh/sshd_config` file, add lines to add configurations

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

Install _dhcp-server_ using the _dnf update mananger_