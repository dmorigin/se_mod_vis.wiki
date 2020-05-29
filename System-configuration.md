[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > System configuration

The system configuration maps basic settings that apply to the script as a whole. This configuration is made in the Custom Data field of the PB.

## Configurations:

### Filter for blocks with displays
```
Syntax : displaytag:name
Default: "[VIS]"

name: string
```

Here you can define the name that the system uses to search for available blocks. Each block is listed which has at least one screen. If the name of such a block contains the value specified here, the system uses it.

### Create template
```
Syntax: template:name

name: string
```

With this configuration a new template can be created which can be used for a screen. As value the name of the [Template](https://github.com/dmorigin/se_mod_vis/wiki/Templates) is expected. This configuration starts a new block in the hierarchy. In this block all configurations are possible which a [Template](https://github.com/dmorigin/se_mod_vis/wiki/Templates) allows.

***
_**Note:**_
The [Templates](https://github.com/dmorigin/se_mod_vis/wiki/Templates) are currently not fully implemented! For more information see the [Template](https://github.com/dmorigin/se_mod_vis/wiki/Templates) documentation.
***

### Console
```
Syntax: console:name:index

name : string
index: integer
```
This configuration allows you to redirect this output on the console to another screen. The name of the block to be used for the new output is expected as parameter. The second parameter specifies the index of the respective LCD panel. The default value is 0 (NULL).

***

### Fix visible area
```
Syntax: rtfixsize:typeid:index:size:position
Note  : Available at v0.40

typeid  : string
index   : integer
size    : vec2
position: vec2
```
With this configuration it is possible to correct the visible area of an LCD panel. The first parameter typeid specifies the ID of the block. The ID consists of two parts. The first part is the main group and is something like this: ```MyObjectBuilder_TextPanel/```. The second part is the subgroup and describes the specific block. For example: ```LargeBlockCorner_LCD_1``` or ```SmallBlockCorner_LCD_1```. To address a specific block, both IDs must be specified. In the example e.g. ```MyObjectBuilder_TextPanel/LargeBlockCorner_LCD_1``` or ```MyObjectBuilder_TextPanel/SmallBlockCorner_LCD_1``` . The second parameter index specifies the ID of the respective LCD panel. Usually this value is 0 (NULL). However, blocks such as a cockpit have several LCD panels. These are numbered starting with 0 (NULL). The third parameter specifies the size of the visible area. It is a vector with 2 scalars. The last parameter creates the position of the visible area. This parameter can also be omitted. In this case it is set to the value 0.0. It is only necessary if the range does not start at the upper left edge.

***
### Maximum speed
```
Syntax : maxspeed:value
Note   : Available at v0.42
Default: 100

value: float
```

This configuration allows you to specify the maximum possible speed which ships can fly. The default value is 100m/s. Unfortunately I don't know of any possibility to determine this value automatically. But there are some speed mods which increase the maximum speed, so this configuration was used as a work around.

***
### Maximum quantity of an object
```
Syntax : itemamount:item:value
Note   : Verfügbar ab v0.42

item : string
value: int
```

A maximum value is required for the display of a progress bar or the display in lists. Objects do not have such a maximum value. However, you generally want to have a certain amount of material in stock. So that this does not have to be determined individually each time, there is a default value for these objects or their groups. You can use this configuration to change exactly this default value.

Unless otherwise specified in the ```check``` configuration of the data collector ```inventory```, this value is always used.

With the first parameter ```item``` the name of the respective item is expected. A list of possible items can be viewed [here](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons). You can specify a single item as well as a group. The second parameter ```value``` specifies the amount which is to be used as maximum value.

Some examples:
```
# Change Default for all Components
itemamount:Component/:4000

# Change Default for uranium
itemamount:Ingot/Uranium:2000
```

_**Note:**_
It is not necessary to specify the prefix ```MyObjectBuilder_```.

***
### Interval for data collector reconstruction
```
Syntax : recointerval:seconds
Note : Available from v0.52c

seconds : float
```

The reconstruction of the data collectors is performed at intervals. It ensures that the script can react to changes. This can be e.g. if you have added a block or if a block was destroyed by fire. With the help of this configuration you can define the time span after which such a reconstruction of the data collectors should take place. The default value is 30sec. A shorter interval ensures a faster reaction to changes. But also for a higher load. A larger interval ensures less load, but it takes longer for the script to notice changes.

***
### Share custom data field with other mod/script
```
Syntax : shareconfig:value
Note : Available from v0.60

value : true|false
```
Some mods or scripts also use the Custom Data field. In this case you can tell this script that this is so. If you set the value to ``true'' the script assumes that there is another configuration included. This means that the configuration of this script must be bracketed. This is done with the lines ```---//VIS``` and ```---```. An example:

```
# VIS Start config
---//VIS
display:0

graphic:text
font:DEBUG:0:0,0
alignment:center
text:Hello World

# VIS configuration ends here
---
```

All entries outside the two lines ```---//VIS``` and ```---``` are completely ignored. However, this configuration has no effect on the custom data field of the Programmable Block that executes this script.

***
### Configure block
```
Syntax : blockconfig:block
Syntax : blockend
Note   : Available from v0.60

block  : string
```

With version v0.60 it is possible to place the configuration of an LCD display directly into the ```Custom Data``` field of the programmable block. This may be necessary if another script or mod collides with this script. This configuration is initiated with ```blockconfig```. The name of the block to be configured is expected as a parameter. From the next line on, this block will be configured normally as if you would write the configuration into the custom data field of the block. To finish the configuration you have to close the whole thing with ```blockend```.

A small example:
```
blockconfig:Fighter Cockpit
display:0
graphic:text
font:DEBUG:0.8:0,0,0
alignment:center
text:Hello World
blockend
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > System configuration