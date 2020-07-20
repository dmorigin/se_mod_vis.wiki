1x1 LCD Panel - Large Grid

Jump Drive Overview

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_jumpdrives.jpg)

```
// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:0.8
$fontcolor:255,255,255

$textcolor:0,88,151
$bgcolor:0,0,0

$border:Simple
$bordercolor:0,88,151
$bordersize:0.07
$bordersizetype:r


// =============================
//
// Begin Display Config
//
// =============================
screen:0
font:$(font):$(fontsize):$(fontcolor)
alignment:left
bgcolor:$(bgcolor)

graphic:text
position:0.5,0.04:r
size:1.0,0.08:r
alignment:c
text:Jump Drives

# Jump Drives capacity
graphic:bar:capacity
position:0.1,0.5:r
size:0.1,0.7:r
check:jumpdrive
style:tiles::20:$(bordersize):$(bordersizetype)
border:$(border):$(bordersize):$(bordersize):$(bordersizetype):$(bordercolor)
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Component/GravityGenerator
color:0,88,151

# Some text informations
graphic:text
position:0.99,0.21:r
color:$(textcolor)
check:jumpdrive
alignment:right
text:%on%/%blockcount%
text:%capacityratio%
text:

graphic:text:ready
position:0.99,0.2556:r
font::0.8:0,190,10
check:jumpdrive
visibility:>:0.9
alignment:right
text:Ready

graphic:text:ready
position:0.99,0.2556:r
font:0.8:200,20,0
check:jumpdrive
visibility:<=:0.9
alignment:right
text:Charging

graphic:text
position:0.5,0.21:r
color:$(textcolor)
alignment:left
text:Jump Drives
text:Charge State
text:Status

# Charge State
graphic:text
position:0.99,0.34:r
color:$(textcolor)
alignment:right
text:Charge State

graphic:icon:
position:0.67,0.37:r
size:0.66,0.01:r
icon:SquareSimple
color:0,88,151

graphic:list:capacity
position:0.67,0.675:r
size:0.66,0.58:r
check:jumpdrive
text:true:minvalue
setline:2:12
autoscroll:true:12
gradient:0.0:255,0,0
gradient:0.2:255,150,0
gradient:0.4:255,255,0
gradient:0.7:0,255,0
```