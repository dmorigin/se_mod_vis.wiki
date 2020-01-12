[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Slider

Diese Grafik ist eine Variation einer Bar. Nur dass der Wert des Indikators nicht durch die Länge des Balken angegeben wird, sondern durch einen Schieber, welcher sich entlang der Bar bewegt.

**Diese Grafik erlaubt alle Datensammler.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_slider.jpg)

## Konfiguration

Die Grafik Slider enthält neben den Standardkonfigurationen noch die folgenden zusätzlichen Konfigurationsmöglichkeiten.

### Aussehen des Schiebers
```
Syntax: setslider:orientation:width:color

orientation: (top|t)|(left|l)|(bottom|b)(right|r)
width      : float
color      : color
```
Legt das Aussehen des Schiebers fest. Der Schieber ist der Teil welcher entlang der Bar läuft und so den Wert des Indikators angibt. Der erste Parameter "orientation" ist die Ausrichtung des Schiebers. Ist er links oder rechts von der Bar angeordnet ist die Darstellung der Bar vertikal. Ansonsten ist die Darstellung der Bar horizontal. Der zweite Parameter "width" legt die Dicke des Schiebers fest. Der Wert ist eine relative Angabe zur Länge der Bar. Zu guter letzt wird die Farbe festgelegt.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Slider