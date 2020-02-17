Dies ist eine Beispielkonfiguration welche mit Kolben und Verbindern arbeitet. Die Konfiguration zeigt den Status der Kolben mit Symbolen und Fortschrittsbalken an. Die Verbinder werden mit ausgefüllten Kreisen dargestellt, welche die Farben entsprechend ihres Status ändern. Die Konfiguration wurde vom Benutzer [eFFecX](https://steamcommunity.com/id/effecxgaming) erstellt. Ich möchte mich an dieser Stelle herzlich für die Bereitstellung bedanken :)

Und so sieht das ganze dann aus
![](https://steamuserimages-a.akamaihd.net/ugc/770615928461542871/C08FB8A0FD6361CC1EB27388A37C80490F88B467/)

#### Ein Beispiel für die Steuerung der Sichtbarkeit

Es wird neben Symbolen und Fortschrittsbalken auch mit der [Sichtbarkeit](https://github.com/dmorigin/se_mod_vis/wiki/Graphics#set-visibility) gearbeitet. Daher möchte ich zuerst darauf eingehen.

```
graphic:icon:position
check:piston:Piston Medium Port 1
visibility:>=:0.98
color:0,88,151
position:0.21,0.22:r
size:0.37,0.2:r
icon:SquareHollow
```
Hier wird ein Symbol gesetzt. Geprüft wird der [Kolben](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#pistons) mit dem Namen ```Piston Medium Port 1```. Das Symbol soll nur angezeigt werden, wenn er voll ausgefahren ist. Bewerkstelligt wird dies durch die Zeile ```visibility:>=:0.98```. Mit Hilfe der Konfiguration ```visibility``` kann generell die Sichtbarkeit gesteuert werden. In diesem Fall wird das Symbol nur dann angezeigt, wenn der Indikator (welcher den Status des Kolben angibt) einen Wert größer oder gleich 0.98 hat. Es ist ratsam nicht direkt den Wert 1.0 anzugeben. Der Grund liegt darin dass bei der Berechnung von Fließkommazahlen eine Ungenauigkeit auftreten kann. Wodurch es vorkommen kann, dass der Wert 1.0 nicht erreicht werden kann. Der Indikator für die Schnittstelle ```position``` besagt dass wenn der Wert 0 (NULL) beträgt der Kolben komplett eingefahren ist. Wenn der Indikator den Wert 1.0 hat, ist er vollständig ausgefahren.

#### Der Status für die Verbinder

Das Script erlaubt es ebenfalls den Status der Verbinder zu prüfen. Im folgenden Beispiel wird der Status eines [Verbinders](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#connector) mit Hilfe eines Kreises dargestellt.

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
Dieses Beispiel zeigt wie mit Hilfe der Schnittstelle ```status``` und dem Farbverlauf der Status eines Verbinders angezeigt werden kann. Geprüft wird der Verbinder mit dem Namen ```Connector 1-M```. Die Schnittstelle besagt dass ein Verbinder nicht verbunden werden kann, wenn der Indikator den Wert 0.0 hat. Wenn eine Verbindung möglich ist, aber nicht vollzogen wurde, ist der Wert 0.5. Ist der Verbinder mit einem anderen Verbinder verbunden, so hat er den Wert 1.0. Diese Werte werden anhand des Status vom Script direkt gesetzt. Über den Farbverlauf kann nun der Status mit Farben angezeigt werden.


#### Nutzung von Variablen

Manchmal ist nicht 100% klar welche Werte wie gesetzt werden. Da hilft es sich die Werte direkt anzeigen zu lassen. Dies kann mit Hilfe von [Variablen](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Text#variables) bewerkstelligt werden.

```
graphic:text
check:piston:Large Port Piston 2.1
position:0.05,0.49:r
size:0.7,0.1:r
alignment:left
text:%ratiopos%
```
In diesem Beispiel wird gezeigt wie ein Wert angezeigt werden kann. Variablen können nur von der Grafik [Text](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Text) angezeigt werden. Damit dies geschehen kann, braucht man einen Datensammler. Hier wird der [Kolben](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#pistons) mit dem Namen ```Large Port Piston 2.1``` geprüft. Dieser setzt einige Variablen. Welche möglich sind ist der Beschreibung des jeweiligen Datensammlers zu entnehmen. In diesem Fall wird unter anderem die Variable ```%ratiopos%``` gesetzt. Sie speichert einen Wert zwischen 0.0 und 1.0. Welcher als Prozentwert angegeben wird. Die Ausgabe erfolgt mit der Zeile ```text:%ratiopos%```. Die Konfiguration ```text``` erlaubt die Angabe von Variablen. Variablen werden mit dem Prozentzeichen '%' umklammert.

### Die vollständige Konfiguration

Und nun die vollständige Konfiguration eines LCD Panels welche den obigen Screenshot generiert. Bei der Übernahme ist zu beachten, dass wenn ihr die Namen für eure Blöcke entsprechend anpasst.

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