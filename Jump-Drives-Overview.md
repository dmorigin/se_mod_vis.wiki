In this example I want to have an overview of the jump drives. Especially it's state of charge is important. Because the range changes with the state of charge. So I want to have not only the general state of charge, but also the state of charge of each individual block. All in all this looks like this

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_jumpdrives.jpg)

I have used the same structure as for the overview of the [reactors](https://github.com/dmorigin/se_mod_vis/wiki/Reactor-Overview) or the [life support](https://github.com/dmorigin/se_mod_vis/wiki/Life-System-Support). As with the reactors, there is also a separate DC [jumpdrive](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#jump-drive) for the jump drive. Therefore a grouping of the blocks is not necessary. Since the DC selects the appropriate blocks itself.

With version 0.50 variables are also allowed in the configuration. I'm going to use them here to adjust the colors faster.
```
// ********************************************
// Variables
// Use this section to configure this display
// ********************************************
$font:DEBUG
$fontsize:0.8
$title:Jump Drives

# colors
$titlecolor:0,88,151
$textcolor:0,88,151
$bordercolor:0,88,151
$bgcolor:0,0,0
```
Here you can set both the title and the colors. More about variables can be found [here](https://github.com/dmorigin/se_mod_vis/wiki/Configuration-and-syntax#variables).

The first point I want to mention is the symbol used under the progress bar. Since there is no directly usable symbol for the jump drive, I decided to use the symbol of the gravity generator. You can of course use another symbol.

```
graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Component/GravityGenerator
color:$(textcolor)
```
Symbols can be used very extensively in this script. However, which ones can actually be used depends on the particular installation. More about symbols is available [here](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Icon). In this case I use a symbol of a component that can be created. It is the symbol of the gravity generator and has the ID ```MyObjectBuilder_Component/GravityGenerator```.

Another aspect is the visibility. In this case I use the visibility to control if a text is displayed or not.

```
graphic:text:ready
position:0.99,0.2556:r
font::0.8:0,190,10
check:jumpdrive
visibility:>:0.9
alignment:right
text:Ready
```
In the excerpt I use the interface ```ready``` to check how many jump drives are available. A jump drive is considered available if the internal status of the block is set to ```Ready```. There are three states in total. ```Ready```, ```Jumping``` and ```Charging```. If a jump drive is currently executing a jump, the status ```Jumping``` is set. If a jump drive is not fully charged, the status is set to ```Charging```. With the interface ```ready```, the ```Ready``` state can be queried. They are represented as a number. If this state is set the value is 1 otherwise 0. Let us now look at the following line ```visibility:>:0.9```. The text should only be visible if all jump drives are fully available. With an increasing number of jump drives it can happen that not all of them are fully charged during operation. Therefore it is checked if the value is greater than 0.9. If this is the case almost all jump drives are fully available.

***

Finally, as always, the complete configuration of the screen. Copy the content and paste it into the ```Custom Data``` field of the respective display. Afterwards adjust the colors according to your wishes. In this case a transparent LCD panel is used. If you use a different one you can change the template.

```
// ********************************************
// Variables
// Use this section to configure this display
// ********************************************
$font:DEBUG
$fontsize:0.8
$title:Jump Drives

# colors
$titlecolor:0,88,151
$textcolor:0,88,151
$bordercolor:0,88,151
$bgcolor:0,0,0

// ********************************************
// Display Settings
// ********************************************
screen:0
font:$(font):$(fontsize):$(textcolor)
bgcolor:$(bgcolor)

graphic:text
position:0.5,0.04:r
size:1.0,0.08:r
alignment:c
color:$(titlecolor)
text:$(title)

# Jump Drives capacity
graphic:bar:capacity
position:0.1,0.5:r
size:0.1,0.7:r
check:jumpdrive
style:tiles::20:5:a
border:0.05:r:$(bordercolor)
bgcolor:$(bgcolor)
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Component/GravityGenerator
color:$(textcolor)

# Some text informations
graphic:text
position:0.99,0.21:r
font::0.8:$(textcolor)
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
font::0.8:$(textcolor)
alignment:left
text:Jump Drives
text:Charge State
text:Status

# Charge State
graphic:text
position:0.99,0.34:r
font::0.8:$(textcolor)
alignment:right
text:Charge State

graphic:icon:
position:0.67,0.37:r
size:0.66,0.01:r
icon:SquareSimple
color:$(bordercolor)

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