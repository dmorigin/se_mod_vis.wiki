This example is mainly about the connection of two lcd panels into one large one. In general it is possible to connect as many lcd panels as you want. But it should not be exaggerated too much. In this example only the content of a cargo container is displayed. There are mainly only two graphics. A list and a progress bar.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_displaygroup.jpg)

```
graphic:bar:capacity
position:20,552:a
size:30,904:a
check:inventory:$(container):$(isgroup)
bgcolor:$(barbackgroundcolor)
border:3:a:$(bordercolor)
style:tiles::40:4:a
gradient:0.0:0,235,0
gradient:0.4:0,235,0
gradient:0.7:235,235,0
gradient:0.9:235,0,0
```
The progress bar is relatively simple to set up. I decided to use a display with single blocks. Also the background is not black.

```
graphic:list:items
position:276,552:a
size:472,904:a
dcrefresh:6.0
check:inventory:$(container):$(isgroup)
setline:11:24
icon:true
bar:false:simple:10.0:a:$(barbackgroundcolor)
autoscroll:true:5
gradient:0.0:195,0,0
gradient:0.1:195,100,0
gradient:0.2:195,195,0
gradient:0.5:0,195,0
```
The structure of the list is shown here. The list contains every item in the selected cargo container. The symbols of the respective object are displayed as well as a progress bar that represents a graphical representation of the quantity. With the help of the color gradient the color of the font is also adjusted according to the filling quantity.

However, I do not want to go into detail here about creating [lists](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-List) and [progress bars](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Bar). The main point here is to span the list over 2 LCD panels. The panels are arranged vertically. Without going too much into the details. It is possible to create groups. This is very simple: ```screen:0:$(displaygroup):0,0```. That was it already. Usually you always find only the line ```display:0```. Since most displays are done on a single LCD panel. But not in this case. To form a group correctly, the second parameter is the name of the group. The third parameter then indicates the position of the LCD panel within the group. This is a 2D coordinate with integers. The coordinate is 0.0 in the upper left corner and n,m in the lower right corner. So the group is spanned from top left to bottom right. There is only one special feature. The configuration of the content, which should be displayed on all LCD panels, is done in the LCD panel with the coordinate 0,0. All other LCD Panels get only one line: ```screen:0:$(displaygroup):0,1```. Whereby the third parameter must be adjusted according to the position. In this example, the second LCD panel is located below the first. If it would sit to the right, the coordinate would be 1,0 instead of 0,1.

A brief word about the positions of the individual graphics. The coordinates for the positions are also stretched over the entire group. In the example here we have a range of 512x1024 pixels for an absolute specification. Because the area of the single LCD panel has a size of 512x512 pixels. With relative coordinates it remains that the range is between 0,0 and 1,1.

***

Finally, as always, the complete configuration of the main screen. Copy the content and paste it into the ```Custom Data``` field of the respective display. Afterwards adjust the colors according to your wishes. In this case a transparent LCD panel is used. If you use a different one you can change the template.

```
// ********************************************
// Variables
// Use this section to configure this display
// ********************************************
$displaygroup:Cargo Container
$font:DEBUG
$fontsize:0.8
$title:Inventar List
$container:Container Hangar
$isgroup:false

# colors
$bgcolor:0,0,0
$titlecolor:0,88,151
$textcolor:0,88,151
$bordercolor:0,88,151
$barbackgroundcolor:10,10,10

// ********************************************
// Display Settings
// ********************************************

screen:0:$(displaygroup):0,0
font:$(font):$(fontsize):$(textcolor)
bgcolor:$(bgcolor)
refresh:4.1

graphic:icon
position:20,37:a
size:40,40:a
icon:AH_BoreSight
rotation:180
color:$(bordercolor)

graphic:text
position:40,40:a
size:472,40:a
text:$(title)
color:$(titlecolor)

graphic:icon
position:256,65:a
size:512,6:a
color:$(bordercolor)
icon:SquareSimple

graphic:bar:capacity
position:20,552:a
size:30,904:a
check:inventory:$(container):$(isgroup)
bgcolor:$(barbackgroundcolor)
border:3:a:$(bordercolor)
style:tiles::40:4:a
gradient:0.0:0,235,0
gradient:0.4:0,235,0
gradient:0.7:235,235,0
gradient:0.9:235,0,0

graphic:list:items
position:276,552:a
size:472,904:a
dcrefresh:6.0
check:inventory:$(container):$(isgroup)
setline:11:24
icon:true
bar:false:simple:10.0:a:$(barbackgroundcolor)
autoscroll:true:5
gradient:0.0:195,0,0
gradient:0.1:195,100,0
gradient:0.2:195,195,0
gradient:0.5:0,195,0
```

***

Last but not least the setting of the second lcd panel.

```
// ********************************************
// Variables
// Use this section to configure this display
// ********************************************
$displaygroup:Cargo Container


// ********************************************
// Display Settings
// ********************************************
screen:0:$(displaygroup):0,1
```