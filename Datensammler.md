[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Datensammler

Die Datensammler haben nur eine Aufgabe. Sie sollten Daten sammeln und bereitstellen. So das die Grafiken diese abrufen können. Als Schnittstelle zwischen Datensammler und Grafiken dient der "DataAccessor". Ein Datensammler implementiert ein oder mehrere dieser Schnittstellen, welche dann von der Grafik ausgewählt werden können. Dies wurde in der Beschreibung der [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) ebenfalls erklärt. In diesem Zuge möchte ich darauf hier etwas näher eingehen.

### Zugriff auf die Daten

Der DataAccessor ist die Schnittstelle zwischen Grafiken und Datensammlern. Sie ist sehr einfach gehalten. Alle Daten werden auf das wesentlichste reduziert.
```csharp
public abstract class DataAccessor
{
	public struct ListContainer
	{
		public string name;
		public ValueType min;
		public ValueType max;
		public double indicator;
		public ValueType value;
		public MyItemType type;
	}

	public abstract double indicator();
	public abstract ValueType value();
	public abstract ValueType min();
	public abstract ValueType max();
	public abstract void list(out List<ListContainer> container, Func<ListContainer, bool> filter = null);
}
```
Wir haben also nur die Daten in Form eines Namen, den niedrigsten "min" sowie höchsten "max" Wert, den aktuellen Wert "value" sowie eine relative Angabe, den Indikator "indicator". Welcher einen Wert zwischen -1.0 und +1.0 annehmen kann. Wobei 0.0 bzw. -1.0 dem minimalen Wert entspricht und 1.0 dem maximalen Wert. Mit "list" kann man sich eine List aller Blöcke geben lassen.

Mit Hilfe dieser Grundlegenden Informationen können alle Grafiken die Daten darstellen. Welche Implementierungen es gibt, hängt davon ab, welchen Datensammler man ausgewählt hat. Die Auswahl der Schnittstelle erfolgt über die Konfiguration der Grafik selbst. Im Bereich der [Grafiken](https://github.com/dmorigin/se_mod_vis/wiki/Grafiken) gab es dazu einige Beispiele.

Die im folgenden aufgeführten Schnittstellen Teilen sich alle Datensammler gleichermaßen. d.H. egal welchen man auch auswählt, diese können mit diesen genutzt werden.

Schnittstellen:
* **on**: Gibt an ob ein Block funktionsbereit und eingeschaltet ist. Ist er es, so ist der Indikator 1, ansonsten 0.
* **off**: Gibt an ob ein Block weder funktionsbereit noch eingeschaltet ist. Ist er es, so ist der Indikator 1, ansonsten 0.
* **functional**: Gibt an ob ein Block functionsfähig ist oder nicht. Ist er es, so ist der Indikator 1, ansonsten 0. Verfügbar ab v0.43b.

Um das ganze noch einmal etwas zu veranschaulichen, hier noch einmal ein paar Beispiele:
```
# Check the fill rate of your inventory
graphic:bar:capacity
check:inventory

# Check the fill rate of your reactors
graphic:list:fuel
check:reactor

graphic:text:on
check:battery
text:Batteries on %on%

# Check the power usage of your reactors
graphic:icon:using
check:reactor
icon:IconEnergy
gradient:0.0:0,255,0
gradient:0.9:255,0,0
```

## Variablen

Neben der obigen Schnittstelle gibt es auch noch eine zweite Methode für den Zugriff auf Daten. Diese erfolgt in Textform und wird for allem von der [Grafik Text](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Text) genutzt. Jeder Datensammler implementiert eigene Variablen. Jedoch gibt es Variablen die sich alle teilen. Diese sind die folgenden:

* **blockcount**: Gibt die Anzahl an Blöcken aus die überwacht werden.
* **blockname**: Liefert den Namen des Blocks der Überwacht wird. Ist es eine Gruppe wird der Gruppenname geliefert.
* **isgroup**: Liefert "true" als Wert wenn eine Gruppe überwacht wird. Ansonsten "false".
* **on**: Gibt die Anzahl der funktionsbereiten und eingeschalteten Blöcke aus.
* **off**: Gibt die Anzahl an Blöcken aus die weder funktionsbereit noch eingeschaltet sind.
* **onratio**: Gibt in Prozent an, wie viele Blöcke funktionsbereit und eingeschaltet sind.
* **offratio**: Gibt in Prozent an, welche Blöcke weder funktionsbereit noch eingeschaltet sind.
* **functional**: Gibt die Anzahl an Blöcken an welche functionsfähig sind. Verfügbar ab v0.43b.
* **functionalratio**: Gibt in Prozent an, wieviele Blöcke functionsfähig sind. Verfügbar ab v0.43b.
* **gridname**: Gibt den Benutzerdefinierten Namen des Referenz Grid. Verfügbar ab v0.43d.


## Die Datensammeler

Die Datensammler sind der zweite Teil des eigentlichen Jobs für die Darstellung der Daten. Ihre Aufgabe ist es die jeweiligen Daten der ihnen zugeteilten Blöcke ein zu holen, runter zu brechen und über die Schnittstelle bereit zu stellen. Für die verschiedenen Blöcke und Aufgaben, gibt es verschiedene Datensammler. Ein Datensammler wird über die jeweilige Grafik ausgewählt. An dieser Stelle möchte ich daher noch einmal näher auf die Konfiguration eingehen.

```
Syntax: check:name:blockname:group:(optional values)+

name     : string
blockname: string
group    : bool
```
Mit dem ersten Parameter "name" wird der Sammler gewählt. Mit dem zweiten und dritten Parameter können bestimmte Blöcke ausgewählt werden. Entweder einen einzelnen oder eine Gruppe. In kleineren Grids mit wenigen Blöcken muss hier nicht zwingend gefiltert werden. Wenn man jedoch eine größere Anlage hat, ist es empfehlenswert diese zu Gruppieren und die Gruppe dem Datensammler mit an die Hand zu geben.

***
### Wasserstoff und Sauerstoff Tanks
Name: **hydrogen, oxygen**

Schnittstellen:
* **capacity**: Erteilt den Zugriff auf den Füllstand der Wasserstofftanks.
* **stockpile**: Erteilt Zugriff auf die Anzahl an Tanks die auf Vorrat eingestellt sind.

Variablen:
* **capacity**: Gibt die Kapazität in Liter an.
* **fillration**: Gibt den Füllgrad in Prozent an.
* **fillvalue**: Gibt den Füllgrad in Liter an.
* **stockpile**: Gibt die Anzahl an die auf Vorrat eingestellt sind.

***
### Lüfter
Name: **airvent**

Schnittstellen:
* **oxygenlevel**: Gibt Zugriff auf die Atmosphärendaten.
* **pressurizeable**: Erteilt den Zugriff auf Daten ob die Räume belüftet werden können.

Variablen:
* **pressurizeable**: Gibt die Anzahl an Lüftern an die ihren Raum belüften können.
* **oxygenlevel**: Gibt in Prozent an wie gut der Atmosphärengrad ist.

***
### Energieproduzenten
Name: **powerproducer, solar, windturbine, reactor, generator**

Die Batterien gehören normal auch dazu. Da diese aber auch ein Energiespeicher sind, gibt es für diese einen gesonderten Datensammler. Der Datensammler ```powerproducer``` schaut nach allen Blöcken die elektrische Energie generieren bzw. abgeben können. Die drei anderen begrenzen das ganze auf die entsprechende Kategorie.

Schnittstellen:
* **usage**: Gibt Zugriff auf die Belastungsdaten der Generatoren.
* **fuel**: Nur verfügbar mit **generator** und **reactor**! Gibt die Menge des gelagerten Treibstoffes an, welches sich im Generator selbst befindet.

Variablen:
* **usage**: Gibt in Prozent an wie stark die Belastung ist.
* **maxoutput**: Gibt in Watt an wie viel maximal abgegeben werden kann.
* **currentoutput**: Gibt in Watt an wie viel derzeit abgegeben wird.
* **maxfuel**: Nur verfügbar mit **generator** und **reactor**! Gibt die maximale Menge des gelagerten Treibstoffes an.
* **currentfuel**: Nur verfügbar mit **generator** und **reactor**! Gibt den aktuellen Menge des gelagerten Treibstoffes an.
* **fuelratio**: Nur verfügbar mit **generator** und **reactor**! Gibt in Prozent die Treibstoffmenge an.

***
### Batterien
Name: **battery**

Batterien sind ebenfalls Energieproduzenten. Daher haben sie auch alle Schnittstellen und Variablen welche die Energieproduzenten auch haben. Sie werden jedoch einzeln aufgeführt, da sie auch Energiespeicher sind. Somit haben sie auch eine Kapazität wie z.B. in Sauerstofftank und eine Auslastungswert. Bei den Auslastungsdaten gibt es einen negativen und einen positiven Wert. Wenn der Wert negativ ist geben die Batterien Energie ab. Ist er positiv werden sie geladen.

Schnittstellen:
* **capacity**: Gibt Zugriff auf die Speicherdaten.
* **inout**: Gibt Zugriff auf die Auslastungsdaten.

Variablen:
* **powerleft**: Gibt in Prozent an wie viel Energy noch gespeichert ist.
* **powerstoring**: Gibt in Prozent an wie viel Energy gerade gespeichert wird.
* **maxinput**: Gibt in Watt an mit wie viel Energie maximal geladen werden kann.
* **maxcapacity**: Gibt in Wattstunden an wie viel Energie maximal gespeichert werden kann.
* **currentinput**: Gibt in Watt an wie viel Energie gerade gespeichert wird.
* **currentcapacity**: Gibt in Wattstunden an wie viel Energie gerade gespeichert ist.

***
### Inventar
Name: **inventory**, **cargo**

Der Datensammler für das Inventar versucht alle Daten eines Inventars zu erheben. Werden keine weiteren Angaben geliefert, wird jeder mögliche Gegenstand in jedem möglichen Inventar beobachtet. Es wird daher dringend empfohlen dem Datensammler hier weitere angaben mit zu geben. Ab wann man weitere Angaben machen sollte hängt stark von der Anzahl an Inventaren ab. Das Problem, sehr viele Blöcke haben ein Inventar. Daher kann eine gute Gruppierung hier schon ausreichend sein.

Mit Version 0.53 gibt es zusätzlich die Möglichkeit die Blöcke, welche berücksichtigt werden sollen zu begrenzen. Mit der Angabe ```cargo``` statt ```inventory``` werden automatisch nur die Container berücksichtigt, statt jegliche Blöcke die über ein Inventar verfügen.

Das Inventar erlaubt für die "check" Konfiguration weitere Werte. So können anhand der Gegenstandstypen Filter gesetzt werden sowie für jeden Gegenstand eine Mengenangabe angegeben werden. Welcher angibt wie viele Stücke man von dem jeweiligen Gegenstand maximal haben möchte. Die Syntax für die Erweiterung der "check" Konfiguration sieht wie folgt aus:
```
Syntax: check:name:blockname:group:(maxamount|(itemtype:(maxamount)))

name     : string
blockname: string
group    : bool
maxamount: int
itemtype : string
```
Wenn nach dem Parameter "group" eine Zahl angegeben wird, wird diese als Standardwert genommen für die Bestimmung der maximalen Menge aller Gegenstände. Vorher wird jedoch geprüft ob es für einen einzelnen Gegenstandes oder dessen Gruppe einen gesonderten Wert gibt. Danach kommt eine List aller Gegenstände die man abfragen möchte. Dies wird mit dem Parameter "itemtype" angegeben. Was es mit den ItemTypes auf sich hat, kannst du [hier](https://github.com/dmorigin/se_mod_vis/wiki/SE-ItemTypes) nachlesen. Für einige ItemTypes gibt es ein Kürzel um die Handhabung zu vereinfachen. Die folgenden Kürzel gibt es: **ammo, component, handtool, ore, ingot, consumable, ice, uranium**. Folgt auf einer ItemType Angabe eine Zahl als nächster Parameter wird diese Zahl als maximale Mengenangabe für diesen Gegenstand oder Gruppe genutzt. Ein paar Beispiele:
```
# List all ammo
graphic:list:items
check:inventory:::ammo

# List all components and handtools
graphic:list:items
check:inventory:::component:handtool

# Override the default max amount
graphic:list:items
check:inventory:::ore:500000:Ore/Ice:1000000

# Override the fallback for max amount
graphic:list:items
check:inventory:::30000:component
```

_**Hinweis:**_
Ab Version 0.42 ist der Präfix ```MyObjectBuilder_``` nicht mehr notwendig!

Variablen:
* **maxitems**: Maximal mögliche Menge an Gegenstände in Summe.
* **currentitems**: Aktuelle Menge an Gegenständen in Summe.
* **itemratio**: Aktuelle Menge an Gegenstände in Summe als Prozentwert.
* **maxvolume**: Maximales Volumen in Summe als Liter Angabe.
* **currentvolume**: Aktuell genutztes Volumen in Summe als Liter Angabe.
* **volumeratio**: Aktuell genutztes Volumen in Summe als Prozentwert.
* **inventories**: Anzahl an Inventaren. Verfügbar ab v0.45b-rc3.
* **itemtypes**: Anzahl an gesetzten Filtern. Verfügbar ab v0.45b-rc3.

Schnittstellen:
* **capacity**: Erlaubt Zugriff auf den Füllstand der Inventare.
* **items**: Erlaubt Zugriff auf die Liste der Gegenstände in den Inventaren.

***
### Sprungantrieb
Name: **jumpdrive**

Sammelt Informationen über die Sprungantriebe. Es wird festgehalten wie der Ladezustand ist, sowie den Status.

Variablen:
* **maxcapacity**: Maximal mögliche Menge an Energie in Wh.
* **currentcapacity**: Aktueller Ladezustand in Wh.
* **capacityratio**: Ladezustand in Prozent.
* **amountcharging**: Anzahl an Sprungantrieben die gerade Laden.
* **amountjumping**: Anzahl an Sprungantrieben die gerade einen Sprung ausführen.
* **amountready**: Anzahl an Sprungantrieben die bereit für einen Sprung sind.

Schnittstellen:
* **capacity**: Erlaubt den Zugriff auf die gespeicherte Energie
* **ready**: Erlaubt den Zugriff auf den Status

***
### Landefahrwerk
Name: **landinggear**

Ermittelt den Status der Fahrwerke. Dabei gibt es 3 Zustände. Gesperrt, kann gesperrt werden und nicht gesperrt. Wenn ein Fahrwerk gesperrt ist, dann ist dessen Wert 1. Kann es gesperrt werden ist dessen Wert 0.5. Ist es nicht gesperrt, ist der Wert 0.

Variablen:
* **locked**: Gibt die Anzahl an Fahrwerken an die gesperrt sind.
* **unlocked**: Gibt die Anzahl an Fahrwerken an die nicht gesperrt sind.
* **ratio**: Gibt in Prozent an wie viele Fahrwerke gesperrt sind.

Schnittstellen:
* **status**: Erlaubt den Zugriff auf den Status.

***
### Verbinder
Name: **connector**

Ermittelt den Zustand der Verbinder. Ein Verbinder kann 3 Zustände annehmen. Unverbunden, Verbunden und Verbindbar. Den jeweiligen Zuständen wird dabei ein Wert beigemessen. Verbunden hat den Wert 1.0, Verbindbar den Wert 0.5 und Unverbunden den Wert 0.0.

Variablen:
* **connected**: Gibt an wie viele Verbinder verbunden sind.
* **unconnected**: Gibt an wie viele Verbinder nicht verbunden sind.
* **connectable**: Gibt an wie viele Verbinder sich verbinden können.

_**Hinweis**_:
Die Variable ```disconnected``` wurde in Version 0.52 umbenannt in ```unconnected```.

Schnittstelle:
* **status**: Gibt Zugriff auf Status der Verbinder.
* **connected**: Verfügbar ab v0.52. Gibt Zugriff auf die Anzahl Verbinder die verbunden sind.
* **unconnected**: Verfügbar ab v0.52. Gibt Zugriff auf die Anzahl Verbinder die nicht verbunden sind.

***
### Produktionseinheiten
Name: **production**, **assembler**, **refinery**

Über die Produktionseinheiten können deren Aufträge überwacht werden. Dabei ist **production** eine allgemein gehaltene Version. Wohingegen **assembler** und **refinery** speziellerer Natur sind.

Variablen:
* **maxamount**: Gibt die Anzahl maximale Anzahl an Aufträgen an.
* **currentamount**: Gibt die Anzahl der noch offenen Aufträge an.
* **ratio**: Gibt in Prozent an wie viele Aufträge noch offen stehen.

Schnittstellen:
* **items**: Gewährt Zugriff auf die Einzelnen Gegenstände der Aufträge.
* **overview**: Gewährt Zugriff auf den Status der einzelnen Produktionseinheiten.

***
### Kolben
Name: **piston**

Überwacht den Status der Kolben. Wenn mehrere Kolben zeitgleich überwacht werden, werden die Reichweiten und Positionsdaten aufsummiert und nicht gemittelt.

Variablen:
* **minpos**: Gibt, in Meter, die minimale Reichweite an, die eingefahren werden kann.
* **maxpos**: Gibt, in Meter, die maximale Reichweite an, die ausgefahren werden kann.
* **currentpos**: Gibt, in Meter, den aktuellen Wert an, die der Kolben ausgefahren ist.
* **ratiopos**: Gib, in Prozent, den aktuellen wert an, die der Kolben ausgefahren ist.
* **extending**: Gibt die Anzahl an Kolben an die gerade ausgefahren werden.
* **retracting**: Gibt die Anzahl an Kolben an die gerade eingefahren werden.

Schnittstellen:
* **position**: Gibt Zugriff auf die Poistionsdaten der Kolben.
* **extending**: Gibt Zugriff auf die Daten der Kolben ob diese gerade ausgefahren werden.
* **retracting**: Gibt Zugriff auf die Daten der Kolben ob diese gerade eingefahren werden.

***
### Schiff Controller
Name     : **shipcontroller**

Verfügbar ab Version 0.42. Über den Schiff Controller können verschiedene Informationen über das Schiff abgefragt werden. Wenn eine Gruppe angegeben wurde, wird geprüft ob einer der Controller mit einer Person besetzt ist oder als Hauptstation markiert wurde. Diese wird dann als Reference ausgewählt.

***
_**Hinweis:**_
Zu beachten ist, dass diese Implementation noch im Beta Stadium ist. Insbesondere bei der Berechnung der Masse des Schiffes gibt es noch Probleme, da die API Funktion nicht fehlerfrei arbeitet. Auch gibt es keine Möglichkeit die maximale Fluggeschwindigkeit abfragen zu können. Wenn ihr einen Speed Mod benutzt könnt ihr daher die maximale Geschwindigkeit über [diese](https://github.com/dmorigin/se_mod_vis/wiki/Systemkonfiguration#maximale-geschwindigkeit) Konfiguration festlegen.
***

Variablen:
* **maxspeed**: Speichert die maximale Geschwindigkeit in m/s.
* **currentspeed**: Speichert die aktuelle Geschwindigkeit in m/s.
* **speedratio**: Speichert die aktuelle Geschwindigkeit als Prozentwert.
* **shipmass**: Speichert die Masse des Schiffes ohne Inventar.
* **totalmass**: Speichert die Masse des Schiffes inkl. Inventar.
* **inventorymass**: Speichert die Masse des Inventars.
* **massratio**: Speichert einen relativen Wert zwischen der Masse des Schiffes ohne und mit Inventar.
* **pgravity**: Speichert die Gravitation durch Planeten.
* **agravity**: Speichert die Gravitation durch Generator.

Schnittstellen:
* **speed**: Gibt Zugriff auf die Geschwindigkeitswerte.
* **mass**: Gibt Zugriff auf die Gewichtsdaten des Schiffes.

***
### Triebwerke
Name     : **thruster**

Der Datensammler ist ab Version 0.44 verfügbar. Mit ihm kann der Status der Triebwerke abgefragt werden. Wenn mehrere Triebwerke aufgelistet werden, wird der Schub immer als Summe aufgeführt. Dies gilt für den Aktuellen Schub als auch den Maximalen. Zu beachten ist dass Ionen Triebwerke innerhalb einer Atmosphäre nur eingeschränkt funktionieren. Daher wird immer nur der Effektive Schub genommen. Dies gilt nicht, wenn die automatische Schubkontrolle überschrieben wurde.

Um die jeweiligen Triebwerke einfacher selektieren zu können gibt es mehrere Filter die der Konfiguration ```check``` mitgegeben werden können. Damit diese Filter jedoch funktionieren, ist eine Referenz notwendig. Daher kann der Name eines Cockpits angegeben werden. Wird kein Cockpit angegeben wird automatisch nach dem Hauptcockpit gesucht. Ist auch dieses nicht vorhanden, wird jenes Cockpit verwendet, welches derzeit unter Kontrolle eines Spielers ist.

Es wird empfohlen entweder ein Hauptcockpit fest zu legen oder aber den Namen eines Cockpits anzugeben. Die Suche nach dem entsprechenden Cockpit erfolgt in der Konstruktion des Datensammlers. Welches in der Regel nur alle 30sec statt findet. Anhand dieses Cockpits wird festgelegt wo beim Schiff vorne und wo hinten ist.

```
Syntax: check:name:blockname:group:reference(optional):filter+

name     : string
blockname: string
group    : bool
reference: string
filter   : lift|lower|break|accelerate|left|right|ion|atmos|hydrogen
```

Der Parameter ```reference``` ist optional und kann alternativ für die Festlegung eines Hauptcockpits genutzt werden. Der Name des Cockpits wird, wenn genutzt, immer als erster zusätzlicher Parameter erwartet. Danach folgen die Filter. Die Filter unterteilen sich in zwei Kategorien. Zum ersten die Art des Triebwerks ```ion, atmos, hydrogen```. Die zweite Kategorie beschreibt die Richtung in die die Triebwerke das Schiff bewegen ```lift|lower|break|accelerate|left|right```. *Nicht* jedoch in die Richtung in die sie schauen.

Beispiele:
```
# All Thrusters with named cockpit
graphic:bar:thrust
check:::Main Cockpit

# Select only break thrusters with named cockpit
graphic:icon:on
check:::Main Cockpit:break

# Select only break thrusters using active main cockpit
graphic:icon:on
check:::break

# Select only thrusters for lift off
graphic:icon:on
check:::Main Cockpit:lift:hydrogen:atmos

# Select all ion thrusters
graphic:icon:on
check:::ion
```

Variablen:
* **currentthrust**: Gibt in Newton den aktuellen Schub an.
* **maxthrust**: Gibt in Newton den maximalen Schub an.
* **thrustrate**: Gibt in Prozent den aktuellen Schub an.
* **currentoverride**: Gibt in Newton den aktuell manuellen Schub an.
* **maxoverride**: Gibt in Newton den maximalen manuellen Schub an.
* **overriderate**: Gibt in Prozent den aktuellen manuellen Schub an.
* **maxaccel**: Verfügbar ab v0.52d. Gibt in m/s² die maximale Beschl. an.
* **curraccel**: Verfügbar ab v0.52d. Gibt in m/s² die aktuelle Beschl. an.

Schnittstellen:
* **thrust**: Erlaubt Zugriff auf die automatische Schubkontrolle.
* **override**: Erlaubt Zugriff auf die Manuelle Schubkontrolle.

***
### Eigenschaften
Name     : **property**

Der Datensammler ist ab Version 0.50 verfügbar. Dies ist ein allgemein gehaltener Datensammler mit dessen Hilfe sich die Eigenschaften eines Blocks auslesen lässt. Unterstützt werden dabei alle Eigenschaften die entweder ein Boolschen oder Zahlenwert haben. Zeichenketten werden nicht unterstützt. Dabei werden alle Blöcke auf die Eigenschaft geprüft. Blöcke die diese Eigenschaft nicht unterstützen werden ignoriert.

Ein kleines Beispiel:
```
graphic:list:value
check:property:::OnOff
replace:0.0:Offline
replace:1.0:Online
```
Im Beispiel wird eine Liste aller Blöcke ausgegeben und geprüft ob diese An- oder Ausgeschaltet sind. Genutzt wird dabei die Eigenschaft ```OnOff```. Welche Eigenschaften verfügbar sind, hängt vom jeweiligen Block ab. Mehr dazu erfahrt ihr [hier](https://github.com/dmorigin/se_mod_vis/wiki/List-of-properties). In SE haben Blöcke Eigenschaft und Aktionen. Zwischen beiden wird unterschieden. Abfragbar sind nur die Eigenschaften. Nicht jedoch die möglichen Aktionen.

Schnittstellen:
* **value**: Erlaubt Zugriff auf den Werte der Eigenschaft.

***
### An / Aus
Name     : **onoff**

Dieser Datensammler ist eine variation des Datensammlers ```Eigenschaften```. Er nutzt die vollständige Implementation, setzt jedoch die Eigenschaft ```OnOff``` automatisch.

```
graphic:list:on
check:onoff
replace:0.0:Offline
replace:1.0:Online
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Dokumentation](https://github.com/dmorigin/se_mod_vis/wiki/Dokumentation) > Datensammler