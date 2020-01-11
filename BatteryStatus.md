Ich habe schon vor einiger Zeit mal das alte Script BatteryStatus überarbeitet. Nähere Informationen zu diesem Script findet ihr [hier](https://github.com/dmorigin/se_mod_battery_status). Ich hatte geplant dieses Script komplett neu zu schreiben. Da es noch die alte Methode zur Darstellung von Grafiken verwendet. Diese Form hat einige Nachteile. Dies ist aber nie passiert. Der Grund dafür ist dieses Script hier. Denn es ermöglicht eine ähnliche Darstellung wie das alte Script. Dazu gibt es einen Haufen zusätzlicher Konfigurationsmöglichkeiten. Da man im VIS alles mögliche einstellen und anzeigen kann.

Hier gebe ich einen kleinen Ausblick darauf wie man eine ähnliche Darstellung wie bei BatteryStatus erhält.

```
display:0
usetemplate:Default_Transparent

graphic:text
position:0.0,0.05:r
size:0.7,0.09:r
alignment:left
text:Battery Status

graphic:text:capacity
position:1.0,0.065:r
size:0.3,0.09:r
alignment:r
check:battery
text:%currentstored%

graphic:slider:InOut
position:0.5,0.11:r
size:1.0,0.03:r
setslider:b:0.015:0,88,151
check:battery
gradient:-1.0:255,0,0
gradient:-0.5:150,150,10
gradient:0.0:255,255,0
gradient:0.2:0,255,0

graphic:icon
position:0.5,0.14:r
size:1.0,0.01:r
icon:Delimiter

graphic:battery
position:0.5,0.575:r
size:1.0,0.85:r
check:battery
margin:10
```

Die Version ist für ein Transparentes LCD. Da der Hintergrund damit Schwarz ist, kann diese Variante auch wunderbar für jeden anderen Bildschirm genutzt werden. Das ganze sieht dann in etwa so aus:

![](https://i.imgur.com/VxsVmV1.jpg)
