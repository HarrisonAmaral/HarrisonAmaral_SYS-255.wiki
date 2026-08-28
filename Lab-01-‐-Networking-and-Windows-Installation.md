# Setting Up the Firewall

**Cable the firewall to the proper networks!**

_net0_ is bridged to the **WAN**

_net1_ is bridged to the **LAN**

# Assigning Interface

Select the _Assign Interfaces_ option in console by inputting **1**

When asked to configure the VLAN, respond with **NO**

You will then be prompted with the option to rename the **WAN** (For this lab it was renamed to vtnet0)

You will then be prompted with the option to rename the **LAN** (For this lab it was renamed to vtnet1)

# Setting Up Interface IP Addresses

## WAN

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

## LAN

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

Open up the Windows Client, and make an administrator account to start with (You later will create a local administrator account)

Once logged in, rename the computer name (For this lab you used wks01-harrison)

**Renaming the Compute:** _Settings > System > About > Rename this PC_

## Adding a New Local Administrator

Go into the Windows search bar, and search _lusrmgr.msc_, and open the software

Add a new user, which will server as the local administrator account

**Adding a User:** _Users > Action > New User_

Set a **username** (For this lab you used _harrison.amaral-loc_, with the _-loc_ indicating it's a local user)

Set a **password** (Note down the password in a **secure password manager**)

