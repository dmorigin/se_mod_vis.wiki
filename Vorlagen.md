[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Vorlagen

Vorlagen bilden das Herz für alle Darstellungen. Der Grundgedanke ist, das man Vorlagen erstellen kann um sie dann später für einen Bildschirm verwenden zu können. Dies ist immer dann Sinnvoll, wenn man Darstellungen mehrfach verwendet. Nutzt man hier das System der Vorlagen, brauch man nur die Vorlage ändern. Was dann einen Effekt auf alle Darstellungen hat, die diese Vorlage nutzen.

Hat man eine solche erstellt, ist es dennoch möglich die Vorlage zu modifizieren. So kann man z.B. Schriften oder Farben überschreiben oder weitere Grafiken hinzufügen. Nicht möglich ist es jedoch bestehende Grafiken, welche Teil einer Vorlage sind, zu verändern oder zu entfernen.


***
_**Hinweis:**_
Aktuell ist das System der Vorlagen nicht vollständig implementiert. Daher können derzeit keine eigenen Vorlagen erstellt werden. Es gibt lediglich einige Standardvorlagen welche genutzt werden können.
***

## Erstellen einer Vorlage

Dies ist recht einfach. Eine Vorlage, welche später genutzt werden kann, wird als Teil der Systemkonfiguration erstellt. Selektiere dazu deinen PB, welcher dieses Script ausführt und ergänze die Konfiguration mit der folgenden Zeile:

```
template:New Template
```

Danach kann die Vorlage konfiguriert werden, wie du es möchtest. Wenn du die Vorlage dann für einen Bildschirm verwenden möchtest, nutze dazu die Konfiguration: usetemplate.

```
display:0
usetemplate:New Template
```

Ab diesem Zeitpunkt wird die Vorlage "New Template" für den Bildschirm verwendet. Es ist auch möglich mehrere Vorlagen gleichzeitig zu verwenden. Beachte dabei aber, das jede Vorlage die Konfiguration der vorherigen Vorlage überschreibt sowie immer weiter zusätzliche Grafiken einfügt. Die Vorlagen werden in der Reihenfolge angewendet in der sie angegeben wurden.

```
display:0
usetemplate:Base
usetemplate:Title
```

Es wird erst die Vorlage "Base" angewendet und dann die Vorlage "Title".

## Standardvorlagen

Mit den Vorlagen kommen ein paar Standardvorlagen. Welche für die eigenen Darstellungen und Vorlagen genutzt werden können. Dies sind derzeit die folgenden:
```
Default_Base:
  font:debug:0.8:179,237,255
  alignment:left
  bgcolor:0,88,151

Default_BaseBlack:
  font:debug:0.8:255,255,255
  alignment:left
  bgcolor:0,0,0

Default_Transparent:
  font:debug:0.8:0,88,151
  bgcolor:0,0,0
```

## Konfigurationen

### Vorlage Anwenden
```
Syntax: usetemplate:name

name: string
```
Als Wert wird der Name einer bestehenden Vorlage erwartet. Ist der Name leer oder die Vorlage nicht existent wird ein Fehler ausgegeben.

### Aktualisierungsintervall 
```
Syntax : refresh:time
Default: 5.0

time: float
```
Gibt an in welchem Intervall ein Bildschirm erneuert werden soll. Die Angabe erfolgt als Fließkommazahl und gibt den Wert in Sekunden an. Ein Wert von 1.0 bedeutet daher 1sec. Es wird nicht empfohlen Werte unter 1sec an zu geben.

### Hintergrundfarbe
```
Syntax : bgcolor:color
Default: 0,88,151
```
Dies ist die Farbe des Hintergrundes, welche für den gesamten Bildschirm verwendet wird. Es kann hier auch ein Alpha Wert angegeben werden. Dieser wird jedoch ignoriert. Für transparente LCD's gilt das die Farbe Schwarz (0, 0, 0) für einen transparenten Hintergrund genommen wird. Jegliche andere Farben erzeugen eine Opake Darstellung des Hintergrundes.

### Schrift
```
Syntax : font:name:size:color
Default: Debug:0.8:179,237,255

name: string
size: float
color: color
```
Mit Hilfe dieser Angabe kann die generelle Schrift festgelegt werden, welche für die gesamte Vorlage gilt. Sofern für eine Grafik nicht etwas anderes angegeben wurde, wird diese Schrift verwendet.

### Schrift Ausrichtung
```
Syntax : alignment:value
Default: left

value: center|c|left|l|right|r
```
Legt die Ausrichtung der Schrift fest. Dies ist wichtig bei der Positionierung der Schrift. Ist die Ausrichtung zentriert wird die Schrift mittig an der angegebenen Position dargestellt. Bei einer linken Ausrichtung ist die Position der Beginn des Textes. Ist sie dagegen rechts ausgerichtet ist die Position das Ende des Textes.

### Beginn einer Grafik
```
Syntax: graphic:type:(options)+

type: string
```
Mit dieser Konfiguration wird eine neue Grafik gestartet. Welche Grafiken möglich kann in der Konfiguration über [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) nachgelesen werden. Es wird hier auch gleichzeitig ein neuer Block in der Hierarchie erzeugt. Da eine Grafik diverse weitere Konfigurationen enthalten kann. Der erste Wert "type" ist der Typ der Grafik.

Der Konfiguration können weitere Werte mitgegeben werden. Diese sind jedoch abhängig von der verwendeten Grafik.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Vorlagen