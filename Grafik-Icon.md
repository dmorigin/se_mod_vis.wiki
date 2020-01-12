[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Icon

Mit dieser Grafik können diverse Symbole auf einem Bildschirm platziert werden. Dabei gibt es zwei Sorten von Symbolen. Jene die vom Spiel selbst gestellt werden und jene die manuell implementiert wurde. Für jene Symbole die von SE selbst gestellt werden gibt es [hier](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons) eine Liste. Zu beachten ist, dass diese Liste weder vollständig sein muss noch richtig. Da sich die Liste je nach Version des Spiels oder der installierten Mods verändern kann. Die Liste der implementierten Symbole kann unten eingesehen werden.

**Diese Grafik erlaubt alle Datensammler.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_icon.jpg)

### Implementierte Symbole

* VIS_Icon_Delimiter: Stellt eine abgerundete Linie da.

## Konfiguration

Die Grafik Icon enthält neben den Standardkonfigurationen noch die folgenden zusätzlichen Konfigurationsmöglichkeiten.

### Symbol auswählen
```
Syntax: icon:value

value: string
```
Der Wert "value" enthält den Namen des Symbols, welches angezeigt werden soll.

### Rotation
```
Syntax: rotation:value

value:float
```
Symbole können rotiert werden. Die Angabe erfolgt in Grad. Eine Rotation um z.B. 180° stellt ein Symbol auf den Kopf.

### Blinken
```
Syntax: blink:value

value: bool
```
Symbole können so eingestellt werden das ihr Anzeige mit jeder Aktualisierung des Bildschirms wechselt. Setzt man den Wert auf "true" wird das Symbol nur jeden zweiten Intervall angezeigt. Soll das Symbol schneller blinken, muss der Intervall verkürzt werden. Es wird nicht empfohlen den Intervall zu kurz zu wählen, wenn weitere Grafiken mit angezeigt werden.

### Bedingte Anzeige
```
Syntax: showon:min:max

min: float
max: float
```
Es ist möglich das ein Symbol nur dann angezeigt wird, wenn der Indikator innerhalb eines bestimmten Wertes liegt. Der Indikator muss dafür den über dem unteren bzw. unter dem oberen Schwellwert liegen. In jedem anderen Fall wird das Symbol nicht angezeigt.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Icon