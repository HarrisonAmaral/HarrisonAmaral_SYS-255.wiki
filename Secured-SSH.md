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
