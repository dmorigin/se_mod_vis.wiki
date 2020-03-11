[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Grafiken

Eine Grafik ist ein Repräsentant einer Information. Egal welche Information man darstellen möchte, muss dafür eine Grafik ausgewählt werden. Wenn man z.B. den Inhalt eines Inventars darstellen möchte kann man dafür die Grafik "list" wählen. Dann wird der Inhalt des Inventars in Form einer Liste dargestellt. Dies gilt jedoch nicht nur für Informationen. Ganz egal was man auf einem Bildschirm anzeigen möchte, wird dafür eine Grafik verwendet. Es ist nicht zwingend nötig dass eine Grafik auch Informationen visualisiert.

## Grafiken und Daten

Alle Grafiken haben die Fähigkeit Daten dar zu stellen. Dazu ist es nötig der Grafik ihren [Datensammler](https://github.com/dmorigin/se_mod_vis/wiki/Datensammler) mit zu teilen. Dies wird über die Konfiguration "check" gemacht. Wichtig hierbei ist zu wissen, dass das Sammeln der Daten und die Darstellung dieser unabhängig voneinander ist. D.h. es ist möglich das ein Bildschirm aktualisiert wird, aber noch keine neuen Daten vorliegen. Für die aktualisierte Darstellung werden in diesem Fall die alten Daten verwendet. 

Dies hat einen Grund. Es ist möglich das eine Grafik animiert ist. Dies ist z.B. bei den Listen der Fall. In diesem Fall sollte die Animation relativ flüssig ablaufen. Für die Performance des Spiels ist es aber nicht gut wenn auch die Daten in einem kurzen Intervall aktualisiert werden. Daher ist es möglich die Intervalle für beide getrennt fest zu legen. Im Regelfall ist es aber nicht nötig einen Bildschirm öfter zu aktualisieren als die Daten.

Ein kleines Beispiel
```
display:0
refresh:2.0

graphic:list:items
check:inventory
dcrefresh:6.0
```
Damit das automatische Scrollen der Liste gut funktioniert wird das Intervall für die Darstellung auf 2sec festgelegt. Die Aktualisierung der Daten wird dabei auf 6.0sec gestellt. Um die Performance nicht zu stark zu belasten. Der Standardwert für die Aktualisierung der Daten liegt bei 5sec.

### Der optionale Parameter

Bei der Definition der [Vorlagen](https://github.com/dmorigin/se_mod_vis/wiki/Vorlagen) wurde die Syntax für die "graphic" Konfiguration erklärt. Dort wurde erwähnt das diese Konfiguration über optionale Parameter verfügen kann. In der Regel hat jede Grafik einen optionalen Parameter. Dieser gibt den Typ des Zugriffs auf die Daten an. Auf welche Arten auf die Daten zugegriffen werden kann hängt vom jeweiligen [Datensammler](https://github.com/dmorigin/se_mod_vis/wiki/Datensammler) ab.

Ein kleines Beispiel
```
display:0
graphic:list:items
check:inventory
```
In diesem Beispiel soll das Inventar geprüft werden und in einer Liste angezeigt werden. Durch den 2ten Parameter der Konfiguration "graphic" wurde der Wert "items" angegeben. D.h. das hier nicht die Inventare selbst aufgelistet werden sollen, sondern der Zugriff auf die Gegenstände in den Inventaren erfolgt.

## Positionierung und Größe

Ein Wort zur Positionierung und der Größenangaben. Es gibt zwei mögliche Wege wie man beide Angaben angeben kann. Zum einen absolut und zum anderen relativ.

Eine Absolute Angabe gibt den Wert in Pixel an. Wir erinnern uns an die Beschreibungen zu den [Bildschirmen](https://github.com/dmorigin/se_mod_vis/wiki/Bildschirme). Ein Bildschirm wird in SE in Form einer Textur dargestellt. Eine Textur ist am Ende nichts anderes als ein Bild. Wie z.B. ein JPG. Es hat eine Größe in Pixel. Übliche Größen sind z.B. 256x256 oder 512x512. Wie groß die Textur am Ende ist, hängt vom jeweiligen Block ab. Die Positions- und Größenangabe erfolgt als Vector mit 2 Achsen: X- und Y-Achse. Dabei ist die Koordinate 0,0 die obere linke Ecke. Bei einer Textur mit einer Größe von 512x512 ist die Koordinate 512,512 dann die untere rechte Ecke.

Eine Relative Angabe ist ein Wert zwischen 0.0 und 1.0. Dabei wird die endgültige Angabe erst ausgerechnet, wenn klar ist auf welchem Bildschirm das ganze dargestellt wird. Der Wert wird schlussendlich mit der Größe des Bildschirms multipliziert. Ansonsten folgt es den gleichen Regeln wie eine absolute Angabe.

### Ankerpunkt

Egal ob eine absolute oder relative Angabe. Die Position beschreibt immer die Mitte einer Grafik. D.h. die linke obere Ecke entspricht dem Wert: topleft=position-(size/2). Die untere rechte Ecke: btmright=position+(size/2). Wenn ihr also eine Grafik positioniert, beachtet bitte den definierten Ankerpunkt. Dieser gilt für alle Grafiken.

## Farben

Die Angabe der Vordergrundfarbe ist etwas speziell. Da jegliche Grafiken immer mit einem Farbverlauf arbeiten. Auch wenn man nur eine einzelne Farbe festlegt. Eine einzelne Farbe wird dabei an einen Indikator festgelegt. Damit einer Farbe genutzt wird, muss der Wert, welcher als Suchparameter angegeben wird, einen gewissen Schwellwert erreichen. Eine Farbe ist so lange gültig bis der Schwellwert entweder unterschritten wird oder ab ein höherwertiger Schwellwert erreicht wird. Ein kleines Beispiel:
```
graphic:text
# Red
gradient:0.0:255,0,0
# Yellow
gradient:0.2:255,255,0
# Green
gradient:0.5:0,255,0
```
Im Beispiel werden 3 Farben festgelegt. Die Farbe Rot ist solange gültig solange sich der Suchwert >= 0.0 || < 3.0 ist. Überschreitet der Suchwert den Wert von 3.0 so wird die Farbe Gelb gewählt. Ab einem Wert von 0.5 ist sie dann Grün.

Der Schwellwert kann auch negativ sein. Manche Datensammler können als Indikator auch einen negativen Wert liefern. An der Behandlung der Schwellwerte ändert sich dadurch nichts.

## Basis Konfigurationen

Jede Grafik kommt mit einem Set an grundlegenden Konfigurationen. Diese werden hier näher betrachtet. Jegliche weitere Konfigurationsmöglichkeiten oder Modifikationen werden dann später für bei der jeweiligen Grafik erörtert.

### Position
```
Syntax : position:coord:type
Default: 0.5,0.5:relative

coord: vec2
type : relative|r|absolute|a
```
Die Angabe wo die Grafik dargestellt werden soll. Der Wert für "coord" ist entweder eine absolute oder relative Koordinate. Bei einer absoluten ist die Angabe eine Pixel basierte Koordinate. Bei einer relativen Angabe ein Wert zwischen 0.0 und 1.0. Um welchen Typ es sich handelt wird mit dem Wert "type" festgelegt.

### Größe
```
Syntax : size:value:type
Default: 0.5,0.5:relative

value: vec2
type : relative|r|absolute|a
```
Legt die Größe der Grafik fest. Die Größe bildet den äußeren Rahmen einer Grafik. Jegliche Darstellungen werden innerhalb dieses Rahmens vorgenommen. Die Angabe kann wie bei der Position relativ oder absolut sein.

### Farbe
```
Syntax : color:value
Default: 255,255,255

value: color
```
Legt die Vordergrundfarbe fest. Dies ist mehr eine Vereinfachung für die Festlegung einer Farbe. Denn jegliche Farben werden über den Farbverlauf angegeben. Daher wird hier die Farbe festgelegt die ab dem Wert 0.0 gilt. **Wichtig** ein konfigurierter Farbverlauf wird dabei gelöscht!

### Farbverlauf
```
Syntax : gradient:threshold:color

threshold: float
color    : color
```
Jegliche Farben werden über den Farbverlauf festgelegt. Der Farbverlauf speichert dabei mehrere Farben in einer Liste die an einen Schwellwert gekoppelt sind. Es gilt dass eine Farbe so lange gültig ist bis der Wert den jeweilige Schwellwert unterschritten hat oder aber durch einen höherwertigeren Schwellwert ersetzt wird.

### Intervall für die Aktualisierung der Daten
```
Syntax : dcrefresh:value
Default: 5.0

value: float
```
Legt den Intervall fest in dem ein Datensammler seine Daten aktualisiert. Diese Konfiguration ist an sich nicht nötig fest zu legen. Es kann jedoch sein dass eine Grafik eine kleine Animation enthält. Wodurch das Aktualisierungsintervall für den Bildschirm verkürzt wird. In diesem Fall kann es nützlich sein den Intervall für die Aktualisierung der Daten separat festlegen zu können. Es wird generell nicht empfohlen den Intervall zu kurz zu halten. Je nach Art der Datenbeschaffung kann dies zu einem hohen negativen Einfluss auf die Performance führen.

### Festlegung der Datenerhebung
```
Syntax: check:name:blockname:group:(optional values)+

name     : string
blockname: string
group    : bool
```
Mit dieser Konfiguration wird festgelegt welchen Datensammler die Grafik für die Erhebung der Daten verwenden soll. Mit Wert "name" wird der Name des Datensammlers festgelegt. Welche Datensammler es gibt sowie nähere Informationen können [hier](https://github.com/dmorigin/se_mod_vis/wiki/Datensammler) nachgelesen werden. Mit dem Wert "blockname" wird festgelegt welche SE Blöcke für die Datenerhebung genutzt werden soll. Dieser Wert ist optional oder kann leer gelassen werden. Wird kein Blockname festgelegt werden alle passenden Blöcke für die Datenerhebung genutzt. Mit dem Wert "group" wird festgelegt ob der Wert "blockname" ein Gruppenname ist oder nicht. Ist der Wert "true" wird "blockname" als Gruppenname interpretiert.

Die Konfiguration kann weitere Werte enthalten. Diese sind abhängig vom jeweiligen Datensammler.

### Festlegung der Datenerhebung für Verbundene Grids
```
Syntax: checkremote:name:connector:blockname:group:(optional values)+
Note  : Verfügbar ab Version 0.40

name     : string
connector: string
blockname: string
group    : bool
```
Diese Konfiguration arbeitet exakt genau so wie die Konfiguration ```check```. Mit einem kleinen Unterschied. Alle weiteren Angaben beziehen sich auf das Grid welches über den Verbinder verbunden ist. Über den Parameter ```connector``` kann der Name des Verbinders angegeben werden, welcher überwacht werden soll. Sobald ein Grid sich mit diesem Verbinder verbindet oder sich von diesem löst, wird der Datensammler neu konstruiert um sich auf die Veränderungen einzustellen. Auf diese weise können Blöcke in einem anderen Grid gezielt überwacht werden.
Dies kann z.B. dann praktisch sein, wenn man an seiner Heimatbasis an einem Verbinder ein Raumschiff andockt und direkt am Dock sich z.B. die Treibstoffmenge anzeigen lassen möchte. Normalerweise müsste man dafür entweder außen am Raumschiff ein Bildschirm anbringen oder aber in das Raumschiff hinein gehen.

### Sichtbarkeit festlegen
```
Syntax : visibility:operator:threshold(:condition:operator:threshold)

visible   : bool
operator  : (equal|==)|(unequal|!=)|(less|<)|(greater|>)|(lessequal)|(<=)|(greaterequal)|(>=)
threashold: float
condition : (or|||)|(and|&&)
```
Mit dieser Konfiguration kann die Bedingung festgelegt werden ab wann eine Grafik angezeigt werden soll und wann nicht. Die Standardeinstellung sieht vor dass alle Grafiken dessen Indikator größer gleich -1.0 ist, angezeigt werden. Als Konfiguration sieht dies wie folgt aus:
```visibility:greaterequal:-1.0```
* **operator**: Legt fest auf welche weise der Indikator mit dem Schwellwert verglichen werden soll.
* **threshold**: Legt den Schwellwert fest.

An dieser Stelle muss etwas ausgeholt werden. Der Operator liefert als Ergebnis "Wahr" oder "Falsch". Immer dann, wenn der Operator "Wahr" liefert, wird der Eintrag angezeigt. Liefert der Operator dagegen "Falsch" zurück, so wird die Grafik nicht angezeigt. Dabei wird immer der Indikator (Wert zwischen -1.0 und +1.0) gegen den Schwellwert geprüft. D.h. der Indikator steht immer auf der linken Seite des Operators und der Schwellwert auf der rechten Seite. Ein paar Beispiele:
```
# Show entry if indicator is greater 0.2
visibility:greater:0.2

# Show entry if indicator is equal 0.0
visibility:equal:0.0

# Show entry if indicator is less 0.9
visibility:less:0.9
```

Ab Version 0.42 kann zusätzlich noch eine zweite Bedingung angegeben werden. Dabei kann zusätzlich angegeben werden in welcher Beziehung die beiden Bedingungen stehen. Dies erlaubt eine größere Variation bei der Anzeige. Ein paar Beispiele:
```
# Show entry if indicator is between 0.2 and 0.8
visibility:greater:0.2:and:less:0.8

# Show entry if indicator is outside 0.2 and 0.8
visibility:less:0.2:or:greater:0.8
```

Die Angabe der zweiten Bedienung ist stets optional!

## Verfügbare Grafiken

* [Test](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Test)
* [Text](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Text)
* [Icon](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Icon)
* [Bar](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Bar)
* [Slider](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Slider)
* [List](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-List)
* [Battery](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Battery)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Grafiken