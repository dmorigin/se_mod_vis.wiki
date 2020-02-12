If you restart somewhere and build up a first small base, you have to solve several problems. So it is nice to have an overview of the most important systems. In this little tutorial I would like to introduce such a small display to you. It shows the amount of hydrogen, oxygen and the supply of ice and of course a small overview of the energy.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_overview_base.jpg)

In this example absolute position and size information is given. It uses the simple LCD panel, which is 1 block in size. First we make a small basic setting:

```
display:0
usetemplate:Default_BaseBlack
font:debug:0.0:0,88,151
```
First we use the standard template for the black background. It usually uses a white font. This is overwritten with a nice shade of blue.

The next step is the life-support display. It shows a text "Life System Support" and below that the bar display for Hydrogen, Oxygen and Ice.

```
# ==== Life System Support ====
graphic:text
position:4,15:a
size:504,30:a
text:Life System Support

# Hydrogen
graphic:bar:capacity
position:271,50:a
size:474,30:a
style:simple:false
check:hydrogen
gradient:0.0:255,0,0
gradient:1.0:0,255,0

graphic:icon
position:19,50:a
size:30,30:a
icon:IconHydrogen

# Oxygen
graphic:bar:capacity
position:271,85:a
size:474,30:a
style:simple:false
check:oxygen
gradient:0.0:255,0,0
gradient:0.0:0,255,0

graphic:icon
position:19,85:a
size:30,30:a
icon:IconOxygen

# Ice
graphic:bar:capacity
position:271,120:a
size:474,30:a
style:simple:false
check:inventory:O2/H2 Generator:false:ice
gradient:0.0:255,0,0
gradient:0.0:0,255,0

graphic:icon
position:19,120:a
size:30,30:a
icon:MyObjectBuilder_Ore/Ice

# Delimiter
graphic:icon
position:256,143:a
size:512,6:a
icon:SquareSimple
```
For the display of Ice I only want to have the amount of ice that is contained in the O2/H2 Generator. Therefore the configuration ```check:inventory:O2/H2 Generator:false:ice``` is used here. For _O2/H2 Generator_ you can of course use something else. Or you can simply set ```check:inventory:::ice``` to check all inventories that may contain ice.

Step 3 and also the last step is the display for energy. Here we have a small overview of the status of the batteries and next to it two displays for wind and solar energy.

```
# ==== Energy Status ====
graphic:text
position:4,166:a
size:504,30:a
text:Energy Informations


# Battery Information
graphic:slider:inout
position:204,196:a
size:400,30:A
check:battery
gradient:-1.0:255,0,0
gradient:-0.3:255,255,0
gradient:0.3:0,255,0

graphic:battery
position:204,362:a
size:400,292:a
check:battery

# Solar Information
graphic:bar:usage
position:493,329:a
size:30,297:a
check:solar
gradient:0.0:0,255,0
gradient:0.75:255,255,0
gradient:0.95:255,0,0

graphic:text
position:493,493:a
size:30,30:a
alignment:c
text:S

# Windturbine Information
graphic:bar:usage
position:458,329:a
size:30,297:a
check:windturbine
gradient:0.0:0,255,0
gradient:0.75:255,255,0
gradient:0.95:255,0,0

graphic:text
position:458,493:a
size:30,30:a
alignment:c
text:W
```

That's about it. Now you have a compact display that projects all important information on one screen.