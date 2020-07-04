***

**Note:**
With version 0.5 variables can be used in the configuration. More about variables can be found [here](https://github.com/dmorigin/se_mod_vis/wiki/Configuration-and-syntax#variables). I have adapted the complete list below accordingly.

***

In the following I would like to show a possibility how to e.g. create an overview of the life support. First of all you have to think about what you need for it. On the one hand you need ice. So we should have a display for ice. The next step is the supply of available oxygen. Next, an overview of the status of the individual fans that supply fresh air to the respective rooms is helpful. All this we now want to put into a display. Which looks something like this:

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_lifesystem.jpg)

### Step 1
We use a transparent LCD panel here. I have already created a small template for this:
```Default_Transparent```. All further settings therefore depend on this template. Let's start with the headline:
```
graphic:text
position:0.5,0.04:r
size:1.0,0.08:r
alignment:c
text:Life System
```
We place the title at the top, in the middle. The position is set to 0.5 on the X axis. Which corresponds exactly to the center on this axis. The alignment of the title is set to ```c``` or also ```center```. Thus our title is nicely centered.

### Step 2
Step two is to display the available oxygen. To do this, we monitor the oxygen tanks. The display itself is done by a progress indicator which we align vertically.
```
# Oxygen capacity
graphic:bar:capacity
position:0.1,0.5:r
size:0.1,0.7:r
check:oxygen
style:tiles::20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:IconOxygen
color:0,88,151
```
First the progress bar is created. As interface we choose ```capacity```. Since we want to have the current fill level. We have to check the oxygen tanks. Therefore we choose here for the configuration ```check``` the value ```oxygen```. Further specifications are not necessary. The next step is to determine only the appearance of the graphic. Next we position under the progress bar still another symbol, so that we also know what is to be indicated here. The symbol ```IconOxygen``` is part of the available symbols that come with SE.

### Step 3
Next comes the display for the available amount of ice. I only want to have the amount of ice that is in the generators. Therefore the selection is made here.
```
# Ice capacity
graphic:bar:capacity
position:0.25,0.5:r
size:0.1,0.7:r
check:inventory:[FSP-301] H2O Systems:true:ice
style:tiles::20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.25,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Ore/Ice
color:0,88,151
```
A progress bar is also used to display the results. Ice is treated in SE as an item that is in an inventory. Therefore generators have an inventory. They pull the ice from a container and push it into their own inventory. From where it is then processed. Therefore we use ```inventory``` as a data collector. In the example, all components related to this are grouped together in the ```[FSP-301] H2O Systems```. Additionally we set the filter ```ice```. This ensures that all inventories that do not contain ice are sorted out.

Last but not least there is a symbol below the progress bar. In this case there is no explicit symbol with a name like in step two. We have to specify the symbol for ice directly. Therefore, here is the specification ```MyObjectBuilder_Ore/Ice```. In my used savegame, all symbols are accessible for the available items. It may be that this does not work for you. In this case you would have to replace it with e.g. a text.

### Step 4
Next, I would like to have a small display about the generators and the amount of ice in numbers. And this looks like this.
```
# Some text informations
graphic:text:on
position:0.99,0.21:r
font::0.8:0,88,151
check:inventory:[FSP-301] H2O Systems:true:ice
alignment:right
text:%blockcount%
text:%on%
text:%currentitems%

graphic:text
position:0.5,0.21:r
font::0.8:0,88,151
alignment:left
text:Generators
text:Online
text:Ice Amount
```
For a text display we have to use the graphic ```text```. This has a little special feature. Because it supports variables. A variable is bracketed with the percentage sign '%'. Which variables are available depends on the data collector you have chosen. Here the display is shown in three lines, with a fixed font size. This means that we do not use the ```size``` configuration here. At this point I would like to draw your attention to the alignment of the text. In the first line the variable ```%blockcount%``` is used. This is a general variable and therefore always available. It stores how many blocks are found. I use the inventory as filter like in step three. This has no effect on performance. Because data collectors of the same type and the same setting are not created multiple times. The second variable is ```%on%```. It stores how many generators are currently online. And finally the third variable. In ```%currentitems%``` it stores how many items are in the inventories. Therefore the ```ice``` is important for the configuration. Because it not only acts as a filter for the available inventories, but also sets a filter for the items you want to monitor.

### Step 5
The last step is about the fans. I'd like a readout on the status of the fans. Because they tell you whether a room can be ventilated or not. And if so, what is the status of the ventilation. The display here is in percent.

```
# Airvent status
graphic:text
...

graphic:icon:
...

graphic:list:oxygenlevel
position:0.67,0.675:r
size:0.66,0.58:r
check:airvent
text:true:minvalue
setline:2:12
autoscroll:true:12
gradient:0.0:255,0,0
gradient:0.2:255,150,0
gradient:0.4:255,255,0
gradient:0.7:0,255,0
```
Only the last of the three graphics is considered here. Since the other two are only simple static elements. For the display we use a list here. This makes things easier for us than placing each fan separately. As interface we take ```oxygenlevel```. Because we want the current status about the atmosphere in the rooms. For fans there is a separate data collector ```airvent```. We want to check this. And we want them all. Therefore no further selection. It is enough if we have a pure text display. However with a small addition. Normally always the current status and the maximum value is displayed. But this makes no sense here. It is enough if we only see the current value. Because the maximum value is always 100%. Therefore, there is the addition ```minvalue``` here (See note!).

The number of lines which are visible at the same time is set to 12 and the distance between the lines to 2. You can also omit this specification. But I decided to do so, because then you can also set the scrolling to 12 lines.

***
**Note:**
The specification _minvalue_ is misleading and will be replaced by _currentvalue_ in the future.
***

### The full configuration

The following is the complete configuration from the custom data block of my transparent screen. This screen is located on one of my ships, the DMO Vega FSP-301, and I have made it my own to name the groups accordingly. Therefore all group names start with ```[FSP-301]```.

```
$lifesystem:[FSP-301] H2O Systems

screen:0
font:debug:0.8:0,88,151
bgcolor:0,0,0

graphic:text
position:0.5,0.04:r
size:1.0,0.08:r
alignment:c
text:Life System

# Oxygen capacity
graphic:bar:capacity
position:0.1,0.5:r
size:0.1,0.7:r
check:oxygen
style:tiles::20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:IconOxygen
color:0,88,151

# Ice capacity
graphic:bar:capacity
position:0.25,0.5:r
size:0.1,0.7:r
check:inventory:$(lifesystem):true:ice
style:tiles::20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.25,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Ore/Ice
color:0,88,151

# Some text informations
graphic:text:on
position:0.99,0.21:r
font::0.8:0,88,151
check:inventory:$(lifesystem):true:ice
alignment:right
text:%blockcount%
text:%on%
text:%currentitems%

graphic:text
position:0.5,0.21:r
font::0.8:0,88,151
alignment:left
text:Generators
text:Online
text:Ice Amount

# Airvent status
graphic:text
position:0.99,0.34:r
font::0.8:0,88,151
alignment:right
text:AirVent Status

graphic:icon:
position:0.67,0.37:r
size:0.66,0.01:r
icon:SquareSimple
color:0,88,151

graphic:list:oxygenlevel
position:0.67,0.675:r
size:0.66,0.58:r
check:airvent
text:true:minvalue
setline:2:12
autoscroll:true:12
gradient:0.0:255,0,0
gradient:0.2:255,150,0
gradient:0.4:255,255,0
gradient:0.7:0,255,0
```