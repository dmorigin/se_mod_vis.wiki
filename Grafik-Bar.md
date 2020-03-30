[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Bar

Dies ist keine Bar an der man Getränke bekommt, sondern ein Balken der für einen Wert steht. Dieser Wert liegt entweder zwischen 0.0 und 1.0 oder aber auch zwischen -1.0 und +1.0. Sobald der Minimalwert negativ ist, wird die Bar zweiseitig.

**Diese Grafik erlaubt alle Datensammler.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_bar.jpg)

### Verschiedene Stile

Es ist möglich für die Darstellung der Bar verschiedene Stile aus zu wählen. Der jeweilige Stil, welchen man auswählt, hat bestimmte Optionen die dieser benötigt. Diese müssen bei der Konfiguration mit angegeben werden. Wenn kein Stil angegeben wird, wird eine einfache Bar mit vertikaler Ausrichtung dargestellt.

### Größe festlegen

Mit Version 0.45 kann der Fortschrittsbalken frei rotiert werden. Dies hat einen direkten Einfluss auf die Größenangaben. Normalerweise wird hier der Rahmen festgelegt der angibt wie groß eine Grafik sein soll. Durch die freie Rotation ändert sich dies. Für Fortschrittsbalken gilt, dass die X-Achse die Dicke (oder auch Breite) angibt. Die Y-Achse gibt dagegen die Länge des Fortschrittsbalkens an.

## Konfiguration

Die Grafik Bar enthält neben den Standardkonfigurationen noch die folgenden zusätzlichen Konfigurationsmöglichkeiten.

### Stil festlegen
```
Syntax : style:name:rotation:(options)+
Default: simple:0.0

name    : string
rotation: float
```
Legt den Stil der Bar fest. Der Parameter ```name``` gibt den Namen des Stils an. Über den zweite Parameter ```rotation``` kann die Rotation des Fortschrittsbalken festgelegt werden. Die Angabe erfolgt in Grad. Ist der Wert 0° (Ist Standard) steht der Fortschrittsbalken vertikal und der Balken bewegt sich von unten nach oben. Für den Stil "tiles" gibt es zudem die folgenden zusätzlichen Optionen.

***
**Hinweis:**
Ab Version 0.45 kann der Fortschrittsbalken frei rotiert werden. Daher hat sich der zweite Parameter verändert. Alle älteren Versionen erwarten hier einen booleschen Wert. Der Angibt ob der Fortschrittsbalken vertikal (true) oder horizontal (false) ausgerichtet werden soll.
***

```
tileCount    : int
tileSpace    : float
tileSpaceType: relative|r|absolute|a
tileName     : string

Example: style:tiles:false:20:4.0:absolute:SquareSimple
```
Mit ```tileCount``` kann angegeben werden aus wie vielen Blöcken der Balken bestehen soll und mit ```tileSpace``` wird angegeben welchem Abstand die Blöcke zueinander einhalten sollen. Ab Version 0.43b kann zusätzlich mit ```tileName``` der Name des Sprites angegeben werden, welcher für die Anzeige der Teilstücke genutzt werden kann. Erlaubt sind alle Namen welche von SE als Sprite bereitgestellt werden.

Die Liste der möglichen Stile
* **simple**: Darstellung einer einfachen Bar mit einem Balken. Der Balken wird entweder einfarbig angegeben oder bei einem Farbverlauf linear zwischen den Schwellwerten interpoliert.
* **segments**: Die Darstellung erfolgt über eine Bar die in einzelne Segmente unterteilt wird. Die Segmente sind zusammenhängend, wo jedes Segment die Farbe des Farbverlaufes hat, welcher angegeben wurde.
* **tiles**: Der Balken der Bar wird durch einzelne getrennte Blöcke dargestellt. Die Anzahl der Blöcke kann angegeben werden, genau so wie der Abstand der Blöcke. Die Farbe eines jeden einzelnen Blocks wird linear zwischen den Schwellwerten interpoliert.

### Rahmen
```
Syntax : border:size:sizeType:color
Default: 0.0:relative:179,237,255

size    : float
color   : color
sizeType: relative|r|absolute|a
```
Legt die Größe des Rahmens fest. Wenn der Rahmen einen Größenwert von 0 hat, wird kein Rahmen dargestellt.

### Hintergrundfarbe
```
Syntax : bgcolor:value
Default: 179,237,255,50

value: color
```
Legt die Farbe des Hintergrundes fest. Der Hintergrund ist der Teil der hinter dem eigentlichen Balken der Bar dargestellt wird. Er füllt immer die komplette Bar.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Bar