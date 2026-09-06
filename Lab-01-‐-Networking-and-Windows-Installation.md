# Setting Up the Firewall

**Cable the firewall to the proper networks!**

### net0

Set _Bridge_ to **WAN**

Set _Model_ to **Intel E1000**

### net1

Set _Bridge_ to **LAN**

Set _Model_ to **Intel E1000**

# Assigning Interface

Select the _Assign Interfaces_ option in console by inputting **1**

When asked to configure the VLAN, respond with **NO**

You will then be prompted with the option to rename the **WAN** (For this lab it was renamed to vtnet0)

You will then be prompted with the option to rename the **LAN** (For this lab it was renamed to vtnet1)

## Setting Up Interface IP Addresses

### WAN

Select the _Set interface(s) IP address_ option in the console by inputting **2**

Select to configure the WAN by inputting **1**

Do **NOT** use DHCP to configure

Enter your **WAN address** (For this lab it was your assigned one: 10.0.17.109)

Set the subnet mask to **24 bits**

Set the **upstream gateway**, and set it to the **default** (For this lab it was 10.0.17.2)

Do **NOT** use DHCP for the IPv6

Press _enter_ to bypass the IPv6 configuration

Do **NOT** enable DHCP for the WAN

Do **NOT** use HTTP for the protocol

### LAN

Select the _Set interface(s) IP address_ option in the console by inputting **2**

Select to configure the LAN by inputting **2**

Do **NOT** use DHCP to configure

Enter your **LAN address** (For this lab it was your assigned one: 10.0.5.2)

Set the subnet mask to **24 bits**

There is **NO** LAN gateway, since your device is the gateway

Do **NOT** use DHCP for the IPv6

Press **ENTER** to bypass the IPv6 configuration

Do **NOT** enable DHCP for the LAN

Do **NOT** use HTTP for the protocol

# Configuring the Windows Client

**Cable the Windows client to the proper network!**

_net0_ is bridged to the **LAN**

Open up the Windows Client, and make a starting administrator account

Once logged in, update the computer name (For this lab you used wks01-harrison)

**Renaming the Compute:** _Settings > System > About > Rename this PC_

## Adding a New Local Administrator

Go into the Windows search bar, and search _lusrmgr.msc_, and open the software

Add a new user, which will server as the local administrator account

**Adding a User:** _Users > Action > New User_

Set a **username** (For this lab you used _harrison.amaral-loc_, with the _-loc_ indicating it's a local user)

Add a description

Set a **password** (Note down the password in a **secure password manager**)

Toggle _Password never expires_ to _true_, and everything else to _false_

Click _Create_ and _X_ out of the _New User_ window (Do not close the _lusrmgr.msc_ yet)

## Setting Administrator Permissions

Open up the _Groups_ tab, and _double-click_ the _Administrators_ group

Enter the **new user's username** into the box, and click _OK_

To switch to the new user, logout and login as the new user

## Configuring the Network

Open up the _run dialog box_ through the _Windows+R_ hotkey

Enter _ncpa.cpl_ and click _OK_

Select _Ethernet_

Open _Properties_

Select _Internet Protocol Version 4 (TCP/IPv4)_

Open _Properties_

Toggle on both _Use the following IP address_ and _Use the following DNS server addresses_

Set _IP address_ to _10.0.5.100_

Set _Subnet Mask_ to _255.255.255.0_

Set _Default gateway_ to _10.0.5.2_

Set _Preferred DNS server_ to _10.0.5.2_

Leave _Alternate DNS server_ **EMPTY**

Click _OK_

# Configuring the fw01 Gui

Open your browser, and head to _10.0.5.2_

Login under the _admin_ user (Default password is _pfsense_)

Skip through the Wizard

Set the _Hostname_ (You used fw01-harrison for this lab)

Set the _Domain_ (You used harrison.local for this lab)

Set the _Primary DNS_ to _8.8.8.8_

Add another DNS server

Set the new DNS server to _1.1.1.1_

Leave the _Secondary DNS_ **EMPTY**

_Override DNS_ should be toggled to _true_

Click _Next_ until you reach _Configure WAN Interface_

In _Block RFC1918 Private Networks_, _Block private networks from entering via WAN_ should be toggled to _false_

Leave everything else as the default, and finish the _Wizard Setup_

Click _System_ in the top left, and select _User Manager_

Set the password for _admin_ (Note down the password in a **secure password manager**)

_Network Interfaces_ should be set to _All_

_Outgoing Network Interfaces_ should be set to _All_

_DNS Query Forwarding_ should be toggled to _true_

**DNS Forwarding**: _Services > DNS Resolving > DNS Query Forwarding_

# Troubleshooting

### pfSense Couldn't Connect with DNS

Test 1: Pinged _8.8.8.8_ within _pfSense_ console to check for network connection

Result 1: Successful ping

Test 2: Ping _champlain.edu_ within _pfSense_ console to check for DNS connection

Result 2: Unsuccessful ping

**Solution**: Set the pfSense _net0_ and _net1_ models to _Intel E1000_, then rebooted _pfSense_

### Windows Client Couldn't Connect with DNS

Test 1: Pinged _8.8.8.8_ within _wks01_ console to check for network connection

Result 1: Successful ping

Test 2: Pinged _champlain.edu_ within _wks01_ console to check for DNS connection

Result 2: Unsuccessful ping

**Solution**: Accessed the pfSense GUI, and added _1.1.1.1_ as another usable DNS server

# Interesting Tech Terms

* **pfSense**: A free, open-source software used to secure networks. Unlike typical firewalls, pfSense is purely software, allowing consumers more flexibility with their hardware. It's based on the FreeBSD operating system, while also utilizing a custom kernel.

* **DNS Server**: A DNS server serves as a database that ties domains to IP addresses. The entire reason for its usage is that it makes navigation through the web significantly easier, as remembering domains is easier than remembering a 12 digit number. A very well know public DNS server is the Google public DNS server, which uses the 8.8.8.8 and 8.8.4.4 IP addresses.

* **Administrator Accounts**: Administrator accounts are accounts that have the highest level of authority. While administrator accounts are important for managing systems, the power they hold also makes them a risk. If a threat actor were to gain access to an administrator account, they could cause irreparable damages.

### Sources

https://www.pfsense.org/

https://developers.google.com/speed/public-dns

https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts