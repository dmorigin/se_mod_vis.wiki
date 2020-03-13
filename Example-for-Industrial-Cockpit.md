In diesem kleinen Beispiel werden die Monitore des Industrial Cockpit konfiguriert. Ausgangspunkt ist ein kleines Bohrschiff. Es kann jedoch auch auf andere Schiff angewendet werden. Das Cockpit besitzt insgesamt 4 Monitore. Drei oben und ein zentrales unten. Und so soll das ganze dann aussehen.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_drill_ship.jpg)

In diesem Fall gibt es 2 Aspekte, auf die ich hier eingehen möchte. Zum einen der Umzug der Ausgabe der Konsole und zum anderen die Nutzung der Gebogenen Fortschrittsbalken sowie die Nutzung der ```visibility``` Konfiguration.

#### Die Konsole

Da wir mit einem festen Block arbeiten und das Cockpit nicht aus mehreren Blöcken frei zusammen bauen, gibt es auch immer ein Problem mit der Ausgabe von Scripten. In der Regel wird dies dadurch gelöst dass man vor das Cockpit noch weitere Blöcke setzt an die dann LCD Panels oder programmierbare Blöcke montiert werden. Normalerweise benutzt das VIS den Monitor des programmierbaren Blocks für die Ausgabe der Konsole. Dies ist in diesem Fall jedoch nicht praktisch. Daher leiten wir die Ausgabe auf einen anderen Monitor um.

Dies ist eine [Systemkonfiguration](https://github.com/dmorigin/se_mod_vis/wiki/System-configuration#console) und wird daher nicht beim jeweiligen Monitor getätigt sondern beim programmierbaren Block selbst. Mit Hilfe der Konfiguration ```console``` können wir dem Script einen alternativen Monitor mitteilen.

Selektiert daher euren programmierbaren Block, auf dem das Script läuft, und öffnet das **Custom Data** Feld. Fügt dann die folgende Zeile hinzu:
```
console:Cockpit [VIS-DS02]:0
```
Der erste Parameter gibt den Namen des Blocks an der den Monitor enthält. Der zweite Parameter ist der Index des jeweiligen Monitors. Dies ist notwendig, da ein Block auch über mehrere Monitore verfügt. In diesem Fall ist es der erste Monitor mit dem Index 0 (NULL).

#### Die Ausgabe