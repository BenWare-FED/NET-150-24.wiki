### Overview:

This lab was to practice creating VLANs.

### Tips:
**For making a VLAN:**

In the GUI go to config > Switching > VLAN Database. Then just input a number and name and click add.

In CLI:

enable

conf terminal

vlan [number you want the vlan to be]

#[space] name [whatever you want to name the VLAN]

**Assigning VLANs to ports in CLI:**

enable 

conf terminal

interface [whatever the portname is ex: FastEthernet0/2]

switchport access vlan [whatever VLAN you wanna assign]

exit

then you can do it all over again for the next port.

**configuring a interface to be either access or trunk**

enable 

conf terminal

interface [whatever the portname is ex: FastEthernet0/2]

switchport mode [either trunk or access]
### Troubleshooting:
Make sure that you actually set the ports to the proper VLANs after creating them otherwise nothing will ping.