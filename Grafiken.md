[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Grafiken

Eine Grafik ist ein Repräsentant einer Information. Egal welche Information man darstellen möchte, muss dafür eine Grafik ausgewählt werden. Wenn man z.B. den Inhalt eines Inventars darstellen möchte kann man dafür die Grafik "list" wählen. Dann wird der Inhalt des Inventars in Form einer Liste dargestellt. Dies gilt jedoch nicht nur für Informationen. Ganz egal was man auf einem Bildschirm anzeigen möchte, wird dafür eine Grafik verwendet. Es ist nicht zwingend nötig dass eine Grafik auch Informationen visualisiert.

## Positionierung und Größe

Ein Wort zur Positionierung und der Größenangaben. Es gibt zwei mögliche Wege wie man beide Angaben angeben kann. Zum einen absolut und zum anderen relativ.

Eine Absolute Angabe gibt den Wert in Pixel an. Wir erinnern uns an die Beschreibungen zu den [Bildschirmen](https://github.com/dmorigin/se_mod_vis/wiki/Bildschirme). Ein Bildschirm wird in SE in Form einer Textur dargestellt. Eine Textur ist am Ende nichts anderes als ein Bild. Wie z.B. ein JPG. Es hat eine Größe in Pixel. Übliche Größen sind z.B. 256x256 oder 512x512. Wie groß die Textur am Ende ist, hängt vom jeweiligen Block ab. Die Positions- und Größenangabe erfolgt als Vector mit 2 Achsen: X- und Y-Achse. Dabei ist die Koordinate 0,0 die obere linke Ecke. Bei einer Textur mit einer Größe von 512x512 ist die Koordinate 512,512 dann die untere rechte Ecke.

Eine Relative Angabe ist ein Wert zwischen 0.0 und 1.0. Dabei wird die endgültige Angabe erst ausgerechnet, wenn klar ist auf welchem Bildschirm das ganze dargestellt wird. Der Wert wird schlussendlich mit der Größe des Bildschirms multipliziert. Ansonsten folgt es den gleichen Regeln wie eine absolute Angabe.

### Ankerpunkt

Egal ob eine absolute oder relative Angabe. Die Position beschreibt immer die Mitte einer Grafik. D.h. die linke obere Ecke entspricht dem Wert: topleft=position-(size/2). Die untere rechte Ecke: btmright=position+(size/2). Wenn ihr also eine Grafik positioniert, beachtet bitte den definierten Ankerpunkt. Dieser gilt für alle Grafiken.

## Verfügbare Grafiken

* [Text](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Text)
* [Icon](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Icon)
* [Bar](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Bar)
* [Slider](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Slider)
* [List](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-List)
* [Battery](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Battery)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Grafiken