1x1 Block - Samll Grid

Single Hydrogen Tank Overview

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/quick_example_1x1sg_hydrogen.jpg)

```
// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:0.8
$fontcolor:255,255,255
$fontheader:0,88,151

$bgcolor:0,0,0
$bordercolor:0,88,151
$iconcolor:219,224,16

$blockname:Small Hydrogen Tank
$isgroup:false


// =============================
//
// Begin Display Config
//
// =============================
display:0
font:$(font):$(fontsize):$(fontcolor)
bgcolor:$(bgcolor)

# === Header ===
graphic:icon
size:502,60:a
position:256,35:a
icon:VIS_Icon_Border
color:$(bordercolor)
thickness:4:a

graphic:text
size:496,52:a
position:256,35:a
alignment:center
check:hydrogen:$(blockname):$(isgroup)
text:%blockname%
color:$(fontheader)

# === Energy usage ===
graphic:curvedbar:capacity
size:470,400:a
position:256,286:a
check:hydrogen:$(blockname):$(isgroup)
gradient:0.0:240,59,32
gradient:0.6:254,178,76
gradient:0.9:255,227,130

graphic:text:capacity
position:256,286:a
font::1.8
alignment:center
check:hydrogen:$(blockname):$(isgroup)
text:%fillratio%
gradient:0.0:240,59,32
gradient:0.6:254,178,76
gradient:0.9:255,227,130

# === Is Stockpile ===
graphic:icon:stockpile
size:40,40:a
position:80,483:a
icon:Circle
check:hydrogen:$(blockname):$(isgroup)
gradient:0.0:0,255,0
gradient:1.0:255,0,0

graphic:text:stockpile
size:440,50:a
position:113,483:a
text:Stockpile Inactive
check:hydrogen:$(blockname):$(isgroup)
visibility:==:0.0

graphic:text:stockpile
size:440,50:a
position:113,483:a
text:Stockpile Active
check:hydrogen:$(blockname):$(isgroup)
visibility:==:1.0
```