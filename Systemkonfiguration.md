[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Systemkonfiguration

Die Systemkonfiguration bildet grundlegende Einstellungen ab, welche für das Script als ganzes gelten. Diese Konfiguration wird im Custom Data Feld des PB vorgenommen.

### Konfiguration: Filter für Blöcke mit Bildschirmen
```
Syntax: displaytag:name
Default: "[VIS]"

name: string
```

Hier kann der Name festgelegt werden, anhand dessen das System nach verfügbaren Blöcken sucht. Es wird jeder Block aufgelistet welcher über min. einen Bildschirm verfügt. Enthält der Name eines solchen Blocks den hier angegebenen Wert wird er vom System verwendet.

### Konfiguration: Neue Vorlage
```
Syntax: template:name

name: string
```

Mit dieser Konfiguration kann eine neue Vorlage erstellt werden, welche für einen Bildschirm verwendet werden kann. Als Wert wird der Name der [Vorlage](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen) erwartet. Diese Konfiguration startet einen neuen Block in der Hierarchie. In dieser sind alle Konfigurationen möglich welche eine [Vorlage](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen) erlaubt.


***
_**Hinweis**_
Die [Vorlagen](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen) sind derzeit nicht vollständig implementiert! Mehr dazu siehe einen Blick in die Dokumentation der [Vorlage](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen).
***

### Konfiguration: Konsole
```
Syntax: console:name

name: string
```

Mit Hilfe dieser Konfiguration können dies Ausgaben auf der Konsole zu einem anderen Bildschirm umgeleitet werden. Als Parameter wird der Name desjenigen Blocks erwartet der für die neue Ausgabe genutzt werden soll.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Systemkonfiguration