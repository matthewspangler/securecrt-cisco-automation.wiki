Say you want to make a script that prints out a brief summary of interfaces.

The command to do this differs between different Cisco operating systems. For example, on IOS XE it is ```#show ip interface brief``` and on NXOS it is ```#show interface brief```.

However, you can write a script that will print out the brief summary no matter the OS. 

Start by using the DiscoverOS class to automatically determine what Cisco OS SecureCRT is connected to in the current tab.

```
net_os = cisco.discover.DiscoverOS(crt).get_os_class_instance()
```

Now ```net_os``` is an instance of a class corresponding to the current Cisco OS, like ```cisco.XE()``` or ```cisco.NXOS()```.

Each class contains a method for displaying the interface summary. Run the following method, and it will send the correct command:

```
interface_brief_summary = net_os.show_intf_brief()
```

