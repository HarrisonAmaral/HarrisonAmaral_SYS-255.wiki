# Configuring Active Directory

Start _ad01_ and open up the console

Login under the default _Administrator_ account (Default password should be Ch@mpl@1n!26, but it does not work)

# Troubleshooting

## Couldn't Login Under Default Administrator

### Issue 

Using the default password given for the _Administrator_ account would result in an _Incorrect Password_ response

### Attempted Solutions

* Attempted to login using the _wks01_ local administrator password

  * **Result:** Incorrect password

* Attempted to use slightly altered variants of the default password

  * **Result:** All were incorrect passwords

* Initiated a hard reset from within the ad01 console

  * **Result:** No change

* Initiated a VM reset from within Proxmox

  * **Result:** No change

* Attempted a blank password attempt

  * **Result:** Nothing

* Attempted to reset the password

  * **Result:** I need to insert a drive, which I cannot do

* Checked the VM settings for any possible way to restart Windows

  * **Result:** Take a good ass guess

* Shutdown the VM to try tomorrow

  * **Result:** 