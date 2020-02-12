Im folgenden möchte ich eine Möglichkeit aufzeigen wie man z.B. eine Übersicht über die Lebenserhaltung erstellt. Zuerst einmal muss man sich wie immer Gedanken darüber machen was man dafür braucht. Zum einen wird Eis benötigt. Wir sollten also eine Anzeige für Eis haben. Der nächste Schritt ist der Vorrat an vorhandenem Sauerstoff. Als nächstes ist eine Übersicht Hilfreich über den Status der einzelnen Ventilatoren, die die jeweiligen Räume mit frischer Luft versorgen. All dass wollen wir nun in eine Anzeige bringen. Die im dann in etwa so aus sieht:

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/howto_lifesystem.jpg)

### Schritt 1
Wir verwenden hier ein transparentes LCD Panel. Dafür habe ich bereits eine kleine Vorlage erstellt:
```Default_Transparent```. Alle weiteren Einstellungen hängen daher von dieser Vorlage ab. Beginnen wir mit der Überschrift:
```
graphic:text
position:0.5,0.04:r
size:1.0,0.08:r
alignment:c
text:Life System
```
Wir platzieren den Titel am oberen Rand, mittig. Die Position wird dabei auf der X-Achse auf 0.5 gestellt. Was exakt der Mitte auf dieser Achse entspricht. Die Ausrichtung der Schrift wird passend dazu auf ```c``` oder auch ```center``` gestellt. Somit ist unser Titel schön mittig ausgerichtet.

### Schritt 2
Schritt zwei ist die Anzeige des verfügbaren Sauerstoffs. Dazu überwachen wir die Sauerstofftanks. Die Anzeige selbst erfolgt über eine Fortschrittsanzeige die wir vertikal ausrichten.
```
# Oxygen capacity
graphic:bar:capacity
position:0.1,0.5:r
size:0.1,0.7:r
check:oxygen
style:tiles:true:20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:IconOxygen
color:0,88,151
```
Als erstes wird die Fortschrittsanzeige erstellt. Als Schnittstelle wählen wir ```capacity```. Da wir den aktuellen Füllgrad haben wollen. Zu prüfen sind die Sauerstofftanks. Daher wählen wir hier für die Konfiguration ```check``` den Wert ```oxygen```. Weitere Angaben sind nicht nötig. Als nächstes wird nur noch das Aussehen der Grafik bestimmt. Als nächstes positionieren wir unter der Fortschrittsanzeige noch ein Symbol, damit wir auch Wissen was hier angezeigt werden soll. Dabei ist das Symbol ```IconOxygen``` Teil der verfügbaren Symbole die mit SE mitgeliefert werden.

### Schritt 3
Als nächstes kommt die Anzeige für die verfügbare Menge an Eis. Ich möchte dabei nur die Menge an Eis haben, welche sich auch in den Generatoren befindet. Daher wird hier selektiert.
```
# Ice capacity
graphic:bar:capacity
position:0.25,0.5:r
size:0.1,0.7:r
check:inventory:[FSP-301] H2O Systems:true:ice
style:tiles:true:20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.25,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Ore/Ice
color:0,88,151
```
Die Darstellung erfolgt ebenfalls über eine Fortschrittsanzeige. Eis wird in SE als Gegenstand behandelt, welcher sich in einem Inventar befindet. Deswegen verfügen Generatoren über ein Inventar. Sie ziehen das Eis aus einem Container und schieben es in ihr eigenes Inventar. Von wo aus es dann verarbeitet wird. Daher verwenden wir als Datensammler auch ```inventory```. Im Beispiel sind alle Komponenten die damit zusammen hängen in der Gruppe ```[FSP-301] H2O Systems``` zusammengefasst. Zusätzlich setzen wir noch den Filter ```ice```. Dies sorgt dafür dass alle Inventare die kein Eis beherbergen können aussortiert werden.

Zu guter letzt kommt noch ein Symbol unter die Fortschrittsanzeige. In diesem Fall gibt es für das Symbol jedoch kein explizites Symbol mit einem Namen wie in Schritt zwei. Wir müssen das Symbol für Eis direkt angeben. Daher ist hier die Angabe ```MyObjectBuilder_Ore/Ice```. In meinem verwendeten Spielstand sind die ganzen Symbole für die verfügbaren Gegenstände zugreifbar. Es kann sein, dass dies bei euch nicht funktioniert. In diesem Fall müsstet ihr es durch z.B. einen Text ersetzen.

### Schritt 4
Als nächstes möchte ich noch eine kleine Anzeige über die Generatoren und die Menge an Eis in Zahlen haben. Und dies sieht wie folgt aus.
```
# Some text informations
graphic:text:on
position:0.99,0.21:r
font::0.8:0,88,151
check:inventory:[FSP-301] H2O Systems:true:ice
alignment:right
text:%blockcount%
text:%on%
text:%currentitems%

graphic:text
position:0.5,0.21:r
font::0.8:0,88,151
alignment:left
text:Generators
text:Online
text:Ice Amount
```
Für eine Textanzeige müssen wir die Grafik ```text``` verwenden. Diese hat eine kleine Besonderheit. Denn sie unterstützt Variablen. Eine Variable wird mit dem Prozentzeichen '%' eingeklammert. Welche Variablen verfügbar sind, hängt vom jeweiligen Datensammler ab, den ihr gewählt habt. Hier wird die Anzeige in drei Zeilen angegeben, mit einer festen Schriftgröße. D.h. wir verwenden hier nicht die ```size``` Konfiguration. An dieser Stelle möchte ich euch auf die Ausrichtung des Textes aufmerksam machen. In der ersten Zeile wird die Variable ```%blockcount%``` verwendet. Diese ist eine allgemeine Variable und daher immer verfügbar. Sie speichert wie viele Blöcke gefunden werden. Ich nutze dabei als Filter das Inventar wie in Schritt drei. Dies hat keinen Einfluss auf die Leistung. Da Datensammler gleichen Typs und gleicher Einstellung nicht mehrfach erzeugt werden. Die zweite Variable ist ```%on%```. Sie speichert wie viele Generatoren gerade eingeschaltet sind. Und zu guter letzt die dritte Variable. In ```%currentitems%``` wird abgelegt wie viele Gegenstände sich in den Inventaren befinden. Daher ist die Angabe ```ice``` bei der Konfiguration wichtig. Da sie nicht nur als Filter für die verfügbaren Inventare fungiert, sondern zeitgleich auch einen Filter setzt für die Gegenstände welche man überwachen möchte.

