[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Ein erster Start

Ihr wollt gleich los legen? Dann seit ihr hier genau richtig. Trotz der vielen Möglichkeiten ist das alles gar nicht so kompliziert. Als erstes braucht ihr natürlich einen programmierbaren Block und einen Bildschirm. Das Script sucht intern nach allen Blöcken die über Bildschirme verfügen. Wenn ein solcher Block gefunden wurde prüft es nach ob der Tag "[VIS]" im Namen des Blocks enthalten ist. Ist dem so, wird es für die Anzeige konfiguriert. Nun könnt ihr den Bildschirm konfigurieren und schon wird etwas angezeigt. Als Beispiel lassen wir uns ein "Hello World!" anzeigen.

Los gehts!

### Schritt 1: Einrichten des Programmierbaren Blocks

Als erstes abonniert das Script im Steam Workshop ( [click](https://steamcommunity.com/sharedfiles/filedetails/?id=1984514349&tscn=1580932022]) ). Dann platziert einen programmierbaren Block. Drückt auf "Edit" dann auf "Browse Scripts" und sucht nach "Visual Information System". Selektiert es und drückt auf "Copy to Editor". Bestätigt das ganze mit "OK" und schon startet das Script. Auf dem Bildschirm des programmierbaren Blocks sollte sich nun etwas tun. Dieser Bildschirm wird als Konsole genutzt. Wenn keine rote Einträge zu sehen sind, sollte alles klar sein.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_01.jpg)
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_02.jpg)
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_03.jpg)
### Schritt 2: Bekanntmachung der Anzeige

Nun braucht ihr einen Bildschirm, auf dem ihr eure Informationen anzeigen wollt. Bei mir heißt dieser Bildschirm "LCD Panel 1". Das Script sucht nach Blöcken mit verfügbaren Bildschirmen und dem Tag "[VIS]". Benennt euren Bildschirm also um in "LCD Panel 1 [VIS]". Wechselt zu eurem programmierbaren Block und drückt einmal auf "Recompile". Damit das Script neu startet.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_04.jpg)

_**Hinweis:**_
Das Script liest die Konfigurationen nicht automatisch neu ein. Da das auslesen und verarbeiten dieser einen recht großen Einfluss auf die Performance des Spielt hat. Wenn ihr also etwas ändert, drückt einmal auf "Recompile".

In der Konsole taucht nun euer Bildschirm auf: "Provider[LCD Panel 1 [VIS]] settings read". Das Script hat damit den Bildschirm erkannt. Der Bildschirm zeigt allerdings noch nichts an. Denn wir haben noch nichts konfiguriert. Das machen wir im nächsten Schritt.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_05.jpg)

### Schritt 3: Einrichten des Bildschirms

Als nächstes müssen wir dem Script nun mitteilen welchen Bildschirm wird im jeweiligen Block verwenden wollen. Einige Blöcke haben mehrere Bildschirme, welche über einen Index adressiert werden können. Der Index startet immer mit 0 (NULL). Daher ist der Standardwert hier auch "0". Selektiert in der Blockliste nun euren Bildschirm und drückt auf "Custom Data". Dort tragt ihr nun die folgenden Zeilen ein:
```
display:0

graphic:text
alignment:center
text:Hello World!
```
Danach ein Click auf "Recompile" und schon gibt es eine Anzeige. Nun haben wir unser "Hello World!" auf dem Bildschirm. Gratulation! Du hast soeben deine erste Anzeige erstellt. Jegliche Anzeigen funktionieren nach dem gleichen Prinzip.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_06.jpg)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Ein erster Start