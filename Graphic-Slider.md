[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Slider

This graphic is a variation of a bar. Only that the value of the indicator is not given by the length of the bar, but by a slider that moves along the bar.

**This graphic allows all data collectors.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_slider.jpg)

## Configuration

The graphic slider contains the following additional configuration options in addition to the standard configurations.

### Appearance of the slider
```
Syntax: setslider:orientation:width:color

orientation: (top|t)|(left|l)|(bottom|b)(right|r)
width : float
color : color
```
Defines the appearance of the slider. The slider is the part that runs along the bar and thus indicates the value of the indicator. The first parameter "orientation" is the orientation of the slider. If the slider is positioned to the left or right of the bar, the display of the bar is vertical. Otherwise, the bar is horizontal. The second parameter "width" defines the thickness of the slider. The value is relative to the length of the bar. Finally, the color is defined.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Slider