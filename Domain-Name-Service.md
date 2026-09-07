## Record Types
A (**Address Record**): Used to resolve a name to an **IPv4 address**

AAAA (**Address Record**): Used to resolve a name to an **IPv6 address**

CNAME (**Canonical Name Record**): Used to **alias** one name to another

PTR (**Pointer Record**): Used to resolve **IPv4 address** to a name (inverse query)

MX (**Mail Exchange**): Used to identify the **email** service for a **domain**

SRV (**Service Locator**): Used to locate services such as **SIP servers**

# Create an Address Record

Open _DNS Manager_

Expand _Forward Lookup Zones_

_Right-Click_ the domain you want to add the record to

Set the name that should be tied to the IP address

Set the IP address

Toggling _Create associated pointer record_ with automatically create a pointer record for the address record

# Create a Pointer Record

Open _DNS Manager_

_Right-Click_ on _Reverse Lookup Zones_

Select _New Zone_

Use the default configurations for everything except the _Network ID_

_Network ID_ should be set to the _Network Zone_, which is the range of IP addresses used within the zone

# Adding a Workstation to the Domain

Open _Settings_

Click _Advanced System Settings_

Open the _Computer Name_ tab

Open the _Change..._ window

Enter the domain you want to add the workstation to

Enter a domain administrator's credentials to allow the request