Some time ago I revised the old script BatteryStatus. More information about this script can be found [here](https://github.com/dmorigin/se_mod_battery_status). I had planned to write this script completely new. Because it still uses the old method for displaying graphics. This form has some disadvantages. But this has never happened. The reason is this script here. Because it allows a similar display as the old script. There are a lot of additional configuration possibilities. Because you can set and display everything possible in VIS.

Here I give a small view on how to get a similar display as with BatteryStatus.

```
screen:0
font:debug:0.8:0,88,151
bgcolor:0,0,0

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
setslider:b:0.015:0,88,151
check:battery
gradient:-1.0:255,0,0
gradient:-0.5:150,150,10
gradient:0.0:255,255,0
gradient:0.2:0,255,0

graphic:icon
position:0.5,0.14:r
size:1.0,0.01:r
icon:SquareSimple

graphic:battery
position:0.5,0.575:r
size:1.0,0.85:r
check:battery
margin:10
```

The version is for a transparent LCD. Since the background is black, this version can also be used for any other screen. The whole thing looks something like this:

![](https://i.imgur.com/VxsVmV1.jpg)
