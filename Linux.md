# Basic Commands

`clear`

Clears the terminal

`ip address`

Outputs the **active** IP configurations

`pwd`

Outputs the current directory

`cd <directory>`

Navigate to the designated directory

`cd ..`

Navigate backwards one directory

`cd ~`

Navigate back to the _home_ directory

`ls`

Lists the current directory's contents

`mkdir <directory-name>`

Creates a new directory given the name under the _home_ directory

`rm <file>`

Removes a file

`rmdir <directory>`

Removes an empty directory

`mv <file> <new-directory>`

Moves a file to a new directory

`cp <file> <new-directory>`

Copies a file to a new location

`chmod <who><operation><permissions> <file>`

Changes file permissions

`chmod u=rwx <file>`

Gives the owner of the file all permissions

`chgrp <group> <file>`

Changes the group of the file

`setfacl <arguement> <file>`

Configure the access control list for specific user permissions

`setfacl -m u:<user>:rwx <file>`

Gives the specified user all permissions for a file

`sudo <command>`

Run a command using _root_ privileges

`sudo -i`

Become the _root_ user for an extended time

`history`

Outputs the command history

`grep [OPTIONS] <file>`

Searches for specific text within a file

`find <directory> <criteria>`

Searches the directory for files following the given criteria

`whoami`

Outputs the user for the current session

`yum install <software>`

Installs the designated software, with _yum_ telling it to install all other needed software for it

`dnf install <software>`

Installs the designated software using the _dnf update manager_

`ssh <user>@<host>`

`systemctl <option> <service>'

Starts, stops, and statuses services

`systemctl enable <service>`

Enables a service to start on boot

`firewall-cmd --list-all`

Lists the firewall configurations

Starts a remote ssh session on the given host using the given user

`nmcli [OPTIONS] OBJECT {COMMAND/HELP}`

The command for the _Network Manager Command Line Interface_

`nmtui`

The GUI version of _nmcli_

`systemctl restart NetworkManager`

Restarts the network

# nmcli Commands

`nmcli connection show`

Shows all current active and inactive connections

`nmcli connection show <connection-name>`

Shows the designated connection's properties

`nmcli connection modify <connection-name> <property> <new-value>`

Sets the connection's designated property's value to a new value

`nmcli connection up <connection-name>`

Activates the designated connection using the current properties, or restarts it using newly changed properties

`nmcli general hostname`

Outputs the hostname

`nmcli general hostname <new-hostname>`

Sets a new hostname

# User Commands

`useradd [OPTIONS] <user>`

Adds a new user using the designated username

`passwd <user>`

Starts the process of setting a new password for the designated user

`usermod [OPTIONS] <user>`

Modifies the designated user's properties

`userdel [OPTIONS] <user>`

Deletes a user

`usermod -l <new-username> <old-username>`

Changes the designated user's username to a new username

`groups <user>`

Outputs the groups the current user is apart of

`groupadd <group>`

Creates a new group

# Important Files/Directories

`/etc/passwd`

Configuration file for user configurations

`/etc/ssh/sshd_config`

Configuration file for the ssh daemon, more in [Lab 04 | DHCP](https://github.com/HarrisonAmaral/HarrisonAmaral_SYS-255/wiki/Lab-04-%E2%80%90-DHCP)