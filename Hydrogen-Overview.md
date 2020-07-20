1x1 LCD-Panel Large Grid

Hydrogen Overview

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_overview_hydrogen.jpg)

```
// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:0.8
$fontcolor:0,88,151
$fontheader:255,255,255

$bgcolor:0,0,0
$iconcolor:219,224,16
$hydrogencolor:96,139,63
$icecolor:0,88,151
$listcolor:169,16,16

$border:Simple
$bordercolor:0,88,151
$bordersize:0.07
$bordersizetype:r

$h2ogenerator:[FSP-501] H2O Systems
$h20gisgroup:true


// =============================
//
// Begin Display Config
//
// =============================
screen:0
font:$(font):$(fontsize):$(fontcolor)
bgcolor:$(bgcolor)

# === Header ===
graphic:text
position:0.5,0.04:r
size:1.0,0.08:r
alignment:c
text:Hydrogen State
color:$(fontheader)

# === Hydrogen capacity ===
graphic:bar:capacity
position:0.1,0.5:r
size:0.1,0.7:r
check:hydrogen
style:tiles::20:$(bordersize):$(bordersizetype)
border:$(border):$(bordersize):$(bordersize):$(bordersizetype):$(bordercolor)
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:IconHydrogen
color:$(hydrogencolor)

# === Ice capacity ===
graphic:bar:capacity
position:0.25,0.5:r
size:0.1,0.7:r
check:inventory:$(h2ogenerator):$(h20gisgroup):ice
style:tiles::20:$(bordersize):$(bordersizetype)
border:$(border):$(bordersize):$(bordersize):$(bordersizetype):$(bordercolor)
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.25,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Ore/Ice
color:$(icecolor)

# Some text informations
graphic:text:on
position:0.99,0.21:r
font::0.8:$(fontcolor)
check:inventory:$(h2ogenerator):$(h20gisgroup):ice
alignment:right
text:%blockcount%
text:%on%
text:%currentitems%

graphic:text
position:0.5,0.21:r
font::0.8:$(fontcolor)
alignment:left
text:Generators
text:Online
text:Ice Amount

# Airvent status
graphic:text
position:0.99,0.34:r
font::0.8:$(fontcolor)
alignment:right
text:Stockpile Status

graphic:icon:
position:0.67,0.37:r
size:0.66,0.01:r
icon:SquareSimple
color:$(bordercolor)

graphic:list:stockpile
position:0.67,0.675:r
size:0.66,0.58:r
check:hydrogen
text:true:minvalue
setline:2:12
autoscroll:true:12
replace:0:Off
replace:1:On
visibility:>:0
color:$(listcolor)
```