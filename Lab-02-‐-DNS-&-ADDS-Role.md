# Configuring Active Directory

**Cable the VM!**

Start _ad01_ and open up the console

Login under the default _Administrator_ account (For this lab the default password was Ch@mpl@1n!25)

Set the password for _Administrator_ (Note down the password in a **secure password manager**)

Once logged in, update the computer name (For this lab you used _ad01-harrison_)

# Configuring the Network

Open up the _run dialog box_ through the _Windows+R_ hotkey

Enter _ncpa.cpl_ and click _OK_

Select _Ethernet_

Open _Properties_

Select _Internet Protocol Version 4 (TCP/IPv4)_

Open _Properties_

Toggle on both _Use the following IP address_ and _Use the following DNS server addresses_

Set _IP address_ to _10.0.5.5_

Set _Subnet Mask_ to _255.255.255.0_

Set _Default gateway_ to _10.0.5.2_

Set _Preferred DNS server_ to _10.0.5.2_

Leave _Alternate DNS server_ **EMPTY**

Click _OK_

# Adding ADDS Roles

Open up _Server Manager_

Open the _Manage_ drop down, the select _Add Roles and Features_

Use the default configuration up until _Server Roles_

Within the _Server Roles_ tab, select _Active Directory Domain Services_, and add the feature

Use the default configurations for the rest

Back in the _Server Manager_, the notifications tab will have a warning

From the tab, you can click _Promote this server to a domain controller_ to promote the server to open the _ADDS Configuration Wizard_

Select _Add a new forest_, and set the Root domain name (For this lab you used harrison.local)

Click install

After the installation, you will be allowed to input a DSRM password (This password is used to recover the directory in the case of an error)

Set a DSRM password (Note down the password in a **secure password manager**)

Use the default configurations for the rest

Click install

The client should then reboot

You can now login using the active directory administrator user (Uses the same password as the default _Administrator_ user)

When you log back in, the _Preferred DNS Server_ should be _127.0.0.1_ (This is the active directory pointing back at itself, I.E. using itself as the DNS)

# Add DNS Address and Pointer Records

Open _DNS Manager_

## Pointer Records

_Right-Click_ on _Reverse Lookup Zones_, and select _New Zone_

Use the default configurations for all except the _Network ID_

Set the _Network ID_ to the LAN (For this lab it was 10.0.5._)

## Address Records

Expand the _Forward Lookup Zones_ tab, and find the new root domain (For this lab it was harrison.local)

_Right-Click_ the root domain, and select _New Host_ (This will start the creation of an **Address Record**)

Create records for devices within the domain (This record will be used for DNS records, meaning pinging the set name will return the set IP)

For each record, _Create associated pointer record_ should be toggled _ON_

# Create Named Domain Users

Open _Active Directory Users and Computers_

Create necessary users, and add them to their respective groups (Do **NOT** use shared administrator accounts, separate accounts allow for accountability)

The group for administrator within the domain is _Domain Admins_

# Joining Workstations to the Domain

Preferred DNS should be the domain controller

**Flush DNS!**

Open up _Computer Name/Domain Changes_

**Computer Name/Domain Changes:** _Settings > Advanced System Settings > Computer Name > Change..._

