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
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|value|string|Empty|The name of the icon.|

Which symbols are available depends on the DLC's and mods used. How you can find out which symbols are available in your system, you can read [here](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons).

***

### Rotation
```
Syntax: rotation:value
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|value|float|0.0|Rotation value in degree. Use values between 0.0° and 360°.|

Symbols can be rotated. The indication is in degrees. A rotation by e.g. 180° turns a symbol upside down.

***

### Blinking
```
Syntax: blink:value
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|value|bool|false|Switches blinking on or off.|

Icons can be set so that their display changes with each refresh of the screen. If the value is set to "true", the symbol is only displayed every second interval. If you want the symbol to blink faster, the interval must be shortened. It is not recommended to select a too short interval if other graphics are also displayed.

***

### Thickness
```
Syntax: thickness:value|type
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|value|float|0.01|Specifies how thick part of an icon is.|
|type|enum(relative,r,absolute,a)|Specifies the type of the value specification.|

This setting only has an effect if the symbol used supports this value. All symbols provided by SE have no support. Therefore it is mainly used only for symbols that come with the script.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Icon