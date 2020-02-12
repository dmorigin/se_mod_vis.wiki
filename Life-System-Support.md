

display:0
usetemplate:Default_Transparent

graphic:text
position:0.5,0.04:r
size:1.0,0.08:r
alignment:c
text:Life System

# Oxygen capacity
graphic:bar:capacity
position:0.1,0.5:r
size:0.1,0.7:r
check:oxygen
style:tiles:true:20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:IconOxygen
color:0,88,151

# Ice capacity
graphic:bar:capacity
position:0.25,0.5:r
size:0.1,0.7:r
check:inventory:[FSP-301] H2O Systems:true:ice
style:tiles:true:20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.25,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Ore/Ice
color:0,88,151

# Some text informations
graphic:text:on
position:0.99,0.21:r
font::0.8:0,88,151
check:inventory:[FSP-301] H2O Systems:true:ice
alignment:right
text:%blockcount%
text:%on%
text:%currentitems%

graphic:text
position:0.5,0.21:r
font::0.8:0,88,151
alignment:left
text:Generators
text:Online
text:Ice Amount

# Airvent status
graphic:text
position:0.99,0.34:r
font::0.8:0,88,151
alignment:right
text:AirVent Status

graphic:icon:
position:0.67,0.37:r
size:0.66,0.01:r
icon:SquareSimple
color:0,88,151

graphic:list:oxygenlevel
position:0.67,0.675:r
size:0.66,0.58:r
check:airvent
text:true:minvalue
setline:2:12
autoscroll:true:12
gradient:0.0:255,0,0
gradient:0.2:255,150,0
gradient:0.4:255,255,0
gradient:0.7:0,255,0
