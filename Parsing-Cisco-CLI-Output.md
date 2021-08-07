For parsing Cisco configurations, I recommend using another project, [CiscoConfParse](https://github.com/mpenning/ciscoconfparse).

Here's an example of how you could use it in an automation script:

```
from ciscoconfparse import CiscoConfParse

sh_run_output = net_os.send_receive("sh run | b interface")
parse = CiscoConfParse(sh_run_output)
# Return a list of all active interfaces (i.e. not shutdown)
active_interfaces = parse.find_objects_wo_child(r"^interf", r"shutdown")
```

This library contains some useful functions for parsing Cisco output, such as ```cisco.parsing.get_long_intf()```.
This function allows you to convert interface abbreviation to the full interface name. Such as converting ```Gi1/1``` to ```GigabitEthernet1/1```.

Example:
```
# Get a list of interface names. We could do this with CiscoConfParse too, technically.
names_list = net_os.get_intf_names()
interface = "Gi0"
full_interface_name = cisco.parsing.get_long_intf(interface, names_list)
```