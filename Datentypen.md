[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Datentypen in der Konfiguration

In den [Grundlagen](https://github.com/dmorigin/se_mod_vis/wiki/Grundlagen-der-Konfiguration-und-Syntax) habe ich bereits einige Dinge zur Konfiguration erklärt. Hier geht es daher um die verschiedenen Datentypen. Welche in der Konfiguration genutzt werden können.

### Datentyp: Boolean

Dieser Datentyp kennt nur zwei Zustände. Wahr oder Falsch. In der Konfiguration wird er daher mit den beiden Schlüsselworten "true" und "false" repräsentiert. In der Dokumentation wird der Datentyp mit "bool" angegeben.

```
key:true
```

### Datentyp: Ganzzahl

Ganzzahlen werden exakt so dargestellt wie man es kennt. Sie dürfen nur die Zeichen 0 bis 9 enthalten sowie den Bindestrich am Anfang, wenn der Wert negativ sein soll. In der Dokumentation wird der Datentyp mit "int" angegeben.

```
key:203
```

### Datentyp: Fließkommazahl

Fließkommazahlen ist eine angenäherte Darstellung einer reellen Zahl. Die Menge der Fließkommazahlen ist eine Teilmenge der rationalen Zahlen. Sie darf nur die Zeichen 0 bis 9 sowie den Punkt '.' zur Trennung der Nachkommastellen und dem Bindestrich am Anfang für einen negativen Wert enthalten. In der Dokumentation wird der Datentyp mit "float" angegeben.

```
key:30.054
```

### Datentyp: Zeichenkette

Zeichenketten sind eine Ansammlung von beliebigen Zeichen. Fast. Derzeit nicht erlaubt ist der Doppelpunkt ":" und '\n' ( Neue Zeile ). Da sie Teil der Syntax sind. Es ist geplant das Zeichenketten in doppelten Anführungszeichen umklammert werden können um die Beschränkung mit dem Doppelpunkt auf zu heben. In der Dokumentation wird der Datentyp mit "string" angegeben.

```
key:Dies ist ein Text
```

### Datentyp: Vektor

Vektoren bestehen aus mindestens 2 Skalaren (Fließkommazahl). Sie werden vor allem gebraucht um Koordinaten an zu geben. Unterstützt werden Vektoren mit 2 bis 4 Achsen. Die Skalaren werden jeweils mit einem Komma ';' getrennt. Die Achsen sind wie folgt benannt: x,y,z,w. In der Dokumentation wird der Datentyp mit "vec2|vec3|vec4" angegeben.

```
# 3D Vector
xyz:2,5,1
```

### Datentyp: Farbe

Das hier verwendete Farbmodell ist das RGB Modell mit Ganzzahlen. Dabei werden die Werte für die Farben Rot,Grün und Blau mit einem Ganzzahlenwert zwischen 0 und 255 angegeben. Dabei ist der Wert 0 die kleinste Ausleuchtung und 255 die maximale. Optional kann ebenfalls ein Alpha Wert angegeben werden. Getrennt werden die einzelnen Farben mit einem Komma, wie bei den Vektoren. In der Dokumentation wird der Datentyp mit "color" angegeben.

```
# A RGB color
key:0,88,151

# A RGB color with an alpha value
key2:0,88,151,255
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Datentypen in der Konfiguration