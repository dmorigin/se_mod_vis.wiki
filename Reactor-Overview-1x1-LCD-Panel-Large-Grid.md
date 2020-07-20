1x1 LCD Panel - Large Grid

Overview above all reactors on Grid

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_reactors.jpg)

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
text:Reactors

# Energy in usage by reactors
graphic:bar:usage
position:0.1,0.5:r
size:0.1,0.7:r
check:reactor
style:tiles::20:$(bordersize):$(bordersizetype)
border:$(border):$(bordersize):$(bordersize):$(bordersizetype):$(bordercolor)
gradient:0.0:0,255,0
gradient:0.6:255,255,0
gradient:0.8:255,128,0
gradient:0.9:255,0,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:IconEnergy

# Amount of uranium
graphic:bar:fuel
position:0.25,0.5:r
size:0.1,0.7:r
check:reactor
style:tiles::20:$(bordersize):$(bordersizetype)
border:$(border):$(bordersize):$(bordersize):$(bordersizetype):$(bordercolor)
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.25,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Ingot/Uranium
color:0,88,151

# Some text informations
graphic:text:usage
position:0.99,0.21:r
color:$(textcolor)
check:reactor
alignment:right
text:%on%/%blockcount%
text:%currentoutput%
text:%maxoutput%

graphic:text
position:0.5,0.21:r
color:$(textcolor)
alignment:left
text:Online
text:Usage
text:Max

# Reactors without uranium
graphic:text
position:0.99,0.34:r
color:$(textcolor)
alignment:right
text:Out of Uranium

graphic:icon:
position:0.67,0.37:r
size:0.66,0.01:r
icon:SquareSimple
color:0,88,151

graphic:list:fuel
position:0.67,0.675:r
size:0.66,0.58:r
check:reactor
visibility:less:0.2
setline:2:12
autoscroll:true:12
text:true:minvalue
gradient:0.0:230,30,0
gradient:0.1:255,180,30
```