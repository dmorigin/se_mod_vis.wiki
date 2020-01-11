[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Graphics

A graphic is a representative of information. No matter which information you want to display, you have to select a graphic. For example, if you want to display the content of an inventory, you can choose the graphic "list". Then the content of the inventory is displayed in form of a list. This is not only valid for information. No matter what you want to display on a screen, a graphic will be used. It is not mandatory that a graphic also visualizes information.

## Positioning and Size

A word about positioning and size specifications. There are two possible ways to specify both. One is absolute and the other is relative.

An absolute specification gives the value in pixels. We remember the descriptions of the [screens](https://github.com/dmorigin/se_mod_vis/wiki/Displays). A screen is represented in SE as a texture. In the end, a texture is nothing more than an image. Like a JPG, for example. It has a size in pixels. Common sizes are e.g. 256x256 or 512x512. How big the texture is at the end depends on the block. The position and size is given as a vector with 2 axes: X and Y axis. The coordinate 0,0 is the upper left corner. For a texture with a size of 512x512 the coordinate 512,512 is the lower right corner.

A relative value is a value between 0.0 and 1.0. The final value will only be calculated when it is clear on which screen the whole is displayed. The value is finally multiplied by the size of the screen. Otherwise, it follows the same rules as an absolute specification.

### Anchor point

No matter if an absolute or relative specification. The position always describes the center of a graphic. That means the upper left corner corresponds to the value: topleft=position-(size/2). The lower right corner: btmright=position+(size/2). So if you position a graphic, please note the defined anchor point. This applies to all graphics.

## Available graphics

* [Text](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Text)
* [Icon](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Icon)
* [Bar](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Bar)
* [Slider](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Slider)
* [List](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-List)
* [Battery](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Battery)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Graphics