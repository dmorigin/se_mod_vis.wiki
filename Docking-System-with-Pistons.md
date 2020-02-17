This is a sample configuration which works with pistons and connectors. The configuration shows the status of the pistons with icons and progress bars. The connectors are displayed with filled circles, which change color according to their status. The configuration was created by the user [eFFecX](https://steamcommunity.com/id/effecxgaming). I would like to take this opportunity to thank eFFecX for providing it :)

And this is how it looks like
![](https://steamuserimages-a.akamaihd.net/ugc/770615928461542871/C08FB8A0FD6361CC1EB27388A37C80490F88B467/)

#### An example of visibility control

Besides symbols and progress bars, the [visibility](https://github.com/dmorigin/se_mod_vis/wiki/Graphics#set-visibility) is also used. Therefore I would like to discuss this first.

```
graphic:icon:position
check:piston:Piston Medium Port 1
visibility:>=:0.98
color:0,88,151
position:0.21,0.22:r
size:0.37,0.2:r
icon:SquareHollow
```
A symbol is set here. The [piston](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#pistons) with the name ```Piston Medium Port 1``` is checked. The symbol should only be displayed when it is fully extended. This is done by the line ```visibility:>=:0.98```. With the help of the configuration ```visibility``` you can generally control the visibility. In this case the symbol is only displayed if the indicator (which indicates the status of the piston) has a value greater than or equal to 0.98. It is advisable not to specify the value 1.0 directly. The reason is that an inaccuracy can occur when calculating floating point numbers. It can happen that the value 1.0 cannot be reached. The indicator for the interface ```position``` says that if the value is 0 (NULL) the piston is completely retracted. If the indicator has the value 1.0, the piston is fully extended.

#### The status for the connectors

The script also allows to check the status of the connectors. In the following example the status of a [connector](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#connector) is shown with the help of a circle.

```
graphic:icon:status
icon:Circle
check:connector:Connector 1-M
position:0.9,0.22:r
size:0.08,0.08:r
gradient:0:255,0,0
gradient:0.5:255,255,0
gradient:1:0,255,0
```
This example shows how the status of a connector can be displayed using the ```status``` interface and the color gradient. The connector with the name ```Connector 1-M``` is checked. The interface says that a connector cannot be connected if the indicator has the value 0.0. If a connection is possible, but has not been completed, the value is 0.5. If the connector is connected to another connector, it has the value 1.0. These values are set directly by the script based on the status. The status can now be displayed with colors using the gradient.

#### Use of variables

Sometimes it is not 100% clear which values are set how. It helps to display the values directly. This can be done with the help of [variables](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Text#variables).

```
graphic:text
check:piston:Large Port Piston 2.1
position:0.05,0.49:r
size:0.7,0.1:r
alignment:left
text:%ratiopos%
```
This example shows how a value can be displayed. Variables can only be displayed by the graphic [text](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Text). To do this, you need a data collector. Here the [piston](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#pistons) with the name ```Large Port Piston 2.1``` is checked. This sets some variables. Which variables are possible can be found in the description of the respective data collector. In this case the variable ```%ratiopos%``` is set. It stores a value between 0.0 and 1.0, which is given as a percentage value. The output is done with the line ```text:%ratiopos%```. The configuration ```text``` allows the specification of variables. Variables are enclosed in brackets with the percentage sign '%'.

### The complete configuration

And now the complete configuration of an LCD panel which generates the screenshot above. Please note that if you change the names for your blocks accordingly.

```
display:0
usetemplate:Default_Transparent

#Header
graphic:text
position:0.0,0.05:r
size:0.7,0.09:r
alignment:left
text:Docking

graphic:icon
position:0.5,0.09:r
size:1.0,0.01:r
icon:SquareSimple

#1-M
graphic:icon:position
check:piston:Piston Medium Port 1
visibility:>=:0.98
color:0,88,151
position:0.21,0.22:r
size:0.37,0.2:r
icon:SquareHollow

graphic:text
check:piston:Piston Medium Port 1
position:0.05,0.18:r
size:0.7,0.1:r
alignment:left
text:1-M

graphic:text
check:piston:Piston Medium Port 1
position:0.05,0.28:r
size:0.7,0.1:r
alignment:left
text:%ratiopos%

graphic:bar:position
check:piston:Piston Medium Port 1
position:0.59,0.22:r
size:0.35,0.1:r
style:tiles:false:8:0.1:r
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon:status
icon:Circle
check:connector:Connector 1-M
position:0.9,0.22:r
size:0.08,0.08:r
gradient:0:255,0,0
gradient:0.5:255,255,0
gradient:1:0,255,0

#2-L
graphic:icon:position
check:piston:Large Port Piston 2.1
visibility:>=:0.98
color:0,88,151
position:0.21,0.43:r
size:0.37,0.2:r
icon:SquareHollow

graphic:text
check:piston:Large Port Piston 2.1
position:0.05,0.39:r
size:0.7,0.1:r
alignment:left
text:2-L

graphic:text
check:piston:Large Port Piston 2.1
position:0.05,0.49:r
size:0.7,0.1:r
alignment:left
text:%ratiopos%

graphic:bar:position
check:piston:Large Port Piston 2.1
position:0.59,0.43:r
size:0.35,0.1:r
style:tiles:false:8:0.1:r
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon:status
icon:Circle
check:connector:Connector 2-L
position:0.9,0.43:r
size:0.08,0.08:r
gradient:0:255,0,0
gradient:0.5:255,255,0
gradient:1:0,255,0

#3-S
graphic:icon:position
check:piston:Piston Small Port 3
visibility:>=:0.98
color:0,88,151
position:0.21,0.64:r
size:0.37,0.2:r
icon:SquareHollow

graphic:text
check:piston:Piston Small Port 3
position:0.05,0.6:r
size:0.7,0.1:r
alignment:left
text:3-S

graphic:text
check:piston:Piston Small Port 3
position:0.05,0.7:r
size:0.7,0.1:r
alignment:left
text:%ratiopos%

graphic:bar:position
check:piston:Piston Small Port 3
position:0.59,0.64:r
size:0.35,0.1:r
style:tiles:false:8:0.1:r
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon:status
icon:Circle
check:connector:Connector 1.3-S
position:0.85,0.64:r
size:0.08,0.08:r
gradient:0:255,0,0
gradient:0.5:255,255,0
gradient:1:0,255,0

graphic:icon:status
icon:Circle
check:connector:Connector 2.3-S
position:0.95,0.64:r
size:0.08,0.08:r
gradient:0:255,0,0
gradient:0.5:255,255,0
gradient:1:0,255,0

#4-M
graphic:icon:position
check:piston:Large Port Piston 4.1
visibility:>=:0.98
color:0,88,151
position:0.21,0.85:r
size:0.37,0.2:r
icon:SquareHollow

graphic:text
check:piston:Large Port Piston 4.1
position:0.05,0.81:r
size:0.7,0.1:r
alignment:left
text:4-M

graphic:text
check:piston:Large Port Piston 4.1
position:0.05,0.91:r
size:0.7,0.1:r
alignment:left
text:%ratiopos%

graphic:bar:position
check:piston:Large Port Piston 4.1
position:0.59,0.85:r
size:0.35,0.1:r
style:tiles:false:8:0.1:r
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon:status
icon:Circle
check:connector:Connector 4-M
position:0.9,0.85:r
size:0.08,0.08:r
gradient:0:255,0,0
gradient:0.5:255,255,0
gradient:1:0,255,0
```