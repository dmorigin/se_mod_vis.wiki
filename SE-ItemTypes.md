Ein Thema für sich sind die ID's für die vielen Gegenstände in SE. Der Gegenstand der irgendwie genutzt werden kann, hat eine ganz bestimmte ID in Form eines Textes. Diese besteht aus zwei Teilen. Der Typ ID und der Subtyp ID. Getrennt werden diese mit einem Schrägstrich '/'. Das ganze sieht dann in etwa so aus: ```MyObjectBuilder_Ore/Iron```. Hier für Eisen. Die Angabe "MyObjectBuilder_Ore/" ist die Typ ID. Wichtig ist der Schrägstrich am Ende. Wird keine Subtyp ID angegeben, selektiert man die komplette Gruppe. In diesem Beispiel, alle Erze. Mit der Angabe "Iron" wird dann ein spezielles Erz gewählt. Im vorliegenden Beispiel das Erz Eisen.

In der [hier](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons) vorliegenden Liste gibt es bereits eine Menge möglicher ID's.

### Warum erzähle ich das?

Ganz einfach. Wenn es um das Inventar geht, kommt diese ID automatisch ins Spiel. Denn wann immer man nach einem bestimmten Gegenstand sucht oder filtert, kommt man um diese ID nicht herum. So auch hier. In der Dokumentation über den [Datensammler "inventory"](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#inventory) seit ihr sicher schon darüber gestolpert. Zwar gibt es einige vordefinierte Kürzel, jedoch kann ich als Person nicht jegliche Möglichkeiten erahnen die man mit dem Script anstellen möchte. Daher gibt es die Möglichkeit mit den ID's direkt zu arbeiten.

### Syntax

Die ID's folgen einer bestimmten Syntax. Zumindest jene die hier für uns von Bedeutung sind. Erstens. Alle ID Angaben fangen mit der Zeichenkette "MyObjectBuilder_" an. Darauf folgt der Name der Gruppe. Dies kann z.B. "Ore", "Ingot", "Component" oder "Datapad" sein. Abgeschlossen wird die ID mit einem Schrägstrich "/". _Dieser ist wichtig!_ Lasst ihr ihn weg, gibt es einen Fehler. Die Gruppen ID ist nun fertig. Wenn ein bestimmter Gegenstand, welcher Teil der Gruppe ist, direkt ansprechen wollt, dann muss nach dem Schrägstrich der Name dieses Gegenstandes folgen. Z.B. "SteelPlate", "Motor", "Ice", "Stone" oder "ZoneChip".
