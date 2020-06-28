Simple Clock with Date

Display and block size is variable.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/quick_example_1x1vg_clock.jpg)

```
display:0
usetemplate:Default_BaseBlack
refresh:30.0

graphic:text
position:0.5,0.5:r
size:1.0,1.0:r
alignment:center
text:%time_hhmm% - %date_ddmmyyyy%
color:0,88,151
```