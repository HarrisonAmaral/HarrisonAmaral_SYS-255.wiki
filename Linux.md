# Commands

### _clear_

Clears the terminal

### _nmcli_

`nmcli [OPTIONS] OBJECT {COMMAND/HELP}`

The command for the _Network Manager Command Line Interface_

### _nmtui_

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