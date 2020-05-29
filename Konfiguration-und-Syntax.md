[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Konfiguration und Syntax

## Grundlagen

Um alle folgenden Konfigurationen zu verstehen ein paar Worte vorab. Bevor es richtig los gehen kann. Der Aufbau der Konfiguration folgt 2 Prinzipien.
1. Sie ist Zeilenbasiert. D.h. es gibt pro Zeile immer genau eine Konfiguration.
2. Sie ist Schlüssel & Optionen basiert. D.h. eine einzelne Konfiguration besteht immer aus einem Schlüsselwort und den dazugehörigen Optionen. Die Trennungen zwischen Schlüssel und Optionen erfolgt über den Doppelpunkt ":". Wie viele Optionen ein Schlüsselwort erlaubt, hängt vom jeweiligen Schlüsselwort selbst ab.

Ein kleines Beispiel:
```
key1:option1
key2:option1:option2
```

## Hierarchie

Eine Konfiguration kann in einer Hierarchie strukturiert sein. D.h. einige Konfigurationen erlauben weitere Konfigurationen die nur gültig sind, wenn sie unter dieser Konfiguration stehen. Ein kleine Beispiel. Wenn man ein Bildschirm konfigurieren möchte muss man dies über das Schlüsselwort "display" machen. Jegliche Konfiguration von Grafiken ist nur unterhalb der Konfiguration eines Bildschirms erlaubt.

```
display:0

graphic:text
text:Mein Text
```

Im Beispiel wird der erste Bildschirm eines Blocks konfiguriert. Jeder Bildschirm kann mehrere Grafiken enthalten. Der Block selbst kann keine Grafiken enthalten. Das folgende ist daher nicht erlaubt:

```
graphic:text
text:Mein Text

display:0
```
Dies würde zu einer Fehlermeldung führen. Das folgende Beispiel zeigt eine Situation welche man z.B. in einem Cockpit hat:

```
display:0

graphic:text
text:First Display


display:1

graphic:text
text:Second Display
```

Hier werden die Bildschirme mit dem jeweiligen Index 0 und 1 adressiert und mit einer Textanzeige versehen. Welche Konfiguration einen neuen Block in der Hierarchie erzeugt kann in der Dokumentation nachgelesen werden.

## Wo wird was konfiguriert?

Die Konfiguration wird in das "Custom Data" Feld des jeweiligen Blocks geschrieben. Im Custom Data Feld des PB wird die [Systemkonfiguration](https://github.com/dmorigin/se_mod_vis/wiki/Systemkonfiguration) abgelegt. Die Konfiguration der jeweiligen Bildschirme erfolgt im Custom Data Feld des jeweiligen Blocks welches den Bildschirm enthält.

Diese Entscheidung wurde getroffen da eine Konfiguration in einem einzigen Feld schnell zu groß und zu unübersichtlich wird. Je mehr Bildschirme man konfiguriert desto unübersichtlicher wird es. Was Modifikationen und Korrekturen immer schwerer werden lässt. Es hat allerdings auch eine Konsequenz. Denn bei Blöcken mit mehreren Bildschirmen kann das VIS mit einem anderen Script kollidieren.

## Kommentare

Die Konfiguration erlaubt es Kommentare zu verwenden. Auch hier gilt das obige Prinzip. Eine einzelne Zeile kann immer nur einen Kommentar oder eine Konfiguration enthalten. Niemals jedoch beides gleichzeitig. Ein Kommentar beginnt entweder mit dem Raute Symbol "#" oder zwei Schrägstrichen "//". Es muss am Anfang einer Zeile platziert werden. Die gesamte Zeile wird von da an ignoriert.

```
# First display
display:0

# check oxygen fill rate
graphic:bar
check:oxygen
```

## Variablen

Mit Version v0.5 ist es möglich innerhalb einer Konfiguration Variablen fest zu legen. Variablen können überall definiert werden und man kann ihnen jegliche Werte zuweisen. Eine Variable besteht aus einem Key-Value Paar. Angeführt mit einem ```$``` Dollar Zeichen. Die Variable kann dann überall in der Konfiguration genutzt werden. Der Wert dem man der Variable zugewiesen hat, wird dann als Konfigurationsparameter genutzt.

Im folgenden Beispiel wird gezeigt wie eine Variable mit unterschiedlichen Werten angelegt werden kann.
```
display:0
$bcount:Block Count %blockcount%
$white:255,255,255
```
Wenn ein Schlüssel mit einem Dollar Zeichen beginnt, wird dieser Schlüssel als Variablennamen interpretiert. Auf dem Dollar Zeichen folgt ohne weitere Zeichen der Name der Variablen. Der Wert der Variable wird über den Doppelpunkt vom Schlüssel getrennt.

Im nächsten Beispiel wird gezeigt wie eine Variable benutzt werden kann.
```
graphic:text:on
font:::$(white)
check:thruster:::break
text:$(bcount)
```
Um eine Variable zu nutzen wird der Name der Variablen in Runden Klammern gesetzt. Das ganze wird auch hier wieder mit einem Dollar Zeichen eingeleitet. Wie auch bei der Definition.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Konfiguration und Syntax