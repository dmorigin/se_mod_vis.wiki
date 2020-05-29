[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Systemkonfiguration

Die Systemkonfiguration bildet grundlegende Einstellungen ab, welche für das Script als ganzes gelten. Diese Konfiguration wird im Custom Data Feld des PB vorgenommen.

### Filter für Blöcke mit Bildschirmen
```
Syntax: displaytag:name
Default: "[VIS]"

name: string
```

Hier kann der Name festgelegt werden, anhand dessen das System nach verfügbaren Blöcken sucht. Es wird jeder Block aufgelistet welcher über min. einen Bildschirm verfügt. Enthält der Name eines solchen Blocks den hier angegebenen Wert wird er vom System verwendet.

### Neue Vorlage
```
Syntax: template:name

name: string
```

Mit dieser Konfiguration kann eine neue Vorlage erstellt werden, welche für einen Bildschirm verwendet werden kann. Als Wert wird der Name der [Vorlage](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen) erwartet. Diese Konfiguration startet einen neuen Block in der Hierarchie. In dieser sind alle Konfigurationen möglich welche eine [Vorlage](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen) erlaubt.


***
_**Hinweis**_
Die [Vorlagen](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen) sind derzeit nicht vollständig implementiert! Mehr dazu siehe einen Blick in die Dokumentation der [Vorlage](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen).
***

### Konsole
```
Syntax: console:name:index

name  : string
index : intenger
```
Mit Hilfe dieser Konfiguration können dies Ausgaben auf der Konsole zu einem anderen Bildschirm umgeleitet werden. Als Parameter wird der Name desjenigen Blocks erwartet der für die neue Ausgabe genutzt werden soll. Der zweite Parameter gibt den Index des jeweiligen LCD Panels an. Der Standardwert ist 0 (NULL).

***

### Korrektur des Sichtbaren Bereichs
```
Syntax: rtfixsize:typeid:index:size:position
Note  : Verfügbar ab v0.40

typeid  : string
index   : integer
size    : vec2
position: vec2
```
Mit Hilfe dieser Konfiguration ist es möglich den sichtbaren Bereich eines LCD Panels zu korrigieren. Der erste Parameter typeid gibt dabei die ID des Blocks an. Die ID besteht dabei aus zwei Teilen. Der erste Teil ist die Hauptgruppe und lautet in etwa so: ```MyObjectBuilder_TextPanel/```. Der zweite Teil ist die Untergruppe und beschreibt dabei den spezifischen Block. Z.B. ```LargeBlockCorner_LCD_1``` oder ```SmallBlockCorner_LCD_1```. Für die Adressierung eines spezifischen Blocks ist die Angabe beider ID's nötig. Im Beispiel also z.B. ```MyObjectBuilder_TextPanel/LargeBlockCorner_LCD_1``` oder ```MyObjectBuilder_TextPanel/SmallBlockCorner_LCD_1``` . Der zweite Parameter index gibt die ID des jeweiligen LCD Panels an. In der Regel ist dieser Wert 0 (NULL). Blöcke wie z.B. ein Cockpit verfügen jedoch über mehrere LCD Panels. Diese werden beginnend mit 0 (NULL) durchnummeriert. Der dritte Parameter gibt die Größe des sichtbaren Bereichs an. Es ist ein Vektor mit 2 Skalaren. Mit dem letzten Parameter wird die Position des sichtbaren Bereichs angelegt. Dieser Parameter kann auch weggelassen werden. In diesem Fall wird er auf den Wert 0,0 gesetzt. Er ist nur notwendig, wenn der Bereich nicht an der oberen linken Kante beginnt.

***
### Maximale Geschwindigkeit
```
Syntax : maxspeed:value
Note   : Verfügbar ab v0.42
Default: 100

value: float
```

Über diese Konfiguration kann die maximal mögliche Geschwindigkeit angegeben werden, welche Schiffe fliegen können. Der Standardwert ist 100m/s. Leider ist mir derzeit keine Möglichkeit bekannt diesen Wert automatisch zu ermitteln. Da es jedoch einige Speed Mods gibt, welche die maximale Geschwindigkeit anheben, wurde diese Konfiguration als Work around eingesetzt.

***
### Maximale Anzahl eines Gegenstandes
```
Syntax : itemamount:item:value
Note   : Verfügbar ab v0.42

item : string
value: int
```

Für die Anzeige eines Fortschrittsbalkens oder die Anzeige bei Listen bedarf es eines Maximalwertes. Gegenstände haben einen solchen nicht. Jedoch möchte man generell eine gewisse Menge an Material auf Lager haben. Damit dies nicht jedes mal einzeln festgelegt werden muss, gibt es einen Standardwert für diese Gegenstände, oder deren Gruppen. Mit Hilfe dieser Konfiguration kann genau dieser Standardwert verändert werden.

Sofern nicht bei der ```check``` Konfiguration beim Datensammler ```inventory``` etwas anderes angegeben wurde, wird immer genau dieser Wert herangezogen.

Mit dem ersten Parameter ```item``` wird der Name des jeweiligen Gegenstandes erwartet. Eine Liste möglicher Gegenstände kann [hier](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons) eingesehen werden. Es kann sowohl ein einzelner Gegenstand angegeben werden als auch eine Gruppe. Der zweite Parameter ```value``` gibt die Menge an, welches als Maximalwert herangezogen werden soll.

Einige Beispiele:
```
# Change Default for all Components
itemamount:Component/:4000

# Change Default for uranium
itemamount:Ingot/Uranium:2000
```

_**Hinweis:**_
Es ist nicht notwendig den Präfix ```MyObjectBuilder_``` anzugeben.

***
### Intervall für die Rekonstruktion der Datensammler
```
Syntax : recointerval:seconds
Note   : Verfügbar ab v0.52c

seconds : float
```

Die Rekonstruktion der Datensammler wird in Intervallen ausgeführt. Es sorgt dafür dass das Script auf Veränderungen reagieren kann. Dies kann z.B. sein wenn man einen entsprechenden Block hinzugefügt hat, oder aber auch ein Block durch Beschuss zerstört wurde. Mit Hilfe dieser Konfiguration kann die Zeitspanne festgelegt werden, ab dem eine solche Rekonstruktion für die Datensammler erfolgen soll. Der Standardwert liegt bei 30sec. Ein kürzeres Intervall sorgt für eine schnellere Reaktion auf Veränderungen. Jedoch auch für eine höhere Belastung. Ein größerer Abstand sorgt für weniger Belastung, jedoch dauert es länger bis das Script Veränderungen bemerkt.

***
### Custom Data Feld mit anderem Mod/Script teilen
```
Syntax : shareconfig:value
Note   : Verfügbar ab v0.60

value  : true|false
```
Einige Mods oder Scripte benutzen das Custom Data Feld ebenfalls. In diesem Fall kann man diesem Script mitteilen das dies so ist. Setzt man den Wert auf ```true``` so geht das Script davon aus, dass noch eine andere Konfiguration enthalten ist. D.h. dass die Konfiguration dieses Scripts eingeklammert werden muss. Dies erfolgt mit den Zeilen ```---//VIS``` und ```---```. Ein Beispiel:

```
# VIS Start config
---//VIS
display:0

graphic:text
font:DEBUG:0:0,0,0
alignment:center
text:Hello World

# VIS configuration ends here
---
```

Alle Angaben außerhalb der beiden Zeilen ```---//VIS``` und ```---``` werden vollständig ignoriert. Diese Konfiguration hat allerdings keinen Effekt auf das Custom Data Feld des Programmierbaren Blocks welches dieses Script ausführt.

***
### Block konfigurieren
```
Syntax : blockconfig:block
Syntax : blockend
Note   : Verfügbar ab v0.60

block  : string
```

Mit Version v0.60 ist es möglich die Konfiguration eines LCD Bildschirms direkt in das ```Custom Data``` Feld des programmierbaren Blocks zu platzieren. Dies kann nötig sein, wenn ein anderes Script oder Mod mit diesem Script kollidiert. Diese Konfiguration wird mit ```blockconfig``` eingeleitet. Als Parameter wird der Name des Blocks erwartet welcher konfiguriert werden soll. Ab der nächsten Zeile wird dann dieser Block ganz normal konfiguriert als wenn man die Konfiguration in das ```Custom Data``` Feld des jeweiligen Blocks hineinschreiben würde. Um die Konfiguration abzuschließen muss das ganze mit ```blockend``` abgeschlossen werden.

Ein kleines Beispiel:
```
blockconfig:Fighter Cockpit
display:0
graphic:text
font:DEBUG:0.8:0,0,0
alignment:center
text:Hello World
blockend
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Systemkonfiguration