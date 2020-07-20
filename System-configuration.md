[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > System configuration

The system configuration maps basic settings that apply to the script as a whole. This configuration is made in the ```Custom Data``` field of the PB.

## Settings:

### Filter for blocks with screens
```
Syntax : displaytag:name
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|name|string|[VIS]|Speficies the name of the tag that you want to use.|


Here you can define the name that the system uses to search for available blocks. Each block is listed which has at least one screen. If the name of such a block contains the value specified here, the system uses it.

***

### Console
```
Syntax: console:name:index
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|name|string|No|Empty|The name of the block to be used for the new output.|
|index|int|Yes|0|specifies the index of the respective LCD panel.|

This setting allows you to redirect the console output to another screen. 

***

### Setup the PB Update Frequency
```
Syntax : updatefrequency:value
Note   : Available from v0.71c
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|value|enum(fast,normal,slow)|normal|Speficies the how fast VIS is processing jobs.|

This setting can be used to define the interval at which the PB is to be called. This has a direct influence on how fast everything is processed. In the server environment it makes sense not to set the value to 'fast'. This can have a negative effect on the performance of the server.

|Value|Tick Interval|
|----------|----------|
|fast|Update every 1 tick|
|normal|Update every 10 ticks|
|slow|Update every 100 ticks|

***

### Fix visible area
```
Syntax: rtfixsize:typeid:index:size:position
Note  : Available at v0.40
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|typeid|string|Empty|Specifies the ID of the block. The ID consists of two parts. The first part is the main group and is something like this: ```MyObjectBuilder_TextPanel/```. The second part is the subgroup and describes the specific block. For example: ```LargeBlockCorner_LCD_1``` or ```SmallBlockCorner_LCD_1```. To address a specific block, both IDs must be specified. In the example e.g. ```MyObjectBuilder_TextPanel/LargeBlockCorner_LCD_1``` or ```MyObjectBuilder_TextPanel/SmallBlockCorner_LCD_1```.|
|index|int|0|specifies the ID of the respective LCD panel. Usually this value is 0 (NULL). However, blocks such as a cockpit have several LCD panels. These are numbered starting with 0 (NULL).|
|size|vec2|0,0|specifies the size of the visible area. It is a vector with 2 scalars.|
|position|vec2|0,0|set the position of the visible area. This parameter can also be omitted. In this case it is set to the value 0.0. It is only necessary if the range does not start at the upper left corner.|

With this setting it is possible to correct the visible area of an LCD panel.

***

### Maximum ship speed
```
Syntax : maxspeed:speed
Syntax : maxshipspeed:speed
Note   : Available from v0.42. Since 0.71c setting 'maxspeed' is deprecated! Use 'maxshipspeed' instead!
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|speed|float|100.0|The new maximum speed in your environment. The value is in m/s.|


This setting allows you to specify the maximum possible speed which ships can fly. The default value is 100m/s. Unfortunately I don't know of any possibility to determine this value automatically. But there are some speed mods which increase the maximum speed, so this setting was used as a workaround.

***

### Maximum quantity of an object
```
Syntax : itemamount:item:amount
Note   : Verfügbar ab v0.42
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|item|string|Empty|The name of the respective item is expected. A list of possible items can be viewed [here](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons). You can specify a single item as well as a group.|
|amount|int|0|Specifies the amount which is to be used as maximum value.|

A maximum value is required for the display of a progress bar or the display in lists. Items do not have such a maximum value. However, you generally want to have a certain amount of material in stock. So that this does not have to be determined individually each time, there is a default value for these items or their groups. You can use this setting to change exactly this default value.

Unless otherwise specified in the ```check``` setting of the data collector ```inventory```, this value is always used.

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
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|seconds|float|30.0|Specifies the interval in seconds.|


The reconstruction of the data collectors is performed at intervals. It ensures that the script can react to changes. This can be e.g. if you have added a block or if a block was destroyed by fire. With the help of this setting you can define the time span after which such a reconstruction of the data collectors should take place. The default value is 30sec. A shorter interval ensures a faster reaction to changes. But also for a higher load. A larger interval ensures less load, but it takes longer for the script to notice changes.

***

### Share custom data field with other mod/script
```
Syntax : shareconfig:value
Note : Available from v0.60
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|value|enum(true,false)|false|If this value is set to ```true``` you tell the script that the ```Custom Data``` field is also used by another script.|

Some mods or scripts also use the Custom Data field. In this case you can tell this script that this is so. If you set the value to ```true``` the script assumes that there is another configuration included. This means that the configuration of this script must be bracketed. This is done with the lines ```---//VIS``` and ```---```. An example:

```
# VIS Start config
---//VIS
screen:0

graphic:text
font:DEBUG:0:0,0
alignment:center
text:Hello World

# VIS configuration ends here
---
```

All entries outside the two lines ```---//VIS``` and ```---``` are completely ignored. However, this setting has no effect on the ```Custom Data``` field of the Programmable Block that executes this script.

***

### Configure block
```
Syntax   : blockconfig:blockname
Syntax   : blockend
Note     : Available from v0.60
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|blockname|string|Empty|The name of the block for which the configuration is to be made.|

With version v0.60 it is possible to place the configuration of an LCD display directly into the ```Custom Data``` field of the programmable block. This may be necessary if another script or mod collides with this script. This setting is initiated with ```blockconfig```. The name of the block to be configured is expected as a parameter. From the next line on, this block will be configured normally as if you would write the configuration into the ```Custom Data``` field of your LCD panel. To finish the configuration you have to close the whole thing with ```blockend```.

A small example:
```
blockconfig:Fighter Cockpit
screen:0
graphic:text
font:DEBUG:0.8:0,0,0
alignment:center
text:Hello World
blockend
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > System configuration