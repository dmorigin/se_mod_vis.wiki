[Zurück zur Übersicht](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation)

Die Systemkonfiguration bildet grundlegende Einstellungen ab, welche für das Script als ganzes gelten. Diese Konfiguration wird im Custom Data Feld des PB vorgenommen.

### Konfiguration: Filter für Anzeigen
> Syntax: displaytag:string
>
> Standardwert: "[VIS]"

Hier kann der Name festgelegt werden, anhand dessen das System nach verfügbaren Blöcken sucht. Es wird jeder Block aufgelistet welcher über min. eine Anzeige verfügt. Enthält ein solcher Block den hier angegebenen Wert wird er vom System verwendet.

### Konfiguration: Neue Vorlage
> Syntax: template:string

Mit dieser Konfiguration kann eine neue Vorlage erstellt werden, welche für eine Anzeige verwendet werden kann. Als Wert wird der Name der Vorlage erwartet. Diese Konfiguration startet einen neuen Block in der Hierarchie. In diesem sind alle Konfigurationen erlaubt, welche auch unterhalb der Anzeigenkonfiguration erlaubt sind.

_**Hinweis**_
Die Vorlagen sind derzeit nicht vollständig implementiert!

[Zurück zur Übersicht](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation)