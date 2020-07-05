[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Display

A screen is considered a virtual screen. All graphics are displayed on this virtual screen, but not on the actual screen. This allows us to combine several screens into a group. This allows all graphics to be extended over all screens in the group. Therefore we always speak of a virtual screen and a physical screen.

## Displays in SE

Screens are implemented as a texture. A screen that you see in the game is a graphic model on which a texture is placed in one place, which contains the content you have defined. A block can also have several screens. For the administration such a block contains a SurfaceProvider. The individual screens can be obtained from the SurfaceProvider. The individual screens are addressed via an index. The first screen has the index 0 (NULL). Every other screen has an index > 0.

## Grouping LCD panels

It is possible to combine several LCD panels into one large screen. For this to work it is necessary to observe one condition. All individual screens must be identical. In general it is possible to mix screens. However, this can lead to unpredictable effects. In general it is important that the grouped lcd panels have the same display area. If two different blocks have identical settings for the screen, they may well function together as one large screen.

The screens can be grouped by assigning them to a group. A group consists only of a name. The first LCD panel that the system sees and contains a group also creates the group. All other LCD panels with the same group name are then added to this group.

The last thing you need to do is to tell the system where each LCD panel is located within the group. This is done by specifying a vector (x,y). The coordinate 0,0 is the upper left corner. The group is then expanded in the direction of the lower right corner.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_screen_coords.jpg)

A few small examples
```
# Display group with 2 panels

# First block
screen:0:TwoLCDs:0,0

# Second block
screen:0:TwoLCDs:1,0
```
In this screen, two screens are arranged next to each other. The second one is right next to the first one.

```
# Display group with 4 panels

#First block
screen:0:FourLCDs:0,0

# Second block
screen:0:FourLCDs:0,1

# Thrid block
screen:0:FourLCDs:1,0

# Fourth block
screen:0:FourLCDs:1,1
```
Here 4 screens are combined to a group. The screens are arranged in two rows with two screens next to each other.

## Define a new screen
```
Syntax: screen:index:group:position
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|index|int|No|0|The index of the screen you want to use. Screens are organized in an array. The first element in an array is addressed with the value 0 (Zero).|
|group|string|Yes|Empty|If you want to group two or more screens, then you need to set an individual name for the group.|
|position|vec2|Yes|0,0|Specify the relative position of your screen inside your group. Only integers are allowed for the x,y axis.|

This setting is used to prepare a screen for displaying graphics. Any graphics can only be configured below this setting. This setting therefore creates a new block in the hierarchy. As ```index``` you have to enter the number of the screen you want to use. The default value is 0, because every block containing a SurfaceProvider always contains at least one screen. The other two parameters are optional and only necessary if you want to group multiple screens.

If you want to group screens you have to enter the name of the group for ```group```. The relative position of the screen within the group is specified with ```position```. **_Please use only integers here!_**

***
## Settings

After you has defined a new screen, you need to start to define the content of your screen. All of the following settings are only valid after the setting ```screen```!

### Refresh interval
```
Syntax : refresh:time
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|time|float|5.0|Set the interval to refresh the screen in seconds.|

To update the displays on a screen, all screens are updated at regular intervals. This interval can be set here. The shorter the interval, the smoother the animations will run. However, this also increases the effect on performance. It is not recommended to set an interval of less than 1sec.

***

### Background color
```
Syntax : bgcolor:color
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|color|color|0,88,151|Specify the background color of the screen.

This is the color of the background, which is used for the entire screen. An alpha value can also be specified here. This will be ignored. For transparent LCD's the color black (0, 0, 0) is used for a transparent background. Any other color will produce an opaque background.

***

### Font
```
Syntax : font:name:size:color
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|name|string|DEBUG|The name of the font.|
|size|float|0.8|The size of the font. The size isn't pixel based.|
|color|color|179, 237, 255|The color of the font.|

This setting can be used to define the properties of the font to be used for all graphics. If a graphic does not set its own font settings, these settings are used.

***

### Font alignment
```
Syntax : alignment:value
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|value|enum(center,c,left,l,right,r)|left|Specifies the alignment of the font.|

This is important when positioning the font. If the alignment is centered, the font is displayed in the middle of the specified position. If the alignment is left, the position is the beginning of the text. If it is right-aligned, the position is at the end of the text.

### Start new graphic
```
Syntax: graphic:type:(parameters)+
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|type|string|Empty|The name of the graphic that you want to use.|

With this setting a new graphic is started. Which graphics are available can you see [here](https://github.com/dmorigin/se_mod_vis/wiki/Graphics). A new block in the hierarchy is also created here at the same time. Since a graphic can contain various other settings.

Further parameters can be assigned to the setting. However, these are dependent on the graphic used.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Display