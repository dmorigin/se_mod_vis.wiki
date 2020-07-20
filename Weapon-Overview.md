1x1 LCD-Panel Large Grid

Weapon Overview

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_overview_weapons.jpg)

```
// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:0.8
$fontcolor:255,100,0,50

$textcolor:0,88,151
$bgcolor:0,0,0

$border:Simple
$bordercolor:255,100,0,50
$bordersize:8
$bordersizetype:a

$blocks:[FSP-501] Weapons
$isgroup:true

// =============================
//
// Begin Display Config
//
// =============================
screen:0
font:$(font):$(fontsize):$(fontcolor)
alignment:left
bgcolor:$(bgcolor)

# <=== AMMO Informations ===>
graphic:text
position:5,25:a
size:512,40:a
text:Weapon State
alignment:l

graphic:text:on
position:507,25:a
size:512,40:a
text:Online %on%/%blockcount%
alignment:r
check:onoff:$(blocks):$(isgroup)

#graphic:icon
#position:211,153:a
#size:412,206:a
#icon:SquareHollow

graphic:list:items
position:211,153:a
#size:376,184:a
size:412,206:a
check:inventory:$(blocks):$(isgroup):ammo:100
setline::4
bar::simple:0.6:r
icon:true
border:$(border):$(bordersize):$(bordersize):$(bordersizetype):$(bordercolor)
visibility:>=:0
gradient:0.0:255,0,0
gradient:0.2:255,255,0
gradient:0.7:0,255,0

graphic:bar:capacity
position:464,153:a
size:84,206:a
check:inventory:$(blocks):$(isgroup):ammo:100
border:$(border):$(bordersize):$(bordersize):$(bordersizetype):$(bordercolor)
gradient:0.0:255,0,0
gradient:0.2:255,255,0
gradient:0.7:0,255,0


# <=== General Inv. Inforamations ===>
graphic:text
position:5,286:a
size:512,40:a
text:Inventory

graphic:list:items
position:256,421:a
size:502,220:a
check:inventory:::ammo:200:handtool:2:component:400
setline::7
autoscroll:true:7
icon:true
```