### Schritt 5
Im letzten Schritt geht es um die Lüfter. Ich hätte gern eine Anzeige über den Status der Lüfter. Denn sie liefern einem den Hinweis ob ein Raum belüftet werden kann, oder nicht. Und wenn ja, wie ist der Stand der Belüftung. Die Anzeige erfolgt hier in Prozent.

```
# Airvent status
graphic:text
...

graphic:icon:
...

graphic:list:oxygenlevel
position:0.67,0.675:r
size:0.66,0.58:r
check:airvent
text:true:minvalue
setline:2:12
autoscroll:true:12
gradient:0.0:255,0,0
gradient:0.2:255,150,0
gradient:0.4:255,255,0
gradient:0.7:0,255,0
```
Betrachtet wird hier nur die letzte der drei Grafiken. Da die anderen beiden lediglich einfache statische Elemente sind. Für die Anzeige nutzen wir hier eine Liste. Das macht uns die Sache einfacher als jeden Lüfter einzeln zu platzieren. Als Schnittstelle nehmen wir ```oxygenlevel```. Denn wir wollen den aktuellen Status über die Atmosphäre in den Räumen. Für Lüfter gibt es einen eigenen Datensammler ```airvent```. Diese wollen wir prüfen. Und wir wollen alle. Daher keine weitere Selektierung. Es reicht wenn wir eine reine Textanzeige haben. Allerdings mit einem kleinen Zusatz. Normalerweise wird immer der aktuelle Stand angezeigt sowie der Maximalwert. Das macht hier aber keinen Sinn. Es reicht wenn wir nur den aktuellen Wert sehen. Da der Maximalwert immer 100% ist. Daher gibt es hier den Zusatz ```minvalue``` (Sieht Hinweis!).

Die Anzahl an Zeilen, welche Zeitgleich sichtbar sind wird auf 12 gesetzt und der Abstand zwischen den Zeilen auf 2. Man kann diese Angabe auch weglassen. Ich habe mich allerdings dazu entschieden, da mann dann auch das Scrollen gleich auf 12 Zeilen einstellen kann.

***
**Hinweis:**
Die Angabe _minvalue_ ist irreführend und wird zukünftig durch _currentvalue_ ersetzt.
***

### Die Vollständige Konfiguration

Im folgenden die komplette Konfiguration aus dem Custom Data Block meines transparenten Bildschirmes. Dieser Bildschirm befindet sich auf eines meiner Schiffe der DMO Vegas FSP-301. Ich habe es mir zu eigen gemacht, die Gruppen entsprechend zu benennen. Daher fangen bei mir alle Gruppennamen mit ```[FSP-301]``` an.

```
display:0
usetemplate:Default_Transparent

graphic:text
position:0.5,0.04:r
size:1.0,0.08:r
alignment:c
text:Life System

# Oxygen capacity
graphic:bar:capacity
position:0.1,0.5:r
size:0.1,0.7:r
check:oxygen
style:tiles:true:20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.1,0.9:r
size:0.1,0.1:r
icon:IconOxygen
color:0,88,151

# Ice capacity
graphic:bar:capacity
position:0.25,0.5:r
size:0.1,0.7:r
check:inventory:[FSP-301] H2O Systems:true:ice
style:tiles:true:20:5:a
border:0.05:r:0,88,151
bgcolor:0,0,0
gradient:0.0:255,0,0
gradient:0.2:255,100,0
gradient:0.3:255,255,0
gradient:0.5:0,255,0

graphic:icon
position:0.25,0.9:r
size:0.1,0.1:r
icon:MyObjectBuilder_Ore/Ice
color:0,88,151

# Some text informations
graphic:text:on
position:0.99,0.21:r
font::0.8:0,88,151
check:inventory:[FSP-301] H2O Systems:true:ice
alignment:right
text:%blockcount%
text:%on%
text:%currentitems%

graphic:text
position:0.5,0.21:r
font::0.8:0,88,151
alignment:left
text:Generators
text:Online
text:Ice Amount

# Airvent status
graphic:text
position:0.99,0.34:r
font::0.8:0,88,151
alignment:right
text:AirVent Status

graphic:icon:
position:0.67,0.37:r
size:0.66,0.01:r
icon:SquareSimple
color:0,88,151

graphic:list:oxygenlevel
position:0.67,0.675:r
size:0.66,0.58:r
check:airvent
text:true:minvalue
setline:2:12
autoscroll:true:12
gradient:0.0:255,0,0
gradient:0.2:255,150,0
gradient:0.4:255,255,0
gradient:0.7:0,255,0
```