A place to organize and categorize objects for easier administration.

# Creating an OU Structure

Open _Active Directory Users and Computers_

Right-click on the domain, and create a new OU (This will be the main OU)

Create more OU's within the main OU for your different object types (An account OU, a computer OU, a group OU, etc.)

# Setting Policy Filter

_Server Manager > Tools > Group Policy Management_

Right-click on the main OU, and select _Create a GPO in this domain, and Link it here_

Inside the _Scope_ tab, there is a _Security Filtering_ section, which lists all groups the policy applies to.

# Editing delegation

Customize what permissions are delegated to who

Go to the _Delegation_ tab, and press the _Advanced..._ button

Make sure to set _Apply group policy_ to _false_ for the _Domain Computers_ group

# Edit Group Policy

Right-click the policy, and select _Edit..._

From here you can toggle or disable any configurations

# Where to Disable Showing Last Logins

<img width="610" height="188" alt="image" src="https://github.com/user-attachments/assets/067e072a-af06-4d3e-8399-ea6af2203ce4" />

# Commands

`gpupdate /force`

Forces all objects to update to the current group policies

`gpresult /scope <user/computer> /r`

Gives you the policies effecting specifically the active computer or user
