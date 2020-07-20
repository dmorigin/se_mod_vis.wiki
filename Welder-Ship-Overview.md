1x1 Open Seat - Small Grid

Welder Ship Overview

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_little_welder.jpg)

```
// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:0.8
$fontcolor:179,237,255

$bgcolor:0,88,151
$barbgicon:SquareSimple
$barbgcolor:179,237,255,50

// =============================
//
// Begin Display Config
//
// =============================
screen:0
font:$(font):$(fontsize):$(fontcolor)
alignment:left
bgcolor:$(bgcolor)

graphic:bar:capacity
position:25,134:a
size:40,256:a
check:battery
background:$(barbgcolor):$(barbgicon)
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
background:$(barbgcolor):$(barbgicon)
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
text:true:minvalue
icon:true
```