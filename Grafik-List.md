[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik List

Eine Liste ist eine Zusammensetzung aus Text, Balken und Symbolen. Sie zeigt nicht nur einen einzelnen Indikator an, sondern listet verschiedene Werte auf. Wenn man z.B. ein Frachtcontainer hat kann man sich entweder anzeigen lassen zu wie viel Prozent er gefüllt ist, oder aber man kann sich auflisten lassen, was sich alles in diesem Frachtcontainer befindet. Letzteres ist genau dass was eine Liste macht.

**Diese Grafik erlaubt alle Datensammler.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_list.jpg)

## Konfiguration

Die Grafik List enthält neben den Standardkonfigurationen noch die folgenden zusätzlichen Konfigurationsmöglichkeiten.

### Festlegung der Zeile
```
Syntax: setline:space:lines

space: float
lines: int
```
Mit dem Wert "space" wird festgelegt welchen Abstand eine Zeile zur nächsten Zeile hat. Der zweite Parameter "lines" legt fest wie viele Zeilen angezeigt werden sollen. Ist dieser Wert 0 (NULL) wird die Anzahl an Zeilen automatisch errechnet.

### Automatisches scrollen
```
Syntax : autoscroll:value:step
Default: true

value: bool
step : int
```
Eine Liste kann mitunter sehr lang werden. Dadurch kann es passieren das die Zeilen zu schmal werden und damit unleserlich sind. Da aber dennoch jeder Eintrag angezeigt werden soll ist es nötig die Liste auf der Y-Achse zu verschieben. Dies kann hier Ein- bzw. Ausgeschaltet werden. Die Verschiebung ist immer Zeilenbasiert. Die Liste wird abwechselnd nach oben und unten verschoben. Die Verschiebung erfolgt bei jeder Aktualisierung. D.h. wie flüssig diese Aktion ist, hängt davon ab wie das Intervall eingestellt ist. Ein guter Wert für den Intervall in einem solchen fall ist 2sec. Es ist empfehlenswert darauf zu achten dass der Intervall für die Datensammler nicht auch auf 2sec steht.

Der erste Parameter gibt an ob die Funktion genutzt werden soll oder nicht. Der zweite Parameter gibt an um wie viele Zeilen die Liste verschoben werden soll.

### Festlegen der Textanzeige
```
Syntax : text:visible:style
Default: true:normal

visible: bool
style  : normal|onlyname|currentvalue
```
Bestimmt wie und ob der Text einer Zeile angezeigt werden soll. Wird der Parameter "visible" auf "true" gesetzt, wird ein Text angezeigt. Ansonsten nicht. Wenn der Text angezeigt wird, kann festgelegt was angezeigt werden solle. Die folgenden Werte sind für den Parameter "style" möglich:
* **normal**: Ist gleichzeitig der Standardwert. Zeigt den Namen des Eintrags an, zusammen mit dem aktuellen Wert sowie dem maximalen Wert.
* **onlyname**: Es wird nur der Name des Eintrages angezeigt.
* **currentvalue**: Neben den Namen des Eintrages wird noch der aktuelle Wert des Eintrages angezeigt. Nicht jedoch sein Maximalwert.

**Hinweis**
Der Wert _minvalue_ für den Parameter _style_ wurde durch den Wert _currentvalue_ ersetzt.

### Symbole anzeigen
```
Syntax : icon:value
Default: false

value: bool
```
Legt fest ob ein Symbol für den Eintrag angezeigt werden soll. Das Symbol wird nur angezeigt wenn für den jeweiligen Eintrag auch eines gefunden wird. Das Symbol wird immer am Anfang einer Zeile angezeigt.

### Festlegung der Balkenanzeige
```
Syntax : bar:embedded:style:thickness:type:bgcolor

embedded : bool
style    : simple|segments|tiles
thickness: float
type     : r|relative|a|absolute
bgcolor  : color
```
Wenn eine Balkenanzeige angezeigt werden soll, ist es nötig diese Konfiguration zu setzen. Dann wird die Anzeige automatisch aktiviert. Mit den einzelnen Parametern wird festgelegt wie der Balken dargestellt werden soll. Wird der Parameter "embedded" auf "true" gesetzt wird der Balken hinter dem Text angezeigt, statt unter dem Text. In diesem Fall haben die Parameter "thickness" und "type" keine Bedeutung. Der Parameter "style" legt fest wie der Balken aussehen soll. Es sind die gleichen Stile möglich wie [hier](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Bar#stil-festlegen) beschrieben. Mit dem Parameter "thickness" wird die Dicke des Balkens angegeben. Der Parameter wird nicht ausgewertet wenn "embedded" auf "true" gesetzt wurde. Der Parameter "type" gibt an ob die Angabe von "thickness" eine absolute Angabe ist oder eine relative. Ist sie relativ, wird die Dicke anhand der Texthöhe festgelegt. Der letzte Parameter "bgcolor" gibt die Hintergrundfarbe für den Balken an.

### Sichtbarkeit festlegen
Die Sichtbarkeit einer Grafik kann durch die Konfiguration ```visibility``` festgelegt werden. Im Falle der Liste wird dabei aber nicht die Sichtbarkeit der ganzen Liste geregelt, sondern nur die eines einzelnen Eintrages. Alle Regeln für die Steuerung der Sichtbarkeit sind daher auf einen einzelnen Eintrag in der Liste an zu wenden.

Möchte man daher z.B. eine Liste ausgeben lasse die einem anzeigt welche Erze man noch zu besorgen hat, könnte dies in etwa so aussehen:
```
graphic:list:items
check:inventory:::ore
visibility:less:0.2
```

### Werte durch Text ersetzen
```
Syntax: replace:threshold:text

threshold: float
text     : string
```
Durch diese Konfiguration kann ein Wert eines Eintrages ersetze werden. Die Festlegung des Schwellwertes folgt dabei den gleichen Regeln wie der Schwellwert beim Farbverlauf.

```
graphic:list:on
check:reactor
replace:0.0:Offline
replace:0.9:Online
```
Im Beispiel wird eine Liste der Reaktoren ausgegeben. Wenn der Indikator 0 (NULL) ist, so wird statt der 0 (NULL) der Text "Offline" angezeigt. Sobald der Indikator größer oder gleich 0.9 ist, wird der Text "Online" angezeigt.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik List