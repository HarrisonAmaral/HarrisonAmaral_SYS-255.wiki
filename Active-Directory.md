**Active Directory** and **DNS** are combined, DNS always comes with **Active Directory**

**Active Directory Administrator:** An administrator user that has full control over everything within the AD domain

# Adding the Active Directory Domain Services Feature

Open _Server Manager_

Click the _Manage_ drop down

Select _Add Roles and Features_

Use the default configurations until the _Server Roles_ portion

Open _Active Directory Domain Services_

Install the feature

Use the default configurations for the rest of the wizard

Back at _Server Manager_ homepage, open the _Notifications_ drop down

Click _Promote this server to a domain controller_

Select _Add a new forest_

Set the root domain

Click _Install_

Set a _Directory Service Restore Mode_ password

Use the default configurations for the rest of the wizard

Click install

# Adding Named Domain Users

Open _Active Directory Users and Computers_

Open the _Action_ drop down

Expand _New_

Select _User_

Set the visual name

Set the logon name

Set the password

Finish creation

### Adding the User to Groups

Right-Click the user

Select _Add to a group..._

Enter the groups to assign the user to (Default administrator group is _Domain Admins_)

# Adding a Workstation to the Domain

Open _Settings_

Click _Advanced System Settings_

Open the _Computer Name_ tab

Open the _Change..._ window

Enter the domain you want to add the workstation to

Enter a domain administrator's credentials to allow the request

# realmd

**Command to Install:** `dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd adcli`

**Command to Join:** `sudo realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL YOURDOMAIN.LOCAL`
