[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Bildschirme

Ein Bildschirm wird als virtueller Bildschirm angesehen. Alle Grafiken werden auf diesen virtuellen Bildschirm angezeigt, nicht jedoch auf das tatsächlich vorliegende. Dies erlaubt es uns mehrere Bildschirme zu einer Gruppe zusammen zu fassen. Womit alle Grafiken dann über alle Bildschirme, welche sich in der Gruppe befinden, ausgedehnt werden können. Es wird daher immer von einem Virtuellen Bildschirm und einem Physikalischen Bildschirm gesprochen.

## Bildschirme in SE

Bildschirme werden als Textur implementiert. Ein Bildschirm, welchen man im Spiel sieht, ist ein Grafikmodell auf dem an einer Stelle eine Textur gelegt wird, welche den Inhalt enthält den man festgelegt hat. Dabei gilt das ein Block auch über mehrere Bildschirme verfügen kann. Für die Verwaltung enthält ein solcher Block einen SurfaceProvider. Die einzelnen Bildschirme kann man sich über den SurfaceProvider besorgen. Adressiert werden die einzelnen Bildschirme über einen Index. Der erste Bildschirm hat den Index 0 (NULL). Jeder weitere Bildschirm hat einen Index > 0.

## Gruppieren von Bildschirmen

Es ist möglich mehrere Bildschirme zu einem großen Bildschirm zu verbinden. Damit dies funktioniert ist es nötig eine Bedingung zu beachten. Alle einzelnen Bildschirme müssen identisch sein. Generell ist es zwar möglich Bildschirme zu mischen. Jedoch kann dies zu unvorhersehbaren Effekten führen. Generell ist es wichtig das die gruppierten Bildschirme die gleiche Darstellungsfläche enthalten. Wenn zwei unterschiedliche Blöcke identische Einstellungen für den Bildschirm vorweisen, können diese durchaus zusammen als ein großen Bildschirm fungieren.

Gruppiert werden können die Bildschirme in dem man sie einer Gruppe zuweist. Eine Gruppe besteht lediglich aus einem Namen. Der erste Bildschirm den das System sieht und eine Gruppe enthält erstellt auch gleichzeitig diese Gruppe. Alle weiteren Bildschirme mit gleichem Gruppennamen werden dann dieser hinzugefügt.

Als letzte Angabe muss dem System noch mitgeteilt werden wo sich der einzelne Bildschirm innerhalb der Gruppe befindet. Dies wird durch die Angabe eines Vektor (x,y) vorgenommen. Dabei gilt, das die Koordinate 0,0 die linke obere Ecke ist. Die Gruppe wird dann in Richtung rechts unten aufgespant.

Ein paar kleine Beispiele
```
# Display group with 2 panels

# First block
display:0:TwoLCDs:0,0

# Second block
display:0:TwoLCDs:1,0
```
In diesem Bildschirm werden zwei Bildschirme nebeneinander angeordnet. Der zweite ist dabei recht neben dem ersten.

```
# Display group with 4 panels

#First block
display:0:FourLCDs:0,0

# Second block
display:0:FourLCDs:0,1

# Thrid block
display:0:FourLCDs:1,0

# Fourth block
display:0:FourLCDs:1,1
```
Hier werden 4 Bildschirme zu einer Gruppe zusammen gefasst. Dabei werden die Bildschirme in zwei Reihen mit jeweils zwei Bildschirme nebeneinander angeordnet.

## Konfiguration

### Erstellen eines Bildschirms
```
Syntax: display:index:group:position

index   : int
group   : string (optional)
position: vec2 (optional)
```

Mit Hilfe dieser Konfiguration wird ein Bildschirm für die Darstellung von Grafiken vorbereitet. Jegliche Grafiken können immer nur unterhalb dieser Konfiguration konfiguriert werden. Somit erzeugt diese Konfiguration einen neuen Block in der Hierarchie. Als "index" muss hier die Nummer des Bildschirms angegeben werden den du verwenden möchtest. Der Standardwert ist 0. Da jeder Block der einen SurfaceProvider enthält auch immer min. einen Bildschirm enthält. Die beiden anderen Parameter sind optional und nur nötig wenn man mehrere Bildschirme gruppieren möchte.

Möchte man Bildschirme Gruppieren muss für "group" der Name der Gruppe angegeben werden. Die relative Position des Bildschirmes innerhalb der Gruppe wird über "position" angegeben. _Bitte hier nur Ganzzahlen verwenden!_

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Bildschirme