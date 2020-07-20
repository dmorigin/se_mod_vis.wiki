1x1 Control Seat Large Grid

Ship Overview for Control Seat

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_overview_scontrolseat.jpg)

```
// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:0.8
$fontcolor:179,237,255

$textcolor:0,88,151
$bgcolor:0,88,151
$barbgicon:SquareSimple
$barbgcolor:179,237,255,50

$border:Simple
$bordercolor:0,88,151
$bordersize:0.07
$bordersizetype:r

$container:[FSP-501] Cargo Container
$containergrp:true

$lifesystem:[FSP-501] H2O Systems
$lifesystemgrp:true


// =============================
//
// Begin Display Config
//
// =============================

# <=== Main Display ===>
# 512x307
screen:0
font:$(font):$(fontsize):$(fontcolor)
alignment:left
bgcolor:$(bgcolor)
refresh:1.05

graphic:icon
position:27,90:a
size:50,170:a
icon:DecorativeBracketLeft

graphic:icon
position:485,90:a
size:50,170:a
icon:DecorativeBracketRight

graphic:bar:speed
position:256,65:a
size:25,380:a
check:shipcontroller
dcrefresh:1.0
style:simple:90
background:$(barbgcolor):$(barbgicon)
gradient:0.0:237,248,177
gradient:0.9:44,127,184

graphic:text:speed
position:256,65:a
font::0.9:0,30,10
alignment:c
check:shipcontroller
dcrefresh:1.0
text:Speed %currentspeed%

graphic:bar:usage
position:256,115:a
size:25,380:a
check:powerproducer
style:simple:90
background:$(barbgcolor):$(barbgicon)
gradient:0.0:288,237,160
gradient:0.8:240,59,32

graphic:text:usage
position:256,115:a
font::0.9:0,30,10
alignment:c
check:powerproducer
text: Usage %currentoutput%

# Energy and thrust
graphic:icon
position:60,210:a
size:20,20:a
icon:IconHydrogen
color:0,20,218

graphic:bar:capacity
position:138,210:a
size:20,136:a
check:hydrogen
style:simple:90
background:$(barbgcolor):$(barbgicon)
color:0,20,218

graphic:icon:capacity
position:220,210:a
size:20,20:a
icon:Danger
check:hydrogen
visibility:<=:0.2

graphic:icon
position:60,235:a
size:20,20:a
icon:MyObjectBuilder_Ingot/Uranium
color:240,240,10

graphic:bar:fuel
position:138,235:a
size:20,136:a
check:reactor
style:simple:90
background:$(barbgcolor):$(barbgicon)
color:240,240,10

graphic:icon:fuel
position:220,235:a
size:20,20:a
icon:Danger
check:reactor
visibility:<=:0.1

graphic:icon:off
position:240,235:a
size:20,20:a
icon:Cross
check:reactor
visibility:>=:0.95

# Life System
graphic:icon
position:452,210:a
size:20,20:a
icon:IconOxygen
color:0,242,40

graphic:bar:capacity
position:374,210:a
size:20,136:a
check:oxygen
style:simple:-90
background:$(barbgcolor):$(barbgicon)
color:0,242,40

graphic:icon:capacity
position:292,210:a
size:20,20:a
icon:Danger
check:oxygen
visibility:<=:0.2

graphic:icon
position:452,235:a
size:20,20:a
icon:MyObjectBuilder_Ore/Ice
color:40,75,255

graphic:bar:capacity
position:374,235:a
size:20,136:a
check:inventory:$(lifesystem):$(lifesystemgrp):ice
style:simple:-90
background:$(barbgcolor):$(barbgicon)
color:40,75,255

graphic:icon:capacity
position:292,235:a
size:20,20:a
icon:Danger
check:inventory:$(lifesystem):$(lifesystemgrp):ice
visibility:<=:0.15

# <=== Left Front Display ===>
# 256x170
screen:1
font:$(font):$(fontsize):$(fontcolor)
alignment:left
bgcolor:$(bgcolor)

graphic:text
position:128,10:a
size:256,20:a
alignment:center
text:Inventory

graphic:icon
position:128,22:a
size:256,4:a
icon:SquareSimple

graphic:list:items
position:116,97:a
size:224,138:a
setline:4:9
autoscroll:true:9
text:true:currentvalue
check:inventory:$(container):$(containergrp)

graphic:bar:capacity
position:242,97:a
size:20,138:a
check:inventory:$(container):$(containergrp)
style:tiles::20:2.0:a
border:Simple:2::a:179,237,255

# <=== Left Rear Display ===>

# <=== Right Front Display ===>
# 256x170
screen:2
font:$(font):$(fontsize):$(fontcolor)
alignment:left
bgcolor:$(bgcolor)

graphic:bar:usage
position:20,85:a
size:32,162:a
check:battery
background:$(barbgcolor):$(barbgicon)

graphic:battery
position:150,85:a
size:216,162:a
check:battery
```