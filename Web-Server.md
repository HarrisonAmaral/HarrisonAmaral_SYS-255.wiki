Setup the virtual machine

**Disable root login**

Add the line _PermitRootLogin no_ to the /etc/ssh/sshd_config file

**Configure the Firewall**

`firewall-cmd --permanent --add-service=http`

`firewall-cmd --permanent --add-service=https`

_These configure the firewall to allow these services, which are necessary for a web server_