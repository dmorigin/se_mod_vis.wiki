[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Icon

With this graphic various symbols can be placed on a screen. There are two types of symbols. Those that are provided by the game itself and those that are implemented manually. For those symbols that are provided by SE there is a list [here](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons). Note that this list is not necessarily complete or correct. Since the list can change depending on the version of the game or the installed mods. The list of implemented symbols can be seen below.

**This graphic allows all data collectors.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_icon.jpg)

### Implemented symbols

* VIS_Icon_Delimiter: Places a rounded line there.
* VIS_Icon_BorderSimple: Places a border.

## Configuration

In addition to the standard configurations, the graphic icon contains the following additional configuration options.

### Select icon
```
Syntax: icon:value

value: string
```
The value "value" contains the name of the symbol to be displayed.

### Rotation
```
Syntax: rotation:value

value:float
```
Symbols can be rotated. The indication is in degrees. A rotation by e.g. 180° turns a symbol upside down.

### Flashing
```
Syntax: blink:value

value: bool
```
Icons can be set so that their display changes with each refresh of the screen. If the value is set to "true", the symbol is only displayed every second interval. If you want the symbol to blink faster, the interval must be shortened. It is not recommended to select a too short interval if other graphics are also displayed.

### Conditional display
```
Syntax: showon:min:max

min: float
max: float
```
It is possible that a symbol is only displayed if the indicator is within a certain value. The indicator must be above the lower or below the upper threshold value. In any other case the symbol is not displayed.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Icon