[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Battery

Diese Grafik ist sehr speziell. Sie stellt den aktuellen Status der Batterien dar. Sie ist deshalb speziell da sie nur einen Datensammler gestattet und dies ist der Datensammler "battery". Die Grafik greift hier auf den Datenbestand direkt zu um alles korrekt anzeigen zu können. Die Darstellung erfolgt as eine Matrix in der jegliche Batterien einzeln dargestellt werden die angegeben wurden.

**Diese Grafik erlaubt nur den Datensammler "battery".**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_battery.jpg)

## Konfiguration

Die Grafik Battery enthält neben den Standardkonfigurationen noch die folgenden zusätzlichen Konfigurationsmöglichkeiten.

### Anzahl an Spalten
```
Syntax : cols:value
Default: 0

value: int
```
Gibt die Anzahl an Spalten an, die für die Darstellung genutzt werden soll. Ist der Wert 0 (NULL) wird der Wert automatisch ermittelt.

### Anzahl an Zeilen
```
Syntax : rows:value
Default: 0

value: int
```
Gibt die Anzahl an Zeilen an, die für die Darstellung genutzt werden soll. Ist der Wert 0 (NULL) wird der Wert automatisch ermittelt.

### Abstand
```
Syntax : margin:value
Default: 4.0

value: float
```
Gibt den Abstand zwischen den einzelnen Batterien an. Der Wert wird in Pixeln angegeben.

### Farben
```
Syntax : batterycolors:group:(group colors)+

group: string
```
Hierüber können die Farben eingestellt werden, die genutzt werden sollen. Es gibt mehrere Gruppen von Farben. Welche Gruppe man einstellen möchte wird über den ersten Parameter "group" festgelegt. Danach kommen die Farben für diese Gruppe. Die folgenden Gruppen gibt es:
* **onoff**: Legt die Farbe des Rahmens fest, wenn die Batterie ausgeschaltet ist. ```batterycolor:onoff:255,0,0```
* **charging**: Legt die Farbe fest, welche für den Rahmen genutzt wird um anzuzeigen ob aus einer Batterie derzeit mehr Energie entnommen wird als rein geht. Die erste Farbe wird genutzt wenn die Batterie sich derzeit entlädt und die zweite wenn sie gerade aufgeladen wird. ```batterycolor:charging:255,0,0:0,255,0```
* **mode**: Legt die beiden Farben fest die für den Rahmen und das Symbol genutzt werden sollen die Angeben ob die jeweilige Batterie auf "Aufladen" oder "Entladen" eingestellt ist. Die erste Farbe wird für das "Aufladen" genutzt und die zweite für das "Endladen". ```batterycolor:mode:254,69,7:0,0,255```
* **bar**: Legt den Farbverlauf fest, welcher für die Anzeige des Ladezustandes genutzt wird. Es werden zwei Farben erwartet. Die erste Farbe legt den Ladezustand 0 (Entladen) fest. Die zweite Farbe gibt den Ladezustand 1 (Aufgeladen) an. ```batterycolor:bar:255,0,0:0,255,0```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Battery