# Basic Commands

`clear`

Clears the terminal

`ip address`

Outputs the **active** IP configurations

`systemctl restart NetworkManager`

Restarts the network

`nmcli [OPTIONS] OBJECT {COMMAND/HELP}`

The command for the _Network Manager Command Line Interface_

`nmtui`

The GUI version of _nmcli_

# nmcli Commands

`nmcli connection show`

Shows all current active and inactive connections

`nmcli connection show <connection-name>`

Shows the designated connection's properties

`nmcli connection modify <connection-name> <property> <new-value>`

Sets the connection's designated property's value to a new value

`nmcli general hostname`

Outputs the hostname

`nmcli general hostname <new-hostname>`

Sets a new hostname