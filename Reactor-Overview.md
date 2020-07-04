This example is about the overview of the reactors in the grid. It should be shown how many reactors there are, which of them are active, how much energy is currently used and how much energy is available in total. For this purpose, there is a list of those reactors with a low filling level.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_reactors.jpg)

With version 0.50 variables are also allowed in the configuration. I'm going to use them here to adjust the colors faster. 

```
// ********************************************
// Variables
// Use this section to configure this display
// ********************************************
$font:DEBUG
$fontsize:0.8
$title:Reactors

# colors
$titlecolor:0,88,151
$textcolor:0,88,151
$bordercolor:0,88,151
$bgcolor:0,0,0
```
Here you can set both the title and the colors. More about variables can be found [here](https://github.com/dmorigin/se_mod_vis/wiki/Configuration-and-syntax#variables). 

No grouping or direct naming is necessary to query the reactors. Of course, you can still do this if you only want to display one specific reactor. But in this script I want to have an overview of all reactors. For the query the DC [reactor](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#power-producers) is used. It does not require any further settings. The DC selects all reactors independently. A small example:

```
# Energy in usage by reactors
graphic:bar:usage
position:0.1,0.5:r
size:0.1,0.7:r
check:reactor
border:0.05:r:$(bordercolor)
bgcolor:$(bgcolor)
gradient:0.0:0,255,0
gradient:0.6:255,255,0
gradient:0.8:255,128,0
gradient:0.9:255,0,0
```
Here a progress bar is defined which should show me how much energy is currently used by the reactors. With the interface ```usage``` we give the graphic the information with which interface we want to use. With the line ```check:reactor``` we define that we want to check the reactors.

At this point I would like to go back to the possibility of setting the visibility of graphics. More about visibility can be found [here](https://github.com/dmorigin/se_mod_vis/wiki/Graphics#set-visibility). Please also note the changes from version 0.42 on!

```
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
We specified that we wanted to know which reactors had little uranium. The first thing we do is give the list the information ```fuel```. The interface indicates that we want to query the level. Next we check the reactors again with ```check:reactor```. Now the reactors are checked as we want them to be. But not yet displayed as we want them to be. The visibility of lists controls which entry is displayed when. So let's look at the following line: ```visibility:less:0.2```. This is where the visibility is set. The values are given in percent. As soon as the fill level of the reactor falls below ( ```less```) 20% ( ```0.2```) the entry is displayed.

***

Finally, as always, the complete configuration of the screen. Copy the content and paste it into the ```Custom Data``` field of the respective display. Afterwards adjust the colors according to your wishes. In this case a transparent LCD panel is used. If you use a different one you can change the template.

```
// ********************************************
// Variables
// Use this section to configure this display
// ********************************************
$font:DEBUG
$fontsize:0.8
$title:Reactors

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
color:$(titlecolor)
alignment:c
text:$(title)

# Energy in usage by reactors
graphic:bar:usage
position:0.1,0.5:r
size:0.1,0.7:r
check:reactor
border:0.05:r:$(bordercolor)
bgcolor:$(bgcolor)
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
style:tiles::20:5:a
border:0.05:r:$(bordercolor)
bgcolor:$(bgcolor)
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
font::0.8:$(textcolor)
check:reactor
alignment:right
text:%on%/%blockcount%
text:%currentoutput%
text:%maxoutput%

graphic:text
position:0.5,0.21:r
font::0.8:0,88,151
alignment:left
text:Online
text:Usage
text:Max

# Reactors without uranium
graphic:text
position:0.99,0.34:r
font::0.8:$(textcolor)
alignment:right
text:Out of Uranium

graphic:icon:
position:0.67,0.37:r
size:0.66,0.01:r
icon:SquareSimple
color:$(bordercolor)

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