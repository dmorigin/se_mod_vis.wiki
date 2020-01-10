[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Ein erster Start

Ihr wollt gleich los legen? Dann seit ihr hier genau richtig. Trotz der vielen Möglichkeiten ist das alles gar nicht so kompliziert. Als erstes braucht ihr natürlich einen programmierbaren Block und eine Anzeige. Das Script sucht intern nach allen Blöcken die über Anzeigen verfügen. Wenn ein solcher Block gefunden wurde prüft es nach ob der Tag "[VIS]" im Namen des Blocks enthalten ist. Ist dem so, wird es für die Anzeige konfiguriert. Nun könnt ihr die Anzeige konfigurieren und schon wird etwas angezeigt. Als Beispiel lassen wir uns ein "Hello World!" anzeigen.

Los gehts!

### Schritt 1: Einrichten des Programmierbaren Blocks

Als erstes abonniert das Script im Steam Workshop (click). Dann platziert einen programmierbaren Block. Drückt auf "Edit" dann auf "Browse Scripts" und sucht nach "Visual Information System". Selektiert es und drückt auf "Copy to Editor". Bestätigt das ganze mit "OK" und schon startet das Script. In der Anzeige des programmierbaren Blocks sollte sich nun etwas tun. Diese Anzeige wird als Konsole genutzt. Wenn keine rote Einträge zu sehen sind, sollte alles klar sein.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_01.jpg)
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_02.jpg)
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_03.jpg)
### Schritt 2: Bekanntmachung der Anzeige

Nun braucht ihr eine Anzeig, auf der ihr eure Informationen anzeigen wollt. Bei mir heißt diese Anzeige "LCD Panel 1". Das Script sucht nach Blöcken mit verfügbaren Anzeigen und dem Tag "[VIS]". Benennt eure Anzeige als um in "LCD Panel 1 [VIS]". Wechselt zu eurem programmierbaren Block und drückt einmal auf "Recompile". Damit das Script neu startet.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_04.jpg)

_**Hinweis:**_
Das Script liest die Konfigurationen nicht automatisch neu ein. Da das auslesen und verarbeiten dieser einen recht großen Einfluss auf die Performance des Spielt hat. Wenn ihr also etwas ändert, drückt einmal auf "Recompile".

In der Konsole taucht nun eure Anzeige auf: "Provider[LCD Panel 1 [VIS]] settings read". Das Script hat damit die Anzeige erkannt. Die Anzeige, zeigt allerdings noch nichts an. Denn wir haben noch nichts konfiguriert. Das machen wir im nächsten Schritt.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_05.jpg)

### Schritt 3: Einrichten der Anzeige

Als nächstes müssen wir dem Script nun mitteilen welche Anzeige wird im jeweiligen Block verwenden wollen. Einige Blöcke haben mehrere Anzeigen, welche über einen Index adressiert werden können. Der Index startet immer mit 0 (NULL). Daher ist der Standardwert hier auch "0". Selektiert in der Blockliste nun eure Anzeige und drückt auf "Custom Data". Dort tragt ihr nun die folgenden Zeilen ein:
```
display:0

graphic:text
alignment:center
text:Hello World!
```
Danach ein Click auf "Recompile" und schon gibt es eine Anzeige. Nun haben wir unser "Hello World!" auf der Anzeige. Gratulation! Du hast soeben deine erste Anzeige erstellt. Jegliche Anzeigen funktionieren nach dem gleichen Prinzip.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_06.jpg)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Ein erster Start