# Setup

**Cable** the file server

Set the **hostname**

Set the **static** IP configurations

Add it to the **domain**

Add **pointer and address records**

# Roles and Features

Add roles and features via the _Server Manager_

### File Server Roles and Features

_File Server_ **role**:

_File and Storage Services > File and iSCSI Services > File Server_

_File Server Resource Manager_ **role**:

_File and Storage Services > File and iSCSI Services > File Server Resource Manager_

### Domain Controller Roles and Features

_File Service Tools_ **feature**:

_Remote Server Administration Tools > File Service Tools_

_File Server Resource Manager Tools_ **feature**:

_Remote Server Administration Tools > File Service Tools > File Server Resource Manager Tools_

# Configure the File Server Firewall

`netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

Opens the firewall for managing the file server.

# Adding Shares

From the _Server Manager_ you can add shares now

**Remember**: Remove _Everyone_ from privileges unless you genuinely want **Everyone** to have access to it

# Mapping Shares

Add a GPO for the users you want the mapping to apply to

Add a new _Mapped Drive_:

_User Configurations > Preferences > Windows Settings > Drive Maps_

Add a new mapping, and set the file location, label, and desired letter label