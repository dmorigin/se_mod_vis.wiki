When it comes to landing ships in a hangar or on other platforms and docking with the carrier or the base via the connector, you also want to get information about the respective ship. This is also possible with this script. There is only one change. Status of using ```check``` to specify which data should be collected, ```checkremote``` must be used. This is what I want to talk about here, because everything else has already been covered. Here is a small example:

```
graphic:text:connected
font::1.7
position:256,244:a
checkremote:connector:$(connector)
alignment:center
visibility:>:0
color:$(colorblue)
text:%gridname%
```
The name of the grid connected by a connector is to be specified here. The ```checkremote``` configuration expects the name of the data collector, here ```connector```, to be followed by the name of a connector. This connector is used to check if a ship is connected to this connector and then applies all information to the connected ship. In the example, the connectors of the connected ship are listed. This is used to determine the name of the grid.

Completely it looks like this:

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_remote_ship.jpg)

#### Variables:

Since version 0.5, variables can also be created in the configuration for the configuration. More about this can be found [here](https://github.com/dmorigin/se_mod_vis/wiki/Configuration-and-syntax#variables). In the example above two variables are used. Once ```$(connector)``` and ```$(colorblue)```. Variables always start with a dollar sign. The name is framed in round brackets. To define a variable you proceed similarly. Here are the examples:
```
# Blocks
$name:Dock C
$connector:Connector Dock C

# Colors
$colorblue:0,88,151
$colorred:214,52,44
$coloryellow:206,198,58
$colorgreen:33,151,55
$colorborder:255,255,255
```
First comes the dollar sign. The name of the variable follows directly after it. Then comes the colon. The colon separates the variable and its value. Anything can be used as a value. Except the colon itself.

#### The data collector for properties

In this configuration, the new data collector is also used for the first time for the properties. With the help of this data collector all properties of blocks which store a numerical value can be queried in general.

```
graphic:text:value
position:276,358:a
font::1.3
alignment:left
checkremote:property:$(connector):::DampenersOverride
visibility:>:0
color:$(colorred)
text:Enabled!
```
In this example this data collector is used to check if the dampers are on or off. The data collector expects as parameter the name or ID of the respective property. A list of possible properties is available [here](https://github.com/dmorigin/se_mod_vis/wiki/List-of-properties). If nothing else is specified, all blocks with this property are checked. In this case the value can only be 1 or 0.

***

Finally, the entire configuration. If you adopt this, be sure to change the names for blocks or groups accordingly. The configuration is very general. It is enough to adjust the variables.
```
# Blocks
$name:Dock C
$connector:Connector Dock C

# Colors
$colorblue:0,88,151
$colorred:214,52,44
$coloryellow:206,198,58
$colorgreen:33,151,55
$colorborder:255,255,255

screen:0:$(name):0,0
font:debug:0.8:255,255,255
bgcolor:0,0,0

# == Title
graphic:text
size:1.0,0.4:r
position:0.5,0.2:r
alignment:center
text:$(name)
color:$(colorblue)

graphic:icon
size:1.0,0.03:r
position:0.5,0.37:r
icon:SquareSimple
color:$(colorblue)

# ==  Docked Ship
graphic:icon
size:492,66:a
position:256,244:a
thickness:3:a
icon:VIS_Icon_Border

graphic:text:connected
font::1.7
position:256,244:a
checkremote:connector:$(connector)
alignment:center
visibility:>:0
color:$(colorblue)
text:%gridname%

graphic:text:status
font::1.7
position:256,246:a
check:connector:$(connector):false
alignment:center
color:$(coloryellow)
text:Ready to connect
visibility:==:0.5

graphic:text:status
font::1.7
position:256,246:a
check:connector:$(connector):false
alignment:center
color:$(colorred)
text:Not connected
visibility:==:0

# == Thruster Information

# thruster state
graphic:text
position:18,318:a
font::1.3
alignment:left
text:Thrusters

graphic:text:on
position:276,318:a
font::1.3
alignment:left
checkremote:thruster:$(connector)
visibility:>:0.0
color:$(colorred)
text:Active!

graphic:text:on
position:276,318:a
font::1.3
alignment:left
checkremote:thruster:$(connector)
visibility:==:0.0
color:$(colorgreen)
text:Offline

# dampeners state
graphic:text
position:18,358:a
font::1.3
alignment:left
text:Dampeners

graphic:text:value
position:276,358:a
font::1.3
alignment:left
checkremote:property:$(connector):::DampenersOverride
visibility:>:0
color:$(colorred)
text:Enabled!

graphic:text:value
position:276,358:a
font::1.3
alignment:left
checkremote:property:$(connector):::DampenersOverride
visibility:==:0
color:$(colorgreen)
text:Disabled

# ==  Energy Information
graphic:icon
position:768,295:a
size:502,170:a
thickness:3:a
color:$(colorborder)
icon:VIS_Icon_Border

graphic:text
position:522,234:a
font::1.3
alignment:left
text:Energy

# Battery
graphic:text
position:527,274:a
font::1.1
alignment:left
text:Battery

graphic:text:capacity
position:1014,274:a
font::1.1
alignment:right
checkremote:battery:$(connector)
text:%currentcapacity% / %maxcapacity%
gradient:0:$(colorred)
gradient:0.4:$(coloryellow)
gradient:0.8:$(colorgreen)

graphic:icon:inout
position:660,274:a
size:25,25:a
checkremote:battery:$(connector)
icon:Circle
gradient:-1:$(colorred)
gradient:0:$(coloryellow)
gradient:0.0001:$(colorgreen)

# Uranium
graphic:text
position:527,314:a
font::1.1
alignment:left
text:Uranium

graphic:text:fuel
position:1014,314:a
font::1.1
checkremote:reactor:$(connector)
alignment:right
text:%currentfuel% / %maxfuel%
gradient:0:$(colorred)
gradient:0.4:$(coloryellow)
gradient:0.8:$(colorgreen)

# Hydrogen
graphic:text
position:527,354:a
font::1.1
alignment:left
text:Hydrogen

graphic:text:capacity
position:1014,354:a
font::1.1
checkremote:hydrogen:$(connector)
alignment:right
text:%fillvalue% / %capacity%

graphic:icon:stockpile
position:660,354:a
size:25,25:a
checkremote:hydrogen:$(connector)
icon:Danger
visibility:>:0

# == Inventory Information

graphic:icon
position:1280,360:a
size:502,300:a
thickness:3:a
icon:VIS_Icon_Border

graphic:list:items
position:1280,360:a
size:496,294:a
checkremote:inventory:$(connector)
icon:true
text:true:currentvalue
visibility:>:0
setline:4:7
autoscroll:true:7
```