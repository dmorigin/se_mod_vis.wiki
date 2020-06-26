Industrial Cockpit - Small Grid

Ship Overview + Console

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/quick_example_1x1sg_induscockpit.jpg)


***
Configuration for the cockpit. Below there is a little modification of the system settings, to reroute the console output.
***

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
$bordercolor:0,88,151

$inventory:[DS-02] Storage
$inventorygrp:true

// =============================
//
// Begin Display Config
//
// =============================

# <=== DISPLAY: Top Left ===>
# Display used for console output

# <=== DISPLAY: Top Middle ===>
display:1
font:$(font):$(fontsize):$(fontcolor)
bgcolor:$(bgcolor)

graphic:text
position:128,10:a
size:256,18:a
alignment:c
text:Inventar List

graphic:icon
position:128,18:a
size:256,4:a
icon:SquareSimple
color:$(bordercolor)

graphic:list:items
position:128,95:a
size:256,150:a
text:true:currentvalue
check:inventory:[DS-02] Storage:true
icon:true

# <=== DISPLAY: Top Right ===>
display:2
font:$(font):$(fontsize):$(fontcolor)
bgcolor:$(bgcolor)

graphic:curvedbar:capacity
position:85,85:a
size:160,160:a
check:inventory:$(inventory):$(inventorygrp)
gradient:0.0:35,139,69
gradient:0.3:102,194,164
gradient:0.7:178,226,226
gradient:0.9:237,248,251

graphic:text
position:85,85:a
font::0.8
alignment:c
text:Storage

graphic:bar:capacity
position:236,70:a
size:30,130:a
check:hydrogen
style:segments
gradient:0.0:241,238,246
gradient:0.3:166,189,219
gradient:0.7:43,140,190

graphic:icon
position:236,150:a
size:30,30:a
icon:IconHydrogen

graphic:icon:stockpile
position:236,70:a
size:35,45:a
check:hydrogen
visibility:>:0
icon:Danger

graphic:bar:capacity
position:201,70:a
size:30,130:a
check:battery
style:segments
gradient:0.0:255,237,160
gradient:0.3:254,178,76
gradient:0.7:240,59,32

graphic:icon
position:201,150:a
size:30,30:a
icon:IconEnergy
color:240,59,32

# <=== DISPLAY: Bottom ===>
display:3
refresh:1.05
font:$(font):$(fontsize):$(fontcolor)
bgcolor:$(bgcolor)

graphic:icon
position:21,64:a
size:32,128:a
icon:DecorativeBracketLeft

graphic:icon
position:235,64:a
size:32,128:a
icon:DecorativeBracketRight

graphic:bar:speed
position:128,32:a
size:16,172:a
check:shipcontroller
dcrefresh:1.0
style:simple:90

graphic:text:speed
position:128,48:a
size:172,16:a
check:shipcontroller
dcrefresh:1.0
alignment:c
text:%currentspeed%

graphic:bar:mass
position:128,80:a
size:16,172:a
check:shipcontroller
dcrefresh:1.0
style:simple:90

graphic:text:mass
position:128,96:a
size:172,16:a
check:shipcontroller
dcrefresh:1.0
alignment:c
text:Mass %totalmass%
```

***
Put this line into the ```Custom Data``` field of your PB the executes the VIS.
***

```
console:Industrial Cockpit:0
```
