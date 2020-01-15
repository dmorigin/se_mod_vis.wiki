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
style  : normal|onlyname|onlyminvalue
```
Bestimmt wie und ob der Text einer Zeile angezeigt werden soll. Wird der Parameter "visible" auf "true" gesetzt, wird ein Text angezeigt. Ansonsten nicht. Wenn der Text angezeigt wird, kann festgelegt was angezeigt werden solle. Die folgenden Werte sind für den Parameter "style" möglich:
* **normal**: Ist gleichzeitig der Standardwert. Zeigt den Namen des Eintrags an, zusammen mit dem aktuellen Wert sowie dem maximalen Wert.
* **onlyname**: Es wird nur der Name des Eintrages angezeigt.
* **minvalue**: Neben den Namen des Eintrages wird noch der aktuelle Wert des Eintrages angezeigt. Nicht jedoch sein Maximalwert.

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
```
Syntax : visibility:operator:threshold

visible   : bool
operator  : (equal|==)|(unequal|!=)|(less|<)|(greater|>)|(lessequal)|(<=)|(greaterequal)|(>=)
threashold: float
```
Mit dieser Konfiguration kann die Bedingung festgelegt werden ab wann ein Eintrag angezeigt werden soll und wann nicht. Die Standardeinstellung sieht vor dass alle Einträge dessen Indikator größer 0 (NULL) ist, angezeigt werden. Als Konfiguration sieht dies wie folgt aus:
```visibility:greater:0.0```
* **operator**: Legt fest auf welche weise der Indikator mit dem Schwellwert verglichen werden soll.
* **threshold**: Legt den Schwellwert fest.

An dieser Stelle muss etwas ausgeholt werden. Der Operator liefert als Ergebnis "Wahr" oder "Falsch". Immer dann, wenn der Operator "Wahr" liefert, wird der Eintrag angezeigt. Liefert der Operator dagegen "Falsch" zurück, so wird der Eintrag nicht angezeigt. Dabei wird immer der Indikator (Wert zwischen -1.0 bis +1.0) gegen den Schwellwert geprüft. D.h. der Indikator steht immer auf der linken Seite des Operators und der Schwellwert auf der rechten Seite. Ein paar Beispiele:
```
# Show entry if indicator is greater 0.2
visibility:greater:0.2

# Show entry if indicator is equal 0.0
visibility:equal:0.0

# Show entry if indicator is less 0.9
visibility:less:0.9
```
Möchte man z.B. eine Liste ausgeben lasse die einem anzeigt welche Erze man noch zu besorgen hat, könnte dies in etwa so aussehen:
```
graphic:list:items
check:inventory:::ore
visibility:less:0.2
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik List