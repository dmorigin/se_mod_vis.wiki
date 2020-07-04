In this small example the monitors of the Industrial Cockpit are configured. Starting point is a small drilling ship. However, it can also be applied to other ships. The cockpit has a total of 4 monitors. Three on top and one central one below. And this is how the whole thing should look like.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_drill_ship.jpg)

In this case, there are 2 aspects that I would like to discuss here. One is the moving of the console output and the other is the use of the curved progress bars and the use of the ```visibility``` configuration.

#### The Console

Since we work with a fixed block and do not build the cockpit freely from several blocks, there is always a problem with the output of scripts. Usually this is solved by placing additional blocks in front of the cockpit to which LCD panels or programmable blocks are then mounted. Normally the VIS uses the monitor of the programmable block for the console output. This is not practical in this case. Therefore we redirect the output to another monitor.

This is a [System Configuration](https://github.com/dmorigin/se_mod_vis/wiki/System-configuration#console) and is therefore not done on the monitor in question but on the programmable block itself. With the help of the configuration ```console``` we can tell the script an alternative monitor.

So select your programmable block on which the script runs and open the **Custom Data** field. Then add the following line:
```
console:Cockpit [VIS-DS02]:0
```
The first parameter specifies the name of the block containing the monitor. The second parameter is the index of the respective monitor. This is necessary, since a block can also have several monitors. In this case, it is the first monitor with index 0 (NULL).

#### The upper monitors

Most of it is the usual procedure. Therefore, I would like to focus on just a few aspects here. The first is the curved progress bar.

```
graphic:curvedbar:capacity
position:85,85:a
size:160,160:a
check:inventory:[DS-02] Storage:true
gradient:0.0:35,139,69
gradient:0.3:102,194,164
gradient:0.7:178,226,226
gradient:0.9:237,248,251
```
This works in principle in exactly the same way as a normal progress bar. It has a position, a size and needs the specification of an interface, here ```capacity```, as well as a data collector, here ```inventory```. The graphic is selected via the parameter ```curvedbar``` for the configuration ```graphic```. Here the curved progress bar is left in its default configuration. The implementation is currently incomplete, but functional.

It is recommended not to use this graphic too intensively. Since it has a high volume of individual draw calls. There is no way to create this display directly in SE, so it has to be assembled from many individual parts. As additional settings there is currently the configuration ```style``` which expects a total of 3 parameters. Parameters 1 & 2 indicate in degrees where the progress bar starts and where it ends. Parameter 3 indicates the relative block thickness in percent. This value is optional and should be changed with caution. The smaller the value is chosen, the more individual blocks are drawn.

At this point an explanation. To create the actual bar of the display, single squares are used (Sprite: SquareSimple). These are rotated according to size and position. The smaller the third parameter of the configuration ```style``` is chosen, the more of these blocks are used.

***
Next we turn to the ```visibility``` configuration.

```
graphic:icon:stockpile
position:236,70:a
size:35,45:a
check:hydrogen
visibility:>:0
icon:Danger
```
A symbol is to be displayed here if one of the tanks has been placed in stock. For this purpose we use the interface ```stockpile``` for the graphic. Which gives us access to this data. Next we check the hydrogen tanks with ```check:hydrogen```. The symbol which should be displayed is called ```Danger```. In itself nothing new. But the point here is that we want to define the visibility. Because this symbol should only be shown if there is at least 1 tank in stock. Therefore the configuration ```visibility``` is used. You can give conditions to this configuration. Here ```>:0```. In colloquial language this is approximately like this: "True if indicator is greater than 0". If you have a tank, the value is either 0 or 1, because it can be used either only as use tank or storage tank. However, if you have 2 tanks, for example, the value can be 0 (all can be used), 0.5 (one of them is stocked) or 1 (both tanks are stocked).

A graphic is always displayed exactly when the expression of ```visibility``` is true. If it is false, the graphic is not displayed.

#### The bottom monitor

The lower monitor also has 2 special features. Not much is displayed there. But here is played with the interval and the data collector ```shipcontroller``` is used. On this monitor we want to show the current speed and the current weight. For the display of the speed an interval of 5sec (default) for the update is not helpful. Therefore we will change the whole thing a bit.

```
screen:3
refresh:1.05
font:debug:0.8:179,237,255
bgcolor:0,88,151
```
The interval for the monitor is set here to every 1.05sec with the configuration ```refresh:1.05```. In general it is not recommended to set the interval too low. In most cases this is not necessary. In this case however, the default value is too high. This makes the speed display look inconsistent. But you should consider when to shorten the interval. If you do, it is recommended to keep the number of graphics low for this display. Because the whole display is always redrawn.

Next we need access to the speed values. This we achieve by using the ship controller.

```
graphic:text:speed
position:128,48:a
size:172,16:a
check:shipcontroller
dcrefresh:1.0
alignment:c
text:%currentspeed%
```
Here the speed is displayed as text. The interface we need is ```speed```. We need to check all blocks that can be used to control ships. This is made possible by the data collector ```shipcontroller```. But we need one more specification. Because the interval for the update of the data stock must be indicated individually. An interval of 1.05sec is used for the display. But to ensure that the data itself is updated accordingly, the interval for the data collector is set to 1.0sec with the configuration ```dcrefresh:1.0```. I have chosen a slightly smaller value to make sure that there is no overlap when executing the jobs.

For explanation. Data collector and graphics run independently. The system tries to keep the number of data collectors as small as possible. So that the same data is not generated more than once. Four graphics are generated for the monitor here. However, each of these graphics uses the same data collector. Therefore, only one data collector is generated, which is used by all four graphics. It is always recommended to use data collectors of the same type with the same configuration. This enables the system to keep the number of data collectors as low as possible.

***

And last but not least. The complete configuration of all monitors for the cockpit. For longer configurations or configurations that apply to multiple monitors, we recommend that you comment on the sections. This increases the overview. If you take over the configuration, please note the names of the groups and blocks. Adjust them accordingly.

```
# <=== DISPLAY: Top Left ===>
# Display used for console output

# <=== DISPLAY: Top Middle ===>
screen:1
font:debug:0.8:179,237,255
bgcolor:0,88,151

graphic:text
position:128,10:a
size:256,18:a
alignment:c
text:Inventar List

graphic:icon
position:128,18:a
size:256,4:a
icon:SquareSimple

graphic:list:items
position:128,95:a
size:256,150:a
text:true:currentvalue
check:inventory:[DS-02] Storage:true
icon:true

# <=== DISPLAY: Top Right ===>
screen:2
font:debug:0.8:179,237,255
bgcolor:0,88,151

graphic:curvedbar:capacity
position:85,85:a
size:160,160:a
check:inventory:[DS-02] Storage:true
gradient:0.0:35,139,69
gradient:0.3:102,194,164
gradient:0.7:178,226,226
gradient:0.9:237,248,251

graphic:text
position:85,85:a
font::0.8
alignment:c
text:Storage

graphic:bar:capacity
position:236,70:a
size:30,130:a
check:hydrogen
style:segments
gradient:0.0:241,238,246
gradient:0.3:166,189,219
gradient:0.7:43,140,190

graphic:icon
position:236,150:a
size:30,30:a
icon:IconHydrogen

graphic:icon:stockpile
position:236,70:a
size:35,45:a
check:hydrogen
visibility:>:0
icon:Danger

graphic:bar:capacity
position:201,70:a
size:30,130:a
check:battery
style:segments
gradient:0.0:255,237,160
gradient:0.3:254,178,76
gradient:0.7:240,59,32

graphic:icon
position:201,150:a
size:30,30:a
icon:IconEnergy
color:240,59,32

# <=== DISPLAY: Bottom ===>
screen:3
refresh:1.05
font:debug:0.8:179,237,255
bgcolor:0,88,151

graphic:icon
position:21,64:a
size:32,128:a
icon:DecorativeBracketLeft

graphic:icon
position:235,64:a
size:32,128:a
icon:DecorativeBracketRight

graphic:bar:speed
position:128,32:a
size:16,172:a
check:shipcontroller
dcrefresh:1.0
style:simple:90

graphic:text:speed
position:128,48:a
size:172,16:a
check:shipcontroller
dcrefresh:1.0
alignment:c
text:%currentspeed%

graphic:bar:mass
position:128,80:a
size:16,172:a
check:shipcontroller
dcrefresh:1.0
style:simple:90

graphic:text:mass
position:128,96:a
size:172,16:a
check:shipcontroller
dcrefresh:1.0
alignment:c
text:Mass %totalmass%
```