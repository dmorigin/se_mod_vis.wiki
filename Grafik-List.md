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

### Text anzeigen
```
Syntax : showtext:value
Default: true

value: bool
```
Bestimmt ob in einer Zeile der Eintrag in Form eines Schriftzuges angezeigt werden soll. Das gilt sowohl für den Namen des Eintrages als auch für deren Werte.

### Symbole anzeigen
```
Syntax : showicon:value
Default: false

value: bool
```
Legt fest ob ein Symbol für den Eintrag angezeigt werden soll. Das Symbol wird nur angezeigt wenn für den jeweiligen Eintrag auch eines gefunden wird. Das Symbol wird immer am Anfang einer Zeile angezeigt.

### Bar anzeigen
```
Syntax : showbar:value:thickness:bgcolor
Default: false:0.0:179,237,255,50

value    : bool
thickness: float
bgcolor  : color
```
Hierüber kann angegeben werden ob ein Eintrag in Form einer Bar angezeigt werden soll. Mit dem zweiten Wert wird die Dicke der Bar angegeben. Ist der Wert 0 (NULL) wird dieser Wert automatisch ermittelt. Der dritte Parameter gibt an, welche Hintergrundfarbe die Bar haben soll.

### Alles anzeigen
```
Syntax : showmissing:value
Default: false

value: bool
```
Es kann immer vorkommen das Einträge enthalten sind, dessen Wert des Indikators 0 (NULL) ist. Z.B. weil im Inventar kein Eisenerz enthalten ist. In diesem Fall wird dieser Eintrag nicht angezeigt. Wird der Wert hier allerdings auf "true" gesetzt, wird festgelegt dass auch diese Einträge angezeigt werden.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik List