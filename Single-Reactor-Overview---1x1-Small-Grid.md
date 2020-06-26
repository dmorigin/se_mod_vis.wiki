1x1 Block - Samll Grid

Single Reactor Overview

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/quick_example_1x1sg_reactor.jpg)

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

$blockname:Small Reactor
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
check:reactor:$(blockname):$(isgroup)
text:%blockname%
color:$(fontheader)

# === Energy usage ===
graphic:curvedbar:usage
size:470,400:a
position:256,286:a
check:reactor:$(blockname):$(isgroup)
gradient:0.0:255,227,130
gradient:0.6:254,178,76
gradient:0.9:240,59,32

graphic:text:usage
position:256,286:a
font::1.8
alignment:center
check:reactor:$(blockname):$(isgroup)
text:%usage%
gradient:0.0:255,227,130
gradient:0.6:254,178,76
gradient:0.9:240,59,32

# === Energy usage ===
graphic:icon
size:50,50:a
position:29,483:a
icon:MyObjectBuilder_Ingot/Uranium
color:$(iconcolor)

graphic:bar:fuel
size:50,440:a
position:283,483:a
style:tiles:90:10:6:a
border:4:a:$(bordercolor)
bgcolor:$(bgcolor)
check:reactor:$(blockname):$(isgroup)
gradient:0.0:217,95,14
gradient:0.4:244,186,79
gradient:0.7:245,237,168
```