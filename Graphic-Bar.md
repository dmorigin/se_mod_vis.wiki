[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Bar

This is not a bar where you can get drinks, but a progress bar that stands for a value. This value is either between 0.0 and 1.0 or between -1.0 and +1.0. As soon as the minimum value is negative, the progress bar becomes double sided.

**This graphic allows all data collectors.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_bar.jpg)

### Different styles

It is possible to select different styles for the bar display. The style you choose has certain options that are required for the bar. These must be specified during configuration. If no style is specified, a simple bar will be displayed.

### Set size

With version 0.45 the progress bar can be rotated freely. This has a direct influence on the size setting. Normally the frame is defined here, which indicates how large a graphic should be. The free rotation changes this. For progress bars, the X-axis indicates the thickness (or width). The Y-axis on the other hand indicates the length of the progress bar.

## Configuration

The Graphic Bar contains the following additional configuration options in addition to the standard configurations.

### Set style
```
Syntax : style:name:rotation:(options)+
Default: simple:0.0

name    : string
rotation: float
```
Defines the style of the bar. The ```name``` parameter specifies the name of the style. The second parameter ```rotation``` can be used to specify the rotation of the progress bar. The specification is in degrees. If the value is 0° (is default) the progress bar is vertical and the bar moves from bottom to top. For the style "tiles" the following additional options are available.

***
**Notice:**
Starting with version 0.45 the progress bar can be rotated freely. Therefore the second parameter has changed. All older versions expect a boolean value here. This indicates whether the progress bar should be aligned vertically (true) or horizontally (false).
***

```
tileCount    : int
tileSpace    : float
tileSpaceType: relative|r|absolute|a
tileName     : string

Example: style:tiles:false:20:4.0:absolute:SquareSimple
```
With ```tileCount``` you can specify how many blocks the bar should consist of and with ```tileSpace``` you can specify the distance between the blocks. Starting with version 0.43b, ```tileName``` can be used to specify the name of the sprite, which can be used to display the sections. All names which are provided by SE as sprites are allowed.

The list of possible styles
* **simple**: Representation of a simple bar with a single bar. The bar is either displayed in a single color or, in the case of a gradient, interpolated linearly between the threshold values.
* **segments**: Representation is made by a bar which is divided into individual segments. The segments are contiguous, where each segment has the color of the gradient that was specified.
* **tiles**: The bar is represented by separate blocks. The number of blocks can be specified, as well as the distance between the blocks. The color of each block is interpolated linearly between the thresholds.

***

### Border
```
Syntax : border:size:sizeType:color
Default: 0.0:relative:179,237,255

size    : float
color   : color
sizeType: relative|r|absolute|a
```
Defines the size of the border. If the border has a size value of 0, no border is displayed.

**Notice: This setting is moved to the general graphic settings! See [here](https://github.com/dmorigin/se_mod_vis/wiki/Graphics#border)**

***

### Background color
```
Syntax : bgcolor:value
Default: 179,237,255,50

value: color
```
Specifies the color of the background. The background is the part that is displayed behind the actual bar. It always fills the entire bar.

**Notice: Setting is deprecated! Use the [https://github.com/dmorigin/se_mod_vis/wiki/Graphics#background](background) setting instead!**

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Bar