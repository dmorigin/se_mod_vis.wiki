[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Text

Die Grafik Text ist für die Darstellung jeglichen Textes da. Ein Text kann aus einer oder mehreren Teilen bestehen. Zudem ist die Angabe von Variablen möglich. Welche Variablen es gibt, hängt vom gewählten [Datensammler](https://github.com/dmorigin/se_mod_vis/wiki/Datensammler) ab.

**Diese Grafik erlaubt alle Datensammler.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_text.jpg)

### Variablen

Texte erlauben das Setzen von Variablen im Text. Die Syntax für Variablen ist einfach ``` %variablename% ```. Die Zeichenkette "variablename" ist durch den Namen der jeweiligen Variable zu ersetzen. Das System setzt dann an der jeweiligen Textstelle den Wert der Variable ein. Welche Variablen es gibt, ist vom verwendeten Datensammler abhängig. Diese sind der Beschreibung des jeweiligen [Datensammlers](https://github.com/dmorigin/se_mod_vis/wiki/Datensammler) zu entnehmen. Darüber hinaus können mit Hilfe der Variablen auch Werte der Schnittstelle abgefragt werden. Diese lauten wie folgt:
* **indicator**: Gibt in Prozent an, wie der Status ist.
* **min**: Gibt den kleinstmöglichen Wert an.
* **max**: Gibt den größtmöglichen Wert an.
* **value**: Gibt den aktuellen Wert an.
* **time_hhmmss**: Zeigt die aktuelle Zeit in Form von "14:56:02" an.
* **time_hhmm**: Zeigt die aktuelle Zeit in Form von "14:56" an.
* **date_ddmmyyyy**: Zeigt das Datum in Form von "23.04.2020" an.
* **date_mmddyyyy**: Zeigt das Datum in Form von "04/23/2020" an.

### Text im SE Text Block

Ein SE Text Block ist ein Block in SE der aus nur einem Bildschirm besteht. Dies kann z.B. das "LCD Panel" oder der "Wide LCD Panel" sein. Diese erlauben es einen Text zu setzen. Entweder mit drücken auf die "F" (Default Tastenbelegung) oder wenn man diesen auf "Text and Images" stellt mit einem Druck auf den Knopf "Edit Text". Diesen Text kann man mit der gesonderten Variable ```%display_text_field%``` abrufen. Der enthaltene Text kann ebenfalls über weitere Variablen verfügen. Ausgenommen die hier angesprochene. Das mischen dieser Variablen mit anderen Variablen oder Text ist nicht erlaubt.
```
# Allowed
graphic:text
text:%display_text_field%
text:Some other text

# Disallowed
graphic:text
text:My text %display_text_field%
```
Leider ist die Handhabung in SE etwas merkwürdig. Wenn der Block auf "Script" gestellt wird und man dann die Edit Box mit einem Druck auf die "F" Taste öffnet, wird der Text zwar gesetzt, ist aber nicht Zugreifbar. Wird der Block dagegen erst auf "Text and Images" gestellt und dann der Text gesetzt, so wird er übernommen. Wieso dies so ist, kann ich nicht sagen. Ihr könnt das LCD Panel auch umstellen wenn das Script aktiv ist. Ihr dürft dann nur nicht vergessen das LCD Panel wieder zurück auf "Script" um zu stellen.

## Konfiguration

Die Grafik Text enthält neben den Standardkonfigurationen noch die folgenden zusätzlichen Konfigurationsmöglichkeiten.

### Schrift
```
Syntax: font:name:size:color

name : string
size : float
color: color
```
Normalerweise wird die Schriftkonfiguration von der Vorlage verwendet. Sie kann jedoch für diesen Text individuell festgelegt werden. Dies erfolgt mit dieser Angabe. Mit dem ersten Wert "name" wird die Schriftart gewählt. Der zweite Wert "size" gibt die Größe der Schrift an. Dieser Wert ist speziell. Ist der Wert 0 (NULL), so wird die Größe der Schrift anhand der Konfiguration "size" automatisch ermittelt.

### Ausrichtung
```
Syntax : alignment:value
Default: left

value: left|l|center|c|right|r
```
Legt die Ausrichtung der Schrift fest. Dies ist wichtig bei der Positionierung der Schrift. Ist die Ausrichtung zentriert wird die Schrift mittig an der angegebenen Position dargestellt. Bei einer linken Ausrichtung ist die Position der Beginn des Textes. Ist sie dagegen rechts ausgerichtet ist die Position das Ende des Textes. Wird diese Konfiguration nicht gesetzt wird der Wert der Vorlage genutzt.

### Textzeile hinzufügen
```
Syntax: text:value

value: string
```
Hier kann eine einzelne Textzeile festgelegt werden. Wenn man einen Mehrzeiligen Text haben möchte, kann man diese Konfiguration einfach mehrfach angeben.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) > Grafik Text