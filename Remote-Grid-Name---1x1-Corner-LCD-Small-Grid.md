1x1 Corner LCD - Samll Grid

Remote Grid Name

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/quick_example_1x1sg_connectedto.jpg)

```
// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:2.6
$fontcolor:255,255,255
$fontheader:0,88,151

$bgcolor:0,0,0
$bordercolor:0,88,151
$iconcolor:219,224,16

$reference:Connector Back


// =============================
//
// Begin Display Config
//
// =============================
display:0
font:$(font):$(fontsize):$(fontcolor)
bgcolor:$(bgcolor)

# === Header ===
# Connected || Disconnected
graphic:text:connected
position:0.5,0.25:r
check:connector:$(reference)
alignment:center
text:Connected
visibility:==:1.0
color:10,235,30

graphic:text:connected
position:0.5,0.25:r
check:connector:$(reference)
alignment:center
text:Disconnected
visibility:==:0.0

# === Connected Grid Info ===
graphic:icon
size:0.98,0.48:r
position:0.5,0.75:r
icon:VIS_Icon_Border
color:$(bordercolor)
thickness:4:a

graphic:text:connected
size:0.95,0.45:r
position:0.5,0.75:r
checkremote:connector:$(reference)
alignment:center
text:%gridname%
```