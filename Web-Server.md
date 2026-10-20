Setup the virtual machine

**Disable root login**

Add the line _PermitRootLogin no_ to the 1/etc/ssh/sshd_config1 file

### HTTP

**Daemon**

Remember to use systemctl to add and **ENABLE** httpd

**Configure the Firewall**

`firewall-cmd --permanent --add-service=http`

`firewall-cmd --permanent --add-service=https`

_These configure the firewall to allow these services, which are necessary for a web server_

### Editing the Page

**Page Directory:** `/var/www/html/`

