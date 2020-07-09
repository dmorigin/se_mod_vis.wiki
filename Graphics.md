[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Graphics

A graphic is a representative of an information. No matter which information you want to display, you have to select a graphic. For example, if you want to display the content of an inventory, you can choose the graphic ```list```. Then the content of the inventory is displayed in form of a list. This is not only valid for information. No matter what you want to display on a screen, a graphic will be used. It is not mandatory that a graphic also visualizes information.

## Graphics and Data

All graphics have the ability to represent data. Therefore it is necessary to inform the graphic about its [data collector](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors). This is done via the setting ```check```. It is important to know that the collection of data and the presentation of the data is independent of each other. I.e. it is possible that a screen is updated, but no new data is available yet. In this case the old data is used for the updated presentation. 

There is a reason for this. It is possible that a graphic is animated. This is the case with lists, for example. In this case the animation should run relatively smoothly. For the performance of the game it is not good if the data is updated in a short interval. Therefore it is possible to set the intervals for both separately. Normally it is not necessary to update a screen more often than the data.

A small example
```
screen:0
refresh:2.0

graphic:list:items
check:inventory
dcrefresh:6.0
```
For the automatic scrolling of the list to work well, the interval for the display is set to 2 seconds. The update of the data is set to 6.0sec. To avoid a major impact on performance. The default value for updating the data is 5sec.

### The optional parameter

When defining your [content](https://github.com/dmorigin/se_mod_vis/wiki/Screens#define-a-new-screen) the syntax for the ```graphic``` setting was explained. There it was mentioned that this setting can have optional parameters. Usually every graphic has an optional parameter. This parameter indicates the type of access to the data. The way the data can be accessed depends on the [data collector](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors).

A small example
```
screen:0
graphic:list:items
check:inventory
```
In this example, the inventory is to be checked and displayed as a list. By the 2nd parameter of the setting ```graphic``` the value ```items``` was given. This means that not the inventories themselves should be listed here, but the access to the items in the inventories.

## Positioning and size

A word about positioning and size specifications. There are two possible ways to specify both. One is absolute and the other is relative.

An absolute specification gives the value in pixels. We remember the descriptions of the [screens](https://github.com/dmorigin/se_mod_vis/wiki/Screens). A screen is represented in SE as a texture. In the end, a texture is nothing more than an image. Like a JPG, for example. It has a size in pixels. Common sizes are e.g. 256x256 or 512x512. How big the texture is at the end depends on the block. The position and size is given as a vector with 2 axes: X and Y axis. The coordinate 0,0 is the upper left corner. For a texture with a size of 512x512 the coordinate 511,511 is the lower right corner.

A relative value is a value between 0.0 and 1.0. The final value will only be calculated when it is clear on which screen the whole is displayed. The value is finally multiplied by the size of the screen. Otherwise, it follows the same rules as an absolute specification.

### Anchor point

No matter if an absolute or relative specification. The position always describes the center of a graphic. That means the upper left corner corresponds to the value: topleft=position-(size/2). The lower right corner: btmright=position+(size/2). So if you position a graphic, please note the defined anchor point. This applies to all graphics.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_grahpic_anchor.jpg)

## Colors

The specification of the foreground color is somewhat special. Since all graphics always work with a gradient. Even if you specify only a single color. A single color is set to a threshold value. In order for a color to be used, the value specified as a search parameter must reach a certain threshold value. A color is valid until the value falls below the threshold value or reaches a higher threshold value.

A small example:
```
graphic:text
# Red
gradient:0.0:255,0,0
# Yellow
gradient:0.2:255,255,0
# Green
gradient:0.5:0,255,0
```
In the example 3 colors are defined. The color red is valid as long as the search value is >= 0.0 && < 0.2. If the search value exceeds the value of 0.2, the color yellow is selected. From a value of 0.5 it is then green.

The threshold value can also be negative. Some data collectors can also provide a negative value as an indicator. This does not change the handling of the threshold values.

## Basic settings

Each graphic comes with a set of basic setting. These are examined in more detail here. Any further setting options or modifications will be discussed later for each graphic.

### Position
```
Syntax: position:coord:type
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|coord|vec2|No|0.5,0.5|The specification where the graphic is to be displayed. The value is either an absolute or relative coordinate. If it is absolute, it is a pixel based coordinate. For a relative specification a value between 0.0 and 1.0.|
|type|enum(relative,r,absolute,a)|Yes|relative|Specifies the type of the position specification.|

***

### Size
```
Syntax: size:value:type
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|value|vec2|No|1.0,1.0|Defines the size of the graphic. The size forms the outer frame of a graphic. Any representations are made within this frame.|
|type|enum(relative,r,absolute,a)|Yes|relative|Specifies the type of the size specification.|

***

### Color
```
Syntax: color:value
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|value|color|No|255,255,255|Specifies the foreground color.|

The system only knows one color gradient. The setting here is a simplification for the color display. It can be used if you do not want to have a gradient, but only want to use a single color. It is important that this setting deletes an existing configuration for a gradient.

***

### Gradient
```
Syntax: gradient:threshold:color
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|threshold|float|No|0.0|Specifies the threshold value from which the color is valid.|
|color|color|No|255,255,255|The color which ist used for the threshold.|

All colors are determined by the gradient. The gradient stores several colors in a list that are linked to a threshold value. A color is valid until the value falls below the threshold value or is replaced by a higher threshold value.

***

### Background
```
Syntax: background:color:icon:rotation:thickness:type
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|color|color|No|0,0,0,0|Specifies the color for the background. If the alpha value is zero no background will be displayed.|
|icon|string|Yes|Empty|Set the name of an icon that you want to be used as background.|
|rotation|float|Yes|0.0|Set the rotation for the icon. Specified as degree.|
|thickness|float|Yes|0.0|Some icons allows you to set the thickness. This value can be set here.|
|type|enum(relative,r,absolute,a)|Yes|relative|Specifies the type of the thickness specification.|

If a graphic should have a background, this can be set here. It is possible to use symbols as background instead of a color. Which symbols are possible can be looked up here. It is important that a symbol also needs a color. If a symbol is set, but the alpha value of the color is 0, no background is shown.

***

### Border
```
Syntax: border:style:size:spacing:type:color
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|style|string|No|Empty|Selects the symbol for the frame to be used.|
|size|float|No|0.0|Specifies the size or thickness of the border. If the value is zero, no border is drawn.|
|spacing|float|Yes|0.0|Specifies the distance between the border and the content.|
|type|enum(relative,r,absolute,a)|Yes|relative|Specifies the type of the size and spacing specification.|

It is possible to define a border for a graphic. The border consists of a symbol. Which must always be defined. The list below shows which symbols can be used for the frame.

Possible borders
* **Simple**: A solid border. Use the color value to define the color.

***

### Set visibility
```
Syntax: visibility:operator:threshold:condition:operator:threshold
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|operator|enum(==,!=,<,>,<=,>=)|No|>=|Determines how the indicator should be compared with the threshold value. Alternative values are ```equal```,```unequal```,```less```,```greater```,```lessequal```,```greaterequal```|
|threshold|float|No|-1.0|Determines the threshold value.
|condition|enum(&&,\|\|)|Yes|None|Determines the relationship between the first and second condition. Alternative values are ```or```,```and```,|

With this setting you can define the condition from when a graphic should be displayed and when not. By default, all graphics with an indicator greater than or equal to -1.0 (NULL) are displayed. The setting is as follows:
```visibility:greaterequal:-1.0```

At this point, something has to be struck out. The operator returns "True" or "False" as the result. Whenever the operator returns "True", the entry is displayed. If the operator returns "False", the graphic is not displayed. The indicator (value between -1.0 and +1.0) is always checked against the threshold value. This means that the indicator is always on the left side of the operator and the threshold value on the right side. A few examples:
```
# Show entry if indicator is greater 0.2
visibility:greater:0.2

# Show entry if indicator is equal 0.0
visibility:equal:0.0

# Show entry if indicator is less 0.9
visibility:less:0.9
```

Starting with version 0.42 a second condition can be specified additionally. You can also specify the relationship between the two conditions. This allows a greater variation in the display. A few examples:
```
# Show entry if indicator is between 0.2 and 0.8
visibility:greater:0.2:and:less:0.8

# Show entry if indicator is outside 0.2 and 0.8
visibility:less:0.2:or:greater:0.8
```

**The second condition is always optional!**

***

### Interval for updating the data
```
Syntax: dcrefresh:value
```

|Parameter|Type|Default|Description|
|----------|----------|----------|----------|
|value|float|5.0|Defines the interval at which a data collector updates its data. The value is given in seconds.|

It is not necessary to define this setting in itself. However, it is possible that a graphic contains a small animation. This will shorten the update interval for the screen. In this case it may be useful to be able to set the interval for updating the data separately. It is generally not recommended to keep the interval too short. Depending on the type of data retrieval, this can have a significant negative effect on performance.

***

### Definition of data collection
```
Syntax: check:name:blockname:group:(optional values)+
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|name|string|No|Empty|Defines the name of the data collector.|
|blockname|string|Yes|Empty|Set the name of a single block or group which is to be used.|
|group|bool|Yes|false|Determines whether the value ```blockname``` is a group name or not. If the value is ```true```, ```blockname``` is interpreted as a group name.|

This setting determines which data collector the graphic should use for the collection of data. Which data collectors are available and more information can be found [here](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors). The value ```blockname``` defines which SE blocks should be used for the data collection. This value is optional or can be left empty. If no block name is specified, all suitable blocks are used for data collection.

The setting can contain further options. These are dependent on the respective data collector.

***

### Definition of data collection for connected grids
```
Syntax   : checkremote:name:connector:blockname:group:(optional values)+
Note     : Available at 0.40

name     : string
connector: string
blockname: string
group    : bool
```

|Parameter|Type|Optional|Default|Description|
|----------|----------|----------|----------|----------|
|name|string|No|Empty|Defines the name of the data collector.|
|connector|string|No|Empty|Specifies the name of the ship connector which is used as the reference.|
|blockname|string|Yes|Empty|Set the name of a single block or group which is to be used.|
|group|bool|Yes|false|Determines whether the value ```blockname``` is a group name or not. If the value is ```true```, ```blockname``` is interpreted as a group name.|

This setting works exactly the same as the ```check``` configuration. With one small difference. All other specifications refer to the grid which is connected via the ship connector. The parameter ```connector``` can be used to specify the name of the connector to be monitored. As soon as a grid connects to or disconnects from this connector, the data collector is rebuilt to adapt to the changes. In this way, blocks in another grid can be monitored specifically.
This can be useful, for example, if you dock a spaceship at your home base at a connector and want to display e.g. the amount of fuel directly at the dock. Normally you would either have to attach a screen to the outside of the spaceship or go inside the spaceship.

***

## Available graphics

* [Test](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Test)
* [Text](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Text)
* [Icon](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Icon)
* [Bar](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Bar)
* [Slider](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Slider)
* [List](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-List)
* [Battery](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Battery)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Graphics