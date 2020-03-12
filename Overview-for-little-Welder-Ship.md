This small example is based on a small ship which is intended for welding. It uses the DLC Cockpit for small grids. The whole thing looks like this.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_little_welder.jpg)

The start of the configuration is as usual. First the display is defined with, ```display:0```. The open cockpit has only one display. Since this ship is equipped with ion engines, there is a simple energy display.

```
graphic:bar:capacity
position:25,134:a
size:40,256:a
check:battery
gradient:0.0:67,162,202
gradient:0.3:168,221,181
gradient:0.6:224,243,219

graphic:icon
position:25,282:a
size:40,40:a
icon:IconEnergy
```
On the one hand, a simple progress bar is generated here. This uses the data collector [battery](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#batteries) and shows us the remaining available stored capacity. This is done by selecting the interface ```capacity```. A symbol is placed under the progress bar.

Next we want to know how much we load the batteries. This is also done with a progress bar.
```
graphic:bar:usage
position:70,134:a
size:40,256:a
check:battery
gradient:0.0:254,224,210
gradient:0.3:252,146,114
gradient:0.7:222,45,38
```
This also uses the data collector [battery](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#batteries). This time only with the interface ```usage```. Now we have our energy display ready. In this case nothing complex.

The next step is the inventory. Because we want to know what is still charged on our welding ship. This is done via a list.
```
graphic:list:items
position:304,171:a
size:408,262:a
check:inventory
setline::8
autoscroll:true:8
text:true:currentvalue
icon:true
```
Since the ship used is small, it is not necessary to give the data collector [inventory](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#inventory) additional filters. However, it is always a good idea to use additional filters if the number of inventories increases. But here I would rather have a look at the configuration of the list itself. First of all the display of the text is changed. With the line ```text:true:currentvalue``` we define that we want to display text and we just want to know how much material of an item is still available. We set this with the second parameter ```currentvalue```.

_**Notice:**_
The parameter ```currentvalue``` can only be used since version 0.41. Older versions must use the value ```minvalue``` here.

Next, the lines of the list are changed. Generally, the graphic ```list``` tries to determine the number of lines automatically. However, it is possible to specify this explicitly. This is done via the configuration ```setline::8```. The first parameter is left empty. The second parameter specifies that we want to have 8 lines. This is done so that the automatic scrolling can turn a whole page. Automatic scrolling is enabled by default. In this setting, however, the list is only moved up or down by one line at a time. But we want to scroll a whole page back and forth. Therefore we change this with the line ```autoscroll:true:8```. With the first parameter we activate automatic scrolling. The second parameter specifies the number of lines by which the entries should be moved. Here by 8 lines. So it seems that the list is always scrolled a whole page.

***
In the following the complete configuration.
```
display:0

graphic:bar:capacity
position:25,134:a
size:40,256:a
check:battery
gradient:0.0:67,162,202
gradient:0.3:168,221,181
gradient:0.6:224,243,219

graphic:icon
position:25,282:a
size:40,40:a
icon:IconEnergy

graphic:bar:usage
position:70,134:a
size:40,256:a
check:battery
gradient:0.0:254,224,210
gradient:0.3:252,146,114
gradient:0.7:222,45,38

# <==== Inventory ====>
graphic:text
position:304,15:a
size:408,30:a
alignment:center
text:Inventory

graphic:icon
position:304,37:a
size:408,4:a
icon:SquareSimple

graphic:list:items
position:304,171:a
size:408,262:a
check:inventory
setline::8
autoscroll:true:8
text:true:currentvalue
icon:true
```