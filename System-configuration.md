[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > System configuration

The system configuration maps basic settings that apply to the script as a whole. This configuration is made in the Custom Data field of the PB.

## Configurations:

### Filter for blocks with screens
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

Translated with www.DeepL.com/Translator (free version)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > System configuration