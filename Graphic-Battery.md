[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Battery

This graphic is very special. It shows the current status of the batteries. It is special because it allows only one data collector and this is the data collector "battery". The graphic accesses the data stock directly to display everything correctly. The display is done as a matrix in which all batteries that have been specified are shown individually.

**This graphic only allows the data collector "battery"!**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_battery.jpg)

## Configuration

The graphic Battery contains the following additional configuration options in addition to the standard configurations.

### Number of columns
```
Syntax : cols:value
Default: 0

value: int
```
Specifies the number of columns to be used for the display. If the value is 0 (NULL), the value is determined automatically.

### Number of rows
```
Syntax : rows:value
Default: 0

value: int
```
Specifies the number of lines to be used for the display. If the value is 0 (NULL), the value is determined automatically.

### Spacing
```
Syntax : margin:value
Default: 4.0

value: float
```
Indicates the distance between the individual batteries. The value is given in pixels.

### Colors
```
Syntax : battery colors:group:(group colors)+

group: string
```
Here you can set the colors to be used. There are several groups of colors. The first parameter "group" determines which group you want to set. After that come the colors for this group. The following groups exist:

* **onoff**: Defines the color of the frame when the battery is off. ```batterycolor:onoff:255,0,0```
* **load**: Defines the color used for the frame to indicate if the battery is currently drawing more power than it can supply. The first color is used when the battery is currently discharging and the second when it is being charged. ```batterycolor:charging:255,0,0:0,255,0```
* **mode**: Defines the two colours to be used for the frame and the symbol, indicating whether the battery is set to "charge" or "discharge". The first color is used for "charging" and the second for "discharging". ```batterycolor:mode:254,69,7:0,0,255```
* **bar**: Defines the color gradient that is used to display the charge level. Two colors are expected. The first color defines the charge state 0 (discharge). The second color indicates state of charge 1 (charged). ```batterycolor:bar:255,0,0:0,255,0```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Battery