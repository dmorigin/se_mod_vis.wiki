1x1 Transparent LCD Small Grid

Inventory Overview

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/quick_example_1x1sg_inventory.jpg)

```
// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:0.8
$fontcolor:0,88,151

$bgcolor:0,0,0
$bordercolor:0,88,151
$iconcolor:219,224,16

// =============================
//
// Begin Display Config
//
// =============================
screen:0
font:$(font):$(fontsize):$(fontcolor)
bgcolor:$(bgcolor)

# === Header ===
graphic:icon
size:502,60:a
position:256,35:a
icon:VIS_Icon_BorderSimple
color:$(bordercolor)
thickness:4:a

graphic:text
size:496,52:a
position:256,35:a
alignment:center
text:Inventory

# === Inventory usage ===
graphic:curvedbar:capacity
size:470,400:a
position:256,286:a
check:inventory
icon:Textures\FactionLogo\Builders\BuilderIcon_1.dds
gradient:0.0:229,245,224
gradient:0.3:161.217.155
gradient:0.7:49,163,84

# === Short Text Information ===
graphic:text:capacity
size:256,80:a
position:256,473:a
alignment:center
check:inventory
text:%volumeratio%
visibility:>:0

graphic:text:capacity
size:256,80:a
position:256,473:a
alignment:center
check:inventory
text:Empty
color:163,5,15
visibility:==:0
```