1x1 LCD-Panel Large Grid

Battery Status

![](https://i.imgur.com/VxsVmV1.jpg)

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
$slidercolor:0,88,151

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
position:0.0,0.05:r
size:0.7,0.09:r
alignment:left
text:Battery Status

graphic:text:capacity
position:1.0,0.065:r
size:0.3,0.09:r
alignment:r
check:battery
text:%currentcapacity%

graphic:slider:InOut
position:0.5,0.11:r
size:1.0,0.03:r
setslider:b:0.015:$(slidercolor)
check:battery
gradient:-1.0:255,0,0
gradient:-0.5:150,150,10
gradient:0.0:255,255,0
gradient:0.2:0,255,0

graphic:icon
position:0.5,0.14:r
size:1.0,0.01:r
color:$(textcolor)
icon:SquareSimple

graphic:battery
position:0.5,0.575:r
size:1.0,0.85:r
check:battery
margin:10
```
