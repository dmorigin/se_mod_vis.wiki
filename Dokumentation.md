[Home](https://github.com/dmorigin/se_mod_vis/wiki) > Dokumentation

## Was ist das VIS?

Das VIS ist ein Script welches es dir ermöglicht gesammelte Informationen auf einem Bildschirm im Spiel grafisch darzustellen. Dabei kann die Art der grafischen Darstellung unabhängig von der Datenquelle variieren. Wann immer man sich z.B. den Inhalt des Inventars oder den Füllgrad des Sauerstoff Tanks anzeigen lassen möchte, kann man dieses Script dafür verwenden.

## Grundlegendes Verständnis

Um mit dem Script korrekt umgehen zu können, möchte ich vorab ein paar Dinge erwähnen. Zum einen ist das Script um die Verarbeitung von Jobs aufgebaut. Jede Aktion die erzeugt wird, erzeugt gleichzeitig auch einen Job. Dabei kann immer nur ein Job in einem Frame gleichzeitig ausgeführt werden. Es kann vorkommen dass ein Job mehrere Frames benötigt bis er vollständig abgearbeitet ist. Dies soll die Auswirkungen auf das Spiel so gering wie möglich halten. Dies hat auch zur Folge dass immer nur ein Bildschirm gleichzeitig aktualisiert werden kann. Somit hat zwar die Anzahl an verwendeten Bildschirmen keinen Einfluss auf die FPS, aber je mehr Bildschirme verwendet werden, desto länger dauert es bis alle aktualisiert wurden.

## Inhalte

* [Ein erster Start](https://github.com/dmorigin/se_mod_vis/wiki/Ein-erster-Start)
* [Grundlagen der Konfiguration und Syntax](https://github.com/dmorigin/se_mod_vis/wiki/Grundlagen-der-Konfiguration-und-Syntax)
* [Datentypen in der Konfiguration](https://github.com/dmorigin/se_mod_vis/wiki/Datentypen-in-der-Konfiguration)
* [Systemkonfiguration](https://github.com/dmorigin/se_mod_vis/wiki/Systemkonfiguration)
* [Vorlagen](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen)
* [Bildschirme](https://github.com/dmorigin/se_mod_vis/wiki/Bildschirme)
* [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken)
* [Datensammler](https://github.com/dmorigin/se_mod_vis/wiki/Datensammler)