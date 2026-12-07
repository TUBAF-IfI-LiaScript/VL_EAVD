<!--

author:   Sebastian Zug & Bernhard Jung & Claude Code (Opus 5.5)
email:    sebastian.zug@informatik.tu-freiberg.de & bernhard.jung@informatik.tu-freiberg.de
version:  2.2.0
language: de
narrator: Deutsch Female

comment:  Funktionen: Wiederkehrende Schritte benennen, Parameter und Rückgabewerte, lokale Variablen, Fehler finden — das lange Skript aus Vorlesung 06 wird zerlegt und auf eine zweite Station angewandt.

logo:     ./images/Readme/Wetterstation.png

import:   https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/config.md
          https://raw.githubusercontent.com/jh-488/lia-blockly/main/README.md
          https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
          https://github.com/liascript/CodeRunner

-->

[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://github.com/TUBAF-IfI-LiaScript/VL_EAVD/blob/master/07_Funktionen.md)

# Funktionen

| Parameter                | Kursinformationen                                                                                                                              |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Veranstaltung:**       | @config.lecture                                                                                                                                |
| **Semester**             | @config.semester                                                                                                                               |
| **Hochschule:**          | `Technische Universität Freiberg`                                                                                                              |
| **Inhalte:**             | `def, Parameter, optionale Parameter, return, None, lokale Variablen, mehrere Rückgabewerte, Fehler finden`                                                |
| **Link auf Repository:** | [https://github.com/TUBAF-IfI-LiaScript/VL_EAVD/blob/master/07_Funktionen.md](https://github.com/TUBAF-IfI-LiaScript/VL_EAVD/blob/master/07_Funktionen.md) |
| **Autoren**              | @author                                                                                                                                        |

--------------------------------------------------------------------------------

**Leitfrage:** _Ist der Rückgang der Frosttage auf dem Fichtelberg eine Ausnahme, oder zeigt Chemnitz dasselbe?_

**Fragen an die heutige Veranstaltung ...**

* Wie gibt man wiederkehrenden Schritten einen Namen?
* Was ist der Unterschied zwischen `print` und `return`?
* Warum sind Variablen in einer Funktion „lokal“?
* Wie fängt man einen Fehler ab, ohne ihn zu verstecken?
* Wie prüft man, ob eine Funktion richtig rechnet?

> **Zum Nacharbeiten: die Ansicht „Lehrbuch“.** Im Hörsaal zeigen die Folien nur die Kernbotschaften. Die Erklärungen dazu stehen im Lehrbuch: oben rechts auf das Symbol mit den Schiebereglern klicken und „Lehrbuch“ wählen.

<!-- kurslandkarte:knopf-start -->

<a href="https://tubaf-ifi-liascript.github.io/VL_EAVD/kurslandkarte/#termin=7" style="display: inline-block; padding: 0.5em 1.1em; background-color: #00718A; color: #ffffff; text-decoration: none; font-family: 'IBM Plex Sans', 'Segoe UI', system-ui, sans-serif; font-weight: 600;">🗺️ Diese Vorlesung in der Kurslandkarte →</a>

<!-- kurslandkarte:knopf-ende -->

> Die Beispiele mit echten Dateien laufen auf einem Server, genau wie Python auf Ihrem Rechner. Der erste Klick auf „Ausführen“ kann einige Sekunden dauern.

--{{0}}--
In Vorlesung 06 haben wir gezeigt, dass es auf dem Fichtelberg heute rund 28 Frosttage weniger gibt als vor 100 Jahren. Der Fichtelberg liegt aber auf 1.213 Metern Höhe. Ob dort oben dasselbe passiert wie im Tal, wo die meisten Menschen leben, wissen wir noch nicht. Die Station Chemnitz liegt heute auf 416 Metern, und ihre Datei hat dasselbe Format. Frosttage sind übrigens nicht nur eine Wetterfrage: Der Wechsel von Frost und Tauwetter sprengt Gestein, lockert Böden und setzt Hänge in Bewegung. Wir brauchen also dieselbe Auswertung ein zweites Mal. Heute lernen Sie, wie man sie dafür nicht kopiert.

--------------------------------------------------------------------------------

## Rückblick

> Wie haben wir in VL 06 die Daten aus einer DWD-Datei eingelesen?

So liefert der DWD die Tageswerte, hier die ersten drei Tage 2024 auf dem Fichtelberg (`…` = 13 Spalten ausgelassen):

```text produkt_klima_tag_18900801_20251231_01358.txt
STATIONS_ID;MESS_DATUM; … ;    TXK;    TNK;    TGK;eor
       1358;  20240101; … ;   -0.7;   -1.9;    0.1;eor
       1358;  20240102; … ;    2.6;   -2.4;    0.1;eor
       1358;  20240103; … ;    2.5;    0.1;    0.1;eor
```

Was mit einer Zeile passiert: zerlegen, auswählen, umwandeln, vergleichen.

<!-- style="max-width: 600px; display: block; margin: auto" -->
```ascii
 Eine Zeile aus der Datei ist ein einziger Text:
 1358;20240101; … ;−0.7;−1.9;0.1;eor
      |
      | split am Semikolon
      v
 STATIONS_ID  MESS_DATUM         TXK    TNK           Spaltenname
+-----------+------------+-----+------+------+-----+
|   1358    |  20240101  |  …  | −0.7 | −1.9 |  …  |  Liste teile
+-----------+------------+-----+------+------+-----+  (lauter Texte)
      0           1               15     16           Position
                  |                      |
                  | teile[1][0:4]        | float(teile[16])
                  v                      v
                 2024                   −1.9
            Jahr als Text               Zahl
                                         |
                                         v
                                +------------------+  ja
                                | Fehlwert −999 ?  +-----> nicht zählen
                                +--------+---------+
                                         | nein: Messtag
                                         v
                                +------------------+  ja
                                | unter 0 °C ?     +-----> Frosttag
                                +------------------+
```

--{{0}}--
Jeder Schritt in der Grafik beruht auf einem Wissen über die Datei, das nur im Code steht: Die Werte sind durch Semikolons getrennt, das Datum steht an Position 1 und beginnt mit dem Jahr, das Tagesminimum steht an Position 16, und ein fehlender Wert heißt −999. Nach dem Zerlegen ist alles Text, auch die Temperatur. Erst `float` macht daraus eine Zahl, mit der man vergleichen kann. Das Jahr bleibt Text, weil es als Schlüssel im Dictionary dient.

### Allgemeiner Code statt Einzellösung

So haben wir in Vorlesung 06 Frost- und Messtage pro Jahr gezählt. Das funktioniert, ist aber auf **genau dieses** Dateiformat und **genau unsere** Frage zugeschnitten. Rot: Stellen, die nur zu dieser Datei passen.

<!-- data-marker="5 28 5 31 error text; 6 15 6 28 error text; 7 24 7 33 error text; 11 22 11 26 error text;" -->
```python
frost = {}
messtage = {}
with open(dateiname) as datei:
    datei.readline()                        # Kopfzeile überspringen
    for zeile in datei:
        teile = zeile.split(";")
        jahr = teile[1][0:4]
        minimum = float(teile[16])
        if jahr not in frost:
            frost[jahr] = 0
            messtage[jahr] = 0
        if minimum != -999:
            messtage[jahr] = messtage[jahr] + 1
            if minimum < 0:
                frost[jahr] = frost[jahr] + 1
```

Was passiert, wenn

- sich die Datei ändert, z. B. andere Trennzeichen, andere Positionen, andere Kodierung der Fehlwerte?
- wir mehrere Dateien auswerten und vergleichen wollen, z. B. Fichtelberg und Chemnitz?
- wir die Frostgrenze ändern wollen, z. B. auf −10 °C für strengen Frost?

> [!IMPORTANT] Kernbotschaft 1:
> Wir schreiben keine Lösung für **eine** Datei, sondern ein Werkzeug für **viele**, das wir dann variabel nutzen können. 

> [!IMPORTANT] Kernbotschaft 2:
> Wir vermeiden Kopien, die man beim nächsten Mal wieder ändern müsste. Wir schreiben **einmal** Code, der **mehrfach** aufgerufen werden kann. 

> **Von außen betrachtet ändert sich heute nichts.** Das zerlegte Programm zählt für jede Station und jedes Jahr genau dieselben Frosttage wie das lange Skript. Funktionen ändern nicht, **was** ein Programm rechnet, sondern wie gut man es **lesen, ändern, prüfen und auf neue Daten anwenden** kann.

--{{0}}--
Warum dann eine ganze Vorlesung dafür? Weil ein Programm selten nur einmal läuft. Nächstes Jahr kommt eine neue Datei, die Kollegin will eine andere Station, der Gutachter fragt nach einer anderen Frostgrenze. Bei einer Einzellösung heißt das jedes Mal: im Code suchen, kopieren, an mehreren Stellen ändern, hoffen. Bei einem allgemeinen Programm ändert man eine Zeile Konfiguration oder ruft die Funktion mit anderen Werten auf. Sie kennen das aus der Tabellenkalkulation in Vorlesung 01: Eine Formel mit Zellbezug wie `=ZÄHLENWENN(C2:C367;"<0")` zählt die Frosttage auch für ein anderes Jahr, sobald dessen Werte in Spalte C stehen. Eine Zelle, in die man die Zahl von Hand eingetippt hat, nicht. Dass sich am Ergebnis nichts ändert, ist dabei die wichtigste Prüfung: Liefert das zerlegte Programm andere Zahlen als das lange Skript, ist beim Umbau ein Fehler passiert. Programmierer nennen einen solchen Umbau ohne Änderung des Verhaltens Refactoring.

## Eine Funktion definieren

```` @BlocklyId(frostfunktion, runner=frostfunktion hideRunner height=420)
def ist_frosttag(minimum):
    return minimum != -999 and minimum < 0

print(ist_frosttag(-3.5))
print(ist_frosttag(2.1))
print(ist_frosttag(-999))
````

```python
# runner: frostfunktion
```
@Pyodide.eval

<!-- data-type="none" -->
| Teil                  | Bedeutung                                                      |
| :-------------------- | :------------------------------------------------------------- |
| `def`                 | Hier beginnt eine Funktionsdefinition.                         |
| `ist_frosttag`        | Der Name: Er sagt, **was** die Funktion tut.                    |
| `(minimum)`           | Der **Parameter**: ein Platzhalter für den Wert beim Aufruf.    |
| `return ...`          | Das **Ergebnis**, das die Funktion an den Aufrufer zurückgibt.  |
| `ist_frosttag(-3.5)`  | Der **Aufruf**: `minimum` bekommt den Wert `-3.5`.              |

--{{0}}--
Die Bedingung aus Vorlesung 03 steht jetzt an einer einzigen Stelle. Ändert sich die Definition eines Frosttags oder die Kodierung der Fehlwerte, ändern wir genau eine Zeile. Die Funktion wird dreimal aufgerufen, jedes Mal mit einem anderen Wert für `minimum`. Der Name einer Funktion sollte sagen, was sie liefert. `ist_frosttag` liefert `True` oder `False`, man liest den Aufruf deshalb wie eine Frage: Ist das ein Frosttag?

### Funktionen

> [!NOTE] Merke
> Funktionen sind ein zentrales Konzept der Programmierung. Sie geben wiederkehrenden Schritten einen **Namen**, sodass man sie nur noch **einmal** schreiben muss. 

Genau genommen unterscheidet man:
+ **Funktion**: ein benannter Block, der Parameter bekommen kann und einen Wert zurückgibt, z. B. `ist_frosttag(minimum)`.
+ **Prozedur**: ein benannter Block, der etwas tut, z. B. ausgibt, aber keinen Wert zurückgibt. In Python gibt es dafür keinen eigenen Begriff: Eine Funktion ohne `return` liefert `None`.
+ **Methode**: eine Funktion, die zu einem Objekt gehört und mit Punkt aufgerufen wird, z. B. `zeile.split(";")` oder `liste.append(x)` (Vorlesung 05).

```python
# keine Parameter, kein return
def begruessung():
    print("Hallo Fichtelberg!")

begruessung()
begruessung()
```
@Pyodide.eval

### Kernbotschaft 1: dieselbe Funktion für mehrere Werte

Das Zählmuster aus Vorlesung 03 als Funktion, aufgerufen mit den Tagesminima von zwei Stationen:

```python
def zaehle_frost(werte):
    anzahl = 0
    for wert in werte:
        if wert != -999 and wert < 0:
            anzahl = anzahl + 1
    return anzahl

fichtelberg = [-1.9, -2.4, 0.1, -1.7, -1.7, -4.2, -11.9]  # 1.–7.1.2024
chemnitz = [3.1, 2.7, 5.9, 1.5, 2.6, -1.4, -5.7]          # dieselben Tage
print("Fichtelberg:", zaehle_frost(fichtelberg), "Frosttage")
print("Chemnitz:", zaehle_frost(chemnitz), "Frosttage")
```
@Pyodide.eval

> [!NOTE] Merke
> Der Code der Funktion bleibt gleich, nur die Daten beim Aufruf ändern sich. 

--{{0}}--
Damit ist eine der Fragen von der Folie „Allgemeiner Code statt Einzellösung“ beantwortet: mehrere Datensätze mit demselben Code auswerten. Die Werte stammen aus den DWD-Dateien, Spalte `TNK`. In derselben Woche hatte der Fichtelberg sechs Frosttage, Chemnitz zwei. Hier stehen die Werte noch von Hand in einer Liste; im Live Hacking kommt der Dateiname als Parameter dazu.

### Kernbotschaft 2: Redundanz vermeiden

Eine Funktion für eine rote Stelle aus dem Einlesecode. Das Wissen über das Dateiformat steht dann an **einer** Stelle und hat einen **Namen**:

```python
def jahr_aus_datum(datum):
    return datum[0:4]

print(jahr_aus_datum("20240101"))
print(jahr_aus_datum("20240102"))
print(jahr_aus_datum("20240103"))
```
@Pyodide.eval

> [!NOTE] ❓ Frage
> Was ändert sich denn jetzt - Die kryptische `[0:4]` steht doch immer noch da? Richtig, aber sie steht jetzt **nur noch an einer Stelle**. Ändert sich das Format, ändern wir nur die Funktion `jahr_aus_datum`, nicht jede Stelle, an der `[0:4]` steht.

### Typische Fehlvorstellung: `def` führt die Funktion aus

> **Typische Fehlvorstellung:** _„Sobald Python die Zeile mit `def` erreicht, läuft die Funktion.“_

```python
def begruessung():
    print("Hallo Fichtelberg!")

print("Programmstart")
```
@Pyodide.eval

Ausgegeben wird nur `Programmstart`, und es gibt keine Fehlermeldung. `def` **definiert** die Funktion nur, wie ein Rezept, das man ins Kochbuch schreibt. Gekocht wird erst beim Aufruf `begruessung()`.

--{{0}}--
Daraus folgt auch: Eine Funktion muss definiert sein, bevor sie aufgerufen wird. Python liest das Programm von oben nach unten. Steht der Aufruf über dem `def`, kennt Python den Namen noch nicht und meldet `NameError`. Deshalb stehen Funktionen üblicherweise oben in der Datei, das Hauptprogramm unten.


## Sichtbarkeit von Daten

Variablen, die **in** einer Funktion entstehen, existieren nur während des Aufrufs:

```python
def zaehle_frost(werte):
    anzahl = 0
    for wert in werte:
        if wert != -999 and wert < 0:
            anzahl = anzahl + 1
    return anzahl

ergebnis = zaehle_frost([-1.9, 0.1, -4.2])
print(ergebnis)
print(anzahl)
```
@Pyodide.eval

Die letzte Zeile scheitert mit `NameError`: `anzahl` ist eine **lokale** Variable der Funktion. Nach dem Aufruf ist sie verschwunden, nur der Rückgabewert kommt heraus.

> [!NOTE] Merke
> Funktionen kapseln ihre Daten, wir sagen auch: sie haben eine **lokale Sichtbarkeit**. Variablen, die in einer Funktion entstehen, sind nur dort sichtbar. Sie heißen **lokale Variablen**. 

--{{0}}--
Das ist kein Mangel, sondern der eigentliche Nutzen: Eine Funktion kann intern beliebige Namen verwenden, ohne Variablen im restlichen Programm zu überschreiben. Wer das Hauptprogramm liest, muss nicht wissen, wie die Funktion innen aussieht. Auch der Parameter `werte` und die Schleifenvariable `wert` sind lokal. 

### Und umgekehrt - Daten von außen lesen?

Eine Funktion **kann** Variablen von draußen lesen. Das läuft, macht sie aber wieder zur Einzellösung:

```python
fichtelberg = [-1.9, -2.4, 0.1, -1.7, -1.7, -4.2, -11.9]

def zaehle_frost():
    anzahl = 0
    for wert in fichtelberg:        # liest die Liste von draußen
        if wert != -999 and wert < 0:
            anzahl = anzahl + 1
    return anzahl

print("Fichtelberg:", zaehle_frost())
```
@Pyodide.eval

> [!WARNING] Achtung
> Die Nutzung von globalen Variablen macht den Code unflexibel. Besser: die Liste als Parameter übergeben.

### Wann macht es Sinn?

Von draußen lesen ist sinnvoll für **Konstanten**: Werte, die für das ganze Programm gelten und sich nie ändern. Großbuchstaben zeigen das an.

```python
FEHLWERT = -999                     # Konstante: ändert sich nie

def zaehle_frost(werte):
    anzahl = 0
    for wert in werte:
        if wert != FEHLWERT and wert < 0:
            anzahl = anzahl + 1
    return anzahl

ergebnis = zaehle_frost([-1.9, 0.1, -999, -4.2])
print(ergebnis)
```
@Pyodide.eval

> [!NOTE] Merke
> **Daten**, die sich von Aufruf zu Aufruf ändern, kommen als Parameter herein. **Konstanten**, die für das ganze Programm gelten, stehen oben und dürfen gelesen werden, z. B. `FEHLWERT` oder `MINDESTTAGE` im Live Hacking.

--{{0}}--
Python prüft nicht, ob eine Konstante unverändert bleibt; die Großschreibung ist eine Verabredung unter Programmierern. Einer Variablen von draußen einen **neuen Wert zuzuweisen** geht dagegen nicht ohne Weiteres: Steht in einer Funktion `zaehler = zaehler + 1` für einen Zähler von draußen, meldet Python `UnboundLocalError`. Durch die Zuweisung wird `zaehler` in der ganzen Funktion lokal, und lokal hat es noch keinen Wert. Den **Inhalt** einer Liste oder eines Dictionaries von draußen zu ändern, etwa mit `append` oder `frost[jahr] = …`, geht dagegen ohne Meldung. Genau das wird im Live Hacking zur Falle. Mit dem Schlüsselwort `global` in der Funktion ließe sich das erzwingen. Sie brauchen es in diesem Kurs nicht: Ergebnisse kommen mit `return` heraus.

## Parameter und Rückgabewert

Parameter sind der Eingang einer Funktion, und es dürfen mehrere sein. Gegenüber `zaehle_frost` ist jetzt auch die **Grenze** einstellbar:

```python
def zaehle_unter(werte, grenze):
    anzahl = 0
    for wert in werte:
        if wert != -999 and wert < grenze:
            anzahl = anzahl + 1
    return anzahl

fichtelberg = [-1.9, -2.4, 0.1, -1.7, -1.7, -4.2, -11.9]  # 1.–7.1.2024
chemnitz = [3.1, 2.7, 5.9, 1.5, 2.6, -1.4, -5.7]          # dieselben Tage
print("Fichtelberg, Frost:", zaehle_unter(fichtelberg, 0))
print("Chemnitz, Frost:", zaehle_unter(chemnitz, 0))
print("Fichtelberg, strenger Frost:", zaehle_unter(fichtelberg, -10))
```
@Pyodide.eval

> **Noch allgemeiner:** Dieselbe Funktion zählt jetzt für jede Station **und** jede Grenze, Frost unter 0 °C ebenso wie strengen Frost unter −10 °C. Der Code der Funktion bleibt gleich, nur die Aufrufe ändern sich.

--{{0}}--
Eine andere Grenze setzen ist die nächste Frage von der Folie „Allgemeiner Code statt Einzellösung“: Was fest im Code stand, die 0, wird zum Parameter. Eine andere Datei auswerten löst das Live Hacking auf dieselbe Weise, mit dem Dateinamen als Parameter. Die Werte beim Aufruf heißen auch Argumente: `fichtelberg` und `0` im ersten Aufruf, `chemnitz` und `0` im zweiten. Sie werden der Reihe nach den Parametern zugeordnet, der erste Wert dem ersten Parameter. `return` beendet die Funktion sofort und gibt den Wert dahinter zurück. Was danach in der Funktion steht, wird nicht mehr ausgeführt.

### Optionale Parameter

Ein Parameter mit **Standardwert** ist optional. Lässt man das Argument beim Aufruf weg, gilt der Standardwert:

```python
def zaehle_unter(werte, grenze=0):
    anzahl = 0
    for wert in werte:
        if wert != -999 and wert < grenze:
            anzahl = anzahl + 1
    return anzahl

fichtelberg = [-1.9, -2.4, 0.1, -1.7, -1.7, -4.2, -11.9]
print(zaehle_unter(fichtelberg))
print(zaehle_unter(fichtelberg, -10))
print(zaehle_unter(fichtelberg, grenze=-10))
```
@Pyodide.eval

* Der erste Aufruf nutzt `grenze=0`: 6 Frosttage. Die beiden anderen setzen die Grenze auf −10 °C: 1 Tag strenger Frost.
* Optionale Parameter stehen **hinter** den Pflichtparametern.
* Sie kennen das schon: `round(171.24)` ergibt `171`, `round(171.24, 1)` ergibt `171.2`. Die Nachkommastellen sind ein optionaler Parameter.

--{{0}}--
Ein Standardwert lohnt sich, wenn ein Wert fast immer gleich ist: Frost heißt meist unter 0 °C, nur gelegentlich will man eine andere Grenze. Stünde der optionale Parameter vorne, also `def zaehle_unter(grenze=0, werte):`, meldet Python `SyntaxError: parameter without a default follows parameter with a default`. Eine Falle für später: Verwenden Sie keine Liste und kein Dictionary als Standardwert. Der Standardwert wird nur einmal beim `def` angelegt, und alle Aufrufe teilen sich dieselbe Liste. Bibliotheken nutzen optionale Parameter ausgiebig, `pd.read_csv` ab Vorlesung 10 hat Dutzende davon.

### Mehrere Rückgabewerte

Hinter `return` dürfen mehrere Werte stehen, durch Kommas getrennt. Beim Aufruf verteilt man sie **der Reihe nach** auf Namen:

```python
def frost_und_messtage(werte):
    frost = 0
    messtage = 0
    for wert in werte:
        if wert != -999:
            messtage = messtage + 1
            if wert < 0:
                frost = frost + 1
    return frost, messtage

fichtelberg = [-1.9, -2.4, 0.1, -1.7, -1.7, -4.2, -11.9]
frost, messtage = frost_und_messtage(fichtelberg)
print(frost, "Frosttage an", messtage, "Messtagen")
frost, _ = frost_und_messtage(fichtelberg)   # Messtage ignorieren
print(frost, "Frosttage")
```
@Pyodide.eval

<!-- data-type="none" -->
| Aufruf                                   | Ergebnis                                       |
| :--------------------------------------- | :--------------------------------------------- |
| `frost, messtage = frost_und_messtage(…)` | zwei Namen für zwei Werte: `6` und `7`         |
| `frost, _ = frost_und_messtage(…)`        | den zweiten Wert ignorieren                    |
| `ergebnis = frost_und_messtage(…)`        | **beide** als Paar: `(6, 7)`, `ergebnis[0]` ist `6` |
| `a, b, c = frost_und_messtage(…)`         | `ValueError: not enough values to unpack`      |

Links müssen so viele Namen stehen, wie die Funktion Werte liefert, oder genau einer.

--{{0}}--
Der Unterstrich `_` ist ein gewöhnlicher Name. Programmierer verwenden ihn als Verabredung für „brauche ich nicht“. Berechnet wird der ignorierte Wert trotzdem, die Funktion weiß nichts davon. Tückisch ist die dritte Zeile: Wer nur einen Namen schreibt, bekommt keine Fehlermeldung, sondern ein Paar in runden Klammern, ein sogenanntes Tupel. Spätestens bei `ergebnis + 1` meldet Python einen `TypeError`. Im Live Hacking gibt `auswerten` auf genau diese Weise Frost- und Messtage zurück, dort als zwei Dictionaries.

### Typische Fehlvorstellung: `return` steht am Ende

> **Typische Fehlvorstellung:** _„`return` gibt das Ergebnis zurück, wenn die Schleife fertig ist.“_

Dieselbe Funktion, nur `return anzahl` ist eine Stufe weiter eingerückt:

```python
def zaehle_unter(werte, grenze):
    anzahl = 0
    for wert in werte:
        if wert != -999 and wert < grenze:
            anzahl = anzahl + 1
        return anzahl

fichtelberg = [-1.9, -2.4, 0.1, -1.7, -1.7, -4.2, -11.9]
print("Frosttage:", zaehle_unter(fichtelberg, 0))
```
@Pyodide.eval

Legen Sie sich fest, **bevor** Sie das Programm ausführen: Was wird ausgegeben?

[( )] `Frosttage: 6`
[(X)] `Frosttage: 1`
[( )] `Frosttage: 0`
[( )] eine Fehlermeldung, weil `return` in der Schleife steht
***
`return` steht jetzt **in** der Schleife. Python prüft den ersten Wert (-1.9 ist Frost, `anzahl` wird 1) und kommt dann zu `return`. Die Funktion endet sofort, die übrigen sechs Werte werden nie angeschaut.

Die Funktion liefert so immer nur 0 oder 1, je nach erstem Wert, und das ohne Fehlermeldung. `zaehle_unter(fichtelberg, -10)` ergibt 0 statt 1. Die Einrückung entscheidet, wohin eine Zeile gehört, wie bei `if` und `for` in Vorlesung 03.
***

### Typische Fehlvorstellung: `print` gibt etwas zurück

> **Typische Fehlvorstellung:** _„Was eine Funktion ausgibt, kann ich weiterverwenden.“_

```python
def mittelwert(werte):
    print(sum(werte) / len(werte))

m = mittelwert([2.5, -1.5, 0.5])
print("Ergebnis:", m)
```
@Pyodide.eval

Die letzte Zeile gibt `Ergebnis: None` aus, ohne Fehlermeldung. `print` zeigt den Wert nur auf dem Bildschirm an, für Sie, nicht für das Programm. Zurückgegeben wird nur, was hinter `return` steht. Fehlt `return`, gibt die Funktion den besonderen Wert **`None`** zurück: „nichts“.

Die Zahl `0.5` erscheint trotzdem auf dem Bildschirm, aus dem `print` **in** der Funktion. Das macht den Fehler so tückisch. Spätestens bei `m + 1` gibt es einen `TypeError`.

Richtig: `return sum(werte) / len(werte)`.

--{{0}}--
Ein verwandter Fehler: Die Funktion gibt richtig mit `return` zurück, aber der Aufruf steht allein in einer Zeile, etwa `mittelwert(werte)` ohne `m =` davor. Dann wird gerechnet, und das Ergebnis ist sofort wieder weg. Ein Rückgabewert landet nirgends von selbst, man muss ihn einer Variablen zuweisen oder direkt weiterverwenden. `None` ist ein eigener Datentyp mit genau einem Wert. Er bedeutet „hier ist nichts“. Im Live Hacking nutzen wir ihn absichtlich: Eine Funktion, die für einen Zeitraum keinen Mittelwert bilden kann, gibt `None` zurück statt einer erfundenen Zahl.

### Typische Fehlvorstellung: Namen müssen passen

> **Typische Fehlvorstellung:** _„Der Wert, den ich übergebe, muss genauso heißen wie der Parameter.“_

Alle drei Aufrufe der Funktion `zaehle_unter(werte, grenze)` von oben funktionieren:

```python
zaehle_unter(fichtelberg, 0)               # Liste heißt fichtelberg
zaehle_unter([-3.0, 1.0], -1)              # Liste hat gar keinen Namen
zaehle_unter(werte=fichtelberg, grenze=0)  # Parameter beim Namen genannt
```

Beim Aufruf wird der **Wert** übergeben, nicht der Name. In der Funktion heißt er dann `werte`, egal, wie er außerhalb hieß. Die ersten beiden Aufrufe ordnen die Werte der Reihe nach zu. Die dritte Variante nennt die Parameter ausdrücklich mit `name=wert`; das macht lange Aufrufe lesbarer und schützt vor vertauschten Werten (nächste Folie).

### Typische Fehlvorstellung: Python prüft die Reihenfolge

> **Typische Fehlvorstellung:** _„Wenn ich die Argumente vertausche, meldet Python einen Fehler.“_

```python
def anteil(teil, gesamt):
    return round(teil / gesamt * 100, 1)

print(anteil(6, 7), "Prozent Frosttage")   # 6 von 7 Tagen
print(anteil(7, 6), "Prozent Frosttage")   # vertauscht
```
@Pyodide.eval

Keine Fehlermeldung, nur 116.7 statt 85.7 Prozent. Python ordnet die Werte **der Reihe nach** zu. Beide sind Zahlen, also passt für Python alles. Hier fällt der Fehler nur auf, weil es mehr als 100 Prozent nicht gibt.

Abhilfe: bei gleichartigen Argumenten die Parameter nennen, dann ist die Reihenfolge egal: `anteil(gesamt=7, teil=6)` ergibt 85.7.

--{{0}}--
Im Live Hacking bekommt `mittel_frost` zwei Dictionaries, `frost` und `messtage`. Vertauscht man sie, liefert die Funktion für den Fichtelberg `None` statt 171.2, wieder ohne Meldung: In der Funktion heißen dann die Frosttage `messtage`, und kein Jahr hat 300 Frosttage. Dasselbe gilt links vom Gleichheitszeichen: Vertauscht man in `frost, messtage = auswerten(...)` die Namen, rechnet das Programm still weiter.

## Üben: Fehler finden bei Funktionen

Jedes der vier Programme enthält einen Fehler, Programm 2 sogar zwei. Zwei melden einen Fehler, zwei laufen ohne Meldung falsch. Lesen Sie zuerst den Code, dann führen Sie ihn aus.

--{{0}}--
Fehlermeldungen lesen Sie seit Vorlesung 02: erst die letzte Zeile mit der Art des Fehlers, dann die Zeile darüber, wo er auftritt. Bei Funktionen nennt die Meldung oft zwei Stellen: zuerst die Zeile mit dem Aufruf, darunter die Zeile in der Funktion, in der es tatsächlich knallt. In Programm 2 erscheint der zweite Fehler erst, wenn der erste behoben ist, wie bei „Ein Fehler nach dem anderen“ in Vorlesung 03. Gefährlicher sind die beiden Programme, die ohne Meldung durchlaufen. Ein falsches Ergebnis bemerkt nur, wer vorher überlegt hat, was herauskommen sollte. Das ist derselbe Faden wie bei Freiberg 1948 in Vorlesung 06.

**1.** Frosttage am Fichtelberg zählen, richtig wäre `Frosttage: 6`.

```python
def zaehle_unter(werte, grenze):
    anzahl = 0
    for wert in werte:
        if wert != -999 and wert < grenze:
            anzahl = anzahl + 1
    return anzahl

fichtelberg = [-1.9, -2.4, 0.1, -1.7, -1.7, -4.2, -11.9]
print("Frosttage:", zaehle_unter(fichtelberg))
```
@Pyodide.eval

**2.** Kältesten und wärmsten Tag in Chemnitz finden, richtig wäre −5.7 und 5.9.

```python
def kaeltester_waermster(werte):
    return mi(werte), max(werte)

chemnitz = [3.1, 2.7, 5.9, 1.5, 2.6, -1.4, -5.7]
kalt, warm, mittel = kaeltester_waermster(chemnitz)
print("Kältester Tag:", kalt, "Wärmster Tag:", warm)
```
@Pyodide.eval

**3.** Frosttage an beiden Stationen zählen, richtig wäre 6 und 2.

```python
def zaehle_frost(werte):
    anzahl = 0
    for wert in fichtelberg:
        if wert < 0:
            anzahl = anzahl + 1
    return anzahl

fichtelberg = [-1.9, -2.4, 0.1, -1.7, -1.7, -4.2, -11.9]
chemnitz = [3.1, 2.7, 5.9, 1.5, 2.6, -1.4, -5.7]
print("Fichtelberg:", zaehle_frost(fichtelberg))
print("Chemnitz:", zaehle_frost(chemnitz))
```
@Pyodide.eval

**4.** Mittlere Tiefsttemperatur in Chemnitz, richtig wäre 1.2.

```python
def mittelwert(werte):
    return round(sum(werte) / len(werte), 1)

chemnitz = [3.1, 2.7, 5.9, 1.5, 2.6, -1.4, -5.7]
print("Mittelwert Chemnitz:", mittelwert)
```
@Pyodide.eval

<details>
<summary>**Lösung**</summary>

1. `TypeError: zaehle_unter() missing 1 required positional argument: 'grenze'`: Der Aufruf liefert nur einen Wert, die Funktion erwartet zwei. Richtig: `zaehle_unter(fichtelberg, 0)`, oder ein Standardwert `grenze=0` wie bei „Optionale Parameter“.
2. Zwei Fehler nacheinander. Zuerst `NameError: name 'mi' is not defined. Did you mean: 'min'?`: Die Meldung nennt den Aufruf in Zeile 5 **und** die Zeile 2 in der Funktion, dort steht der Tippfehler. Nach der Korrektur zu `min` folgt `ValueError: not enough values to unpack (expected 3, got 2)`: Die Funktion gibt zwei Werte zurück, links stehen drei Namen. Richtig: `kalt, warm = kaeltester_waermster(chemnitz)`.
3. Ausgabe `Chemnitz: 6`, ohne Fehlermeldung: Die Schleife läuft über `fichtelberg` statt über den Parameter `werte`. Python nimmt die Liste von draußen, für den Fichtelberg stimmt das Ergebnis zufällig. Richtig: `for wert in werte:`. Testen Sie eine Funktion deshalb mit zwei verschiedenen Eingaben.
4. Ausgabe `<function mittelwert at 0x…>`, ohne Fehlermeldung: Ohne Klammern wird die Funktion nicht aufgerufen, Python zeigt nur, dass es sie gibt. Richtig: `mittelwert(chemnitz)`.

</details>

## Live Hacking: Das lange Skript zerlegen

> [!NOTE] ❓ Aufgabe
>
> _Ist der Rückgang der Frosttage auf dem Fichtelberg eine Ausnahme, oder zeigt Chemnitz dasselbe?_
>
> Machen Sie aus der Frostzählung des langen Skripts Funktionen und vergleichen Sie die Mittelwerte 1961–1990 und 1995–2024 für den Fichtelberg und Chemnitz.

> **Live Hacking (≈ 20 min).** Diesen Abschnitt entwickeln wir in der Vorlesung gemeinsam. Die Schritte unten zeigen die typischen Irrwege.

--{{0}}--
Wir nehmen uns den Frost-Teil des langen Skripts vor, mit den Messtagen aus Ihrer Vorbereitungsaufgabe. Höchstwerte und Ergebnisdatei lassen wir heute weg, das Prinzip ist dasselbe. Die vollständig zerlegte Fassung mit allen Teilen finden Sie in `examples/07_Funktionen/auswertung.py`. Den Zeitraum 1891 bis 1920 aus Vorlesung 06 vergleichen wir heute nicht: In der Chemnitzer Datei fehlen die Jahre 1902 bis 1934 ganz, für diesen Zeitraum blieben nur zehn Jahre.

### Pseudocode - Was wiederholt sich?

> **Wie würden Sie vorgehen?**
>
> * Welche Zeilen unterscheiden sich in den beiden Blöcken des langen Skripts? Das war Ihre dritte Vorbereitungsaufgabe.
> * Was muss eine Funktion also bekommen, und was muss sie zurückgeben?
> * Was rechnen wir danach mit den Ergebnissen aus?

                                     {{1}}
*******************************************************************************

Nur die **Dateinamen** unterscheiden sich. Die Ergebnisdatei lassen wir heute weg, der Name der Messdatei wird zum Parameter:

```text
auswerten(dateiname)                  liefert frost und messtage
mittel_frost(frost, messtage, start)  liefert den Mittelwert über 30 Jahre

Hauptprogramm:
    Für jede Station:
        auswerten
        Für die Startjahre 1961 und 1995: mittel_frost ausgeben
```

*******************************************************************************

### Schritt 1 - Die Dictionaries nach draußen

Der Frost-Teil des langen Skripts wird zur Funktion `auswerten(dateiname)`. Ohne `return` wären `frost` und `messtage` nach dem Aufruf verschwunden, ein `NameError` wie auf der Folie „Sichtbarkeit von Daten“. Naheliegende Abhilfe: beide Dictionaries **vor** der Funktion anlegen. Und gleich noch Chemnitz dazu:

```python -hole_daten.py
import os
import urllib.request

basis = "https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/"
dateien = ["data/fichtelberg/produkt_klima_tag_18900801_20251231_01358.txt",
           "data/chemnitz/produkt_klima_tag_18820101_20251231_00853.txt"]
for dateiname in dateien:
    os.makedirs(os.path.dirname(dateiname), exist_ok=True)
    urllib.request.urlretrieve(basis + dateiname, dateiname)
```
<!-- data-marker="4 0 4 200 info fullLine; 5 0 5 200 info fullLine;" -->
```python main.py
FICHTELBERG = ("data/fichtelberg/"
               "produkt_klima_tag_18900801_20251231_01358.txt")
CHEMNITZ = ("data/chemnitz/"
            "produkt_klima_tag_18820101_20251231_00853.txt")
frost = {}
messtage = {}

def auswerten(dateiname):
    with open(dateiname) as datei:
        datei.readline()
        for zeile in datei:
            teile = zeile.split(";")
            jahr = teile[1][0:4]
            minimum = float(teile[16])
            if jahr not in frost:
                frost[jahr] = 0
                messtage[jahr] = 0
            if minimum != -999:
                messtage[jahr] = messtage[jahr] + 1
                if minimum < 0:
                    frost[jahr] = frost[jahr] + 1

auswerten(FICHTELBERG)
print("Fichtelberg 2024:", frost["2024"])
auswerten(CHEMNITZ)
print("Chemnitz 2024:", frost["2024"])
```
@LIA.eval(`["hole_daten.py", "main.py"]`, `none`, `sh -c "python3 hole_daten.py && python3 main.py"`)

Die letzten Zeilen werten erst den Fichtelberg, dann Chemnitz aus und geben jeweils `frost["2024"]` aus. Für den Fichtelberg kennen wir 127 aus Vorlesung 03. Legen Sie sich fest, **bevor** Sie das Programm ausführen: Was meldet es für Chemnitz?

[( )] weniger als 127, Chemnitz liegt rund 800 Meter tiefer
[(X)] mehr als 127
[( )] eine Fehlermeldung, weil `frost` außerhalb der Funktion steht
***
`Chemnitz 2024: 178`, ohne Fehlermeldung. Im wärmeren Tal mehr Frosttage als auf dem Berg? Das kann nicht stimmen.

Findet Python `frost` nicht in der Funktion, nimmt es das Dictionary von draußen. `frost[jahr] = …` weist nicht `frost` einen neuen Wert zu, sondern ändert einen **Eintrag** in diesem Dictionary, und das erlaubt Python ohne Meldung. Anders `frost = {}` in der Funktion: Das legt ein neues, lokales `frost` an.
***

                                     {{1}}
*******************************************************************************

Beide Aufrufe zählen in **dasselbe** Dictionary. Chemnitz hatte 2024 nur 51 Frosttage, die Funktion hat sie zu den 127 vom Fichtelberg addiert:

<!-- style="max-width: 600px; display: block; margin: auto" -->
```ascii
 auswerten(FICHTELBERG) --- 127 dazu ---+
                                        |
                                        v
                      +-----------------------------------+
                      | frost (außerhalb der Funktion)    |
                      |   2024: 178, also 127 und 51      |
                      +-----------------------------------+
                                        ^
                                        |
 auswerten(CHEMNITZ) ------ 51 dazu ----+
```

> **Regel:** Was eine Funktion braucht, bekommt sie als Parameter oder legt sie selbst an. Was sie liefert, gibt sie mit `return` zurück. Ausnahme: Konstanten wie `MINDESTTAGE`, die oben im Programm stehen und sich nie ändern.

*******************************************************************************

--{{0}}--
Für eine einzige Station hätte diese Abhilfe funktioniert, und genau das macht sie gefährlich: Der Fehler zeigt sich erst beim zweiten Aufruf, und auch dann ohne Fehlermeldung. Bemerkt haben wir ihn nur, weil wir wissen, dass es im Tal weniger Frost gibt als auf dem Berg. Eine Plausibilitätsprüfung mit Vorwissen ist oft die schnellste Kontrolle.

--{{0}}--
Die Namen `FICHTELBERG` und `CHEMNITZ` in Großbuchstaben sind eine Vereinbarung unter Programmierenden: Großbuchstaben bedeuten „dieser Wert ändert sich im Programm nicht“. Python selbst behandelt sie wie jede andere Variable. Die Klammern um die beiden Textteile erlauben es, einen langen Dateinamen auf zwei Zeilen zu verteilen. Python setzt die Teile wieder zusammen.

### Schritt 2 - Ergebnisse mit return

`frost` und `messtage` zurück in die Funktion, am Ende `return frost, messtage`. Die Stationen stehen jetzt in einem Dictionary: Name → Datei. Farbig: was sich gegenüber Schritt 1 geändert hat.

```python -hole_daten.py
import os
import urllib.request

basis = "https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/"
dateien = ["data/fichtelberg/produkt_klima_tag_18900801_20251231_01358.txt",
           "data/chemnitz/produkt_klima_tag_18820101_20251231_00853.txt"]
for dateiname in dateien:
    os.makedirs(os.path.dirname(dateiname), exist_ok=True)
    urllib.request.urlretrieve(basis + dateiname, dateiname)
```
<!-- data-marker="0 0 0 200 info fullLine; 1 0 1 200 info fullLine; 2 0 2 200 info fullLine; 3 0 3 200 info fullLine; 4 0 4 200 info fullLine; 5 0 5 200 info fullLine; 8 0 8 200 info fullLine; 9 0 9 200 info fullLine; 23 0 23 200 info fullLine; 26 0 26 200 info fullLine; 27 0 27 200 info fullLine; 28 0 28 200 info fullLine; 29 0 29 200 info fullLine;" -->
```python main.py
STATIONEN = {
    "Fichtelberg": ("data/fichtelberg/"
                    "produkt_klima_tag_18900801_20251231_01358.txt"),
    "Chemnitz": ("data/chemnitz/"
                 "produkt_klima_tag_18820101_20251231_00853.txt"),
}

def auswerten(dateiname):
    frost = {}
    messtage = {}
    with open(dateiname) as datei:
        datei.readline()
        for zeile in datei:
            teile = zeile.split(";")
            jahr = teile[1][0:4]
            minimum = float(teile[16])
            if jahr not in frost:
                frost[jahr] = 0
                messtage[jahr] = 0
            if minimum != -999:
                messtage[jahr] = messtage[jahr] + 1
                if minimum < 0:
                    frost[jahr] = frost[jahr] + 1
    return frost, messtage


for name in STATIONEN:
    frost, messtage = auswerten(STATIONEN[name])
    print(name, "2024:", frost["2024"], "Frosttage an",
          messtage["2024"], "Messtagen")
```
@LIA.eval(`["hole_daten.py", "main.py"]`, `none`, `sh -c "python3 hole_daten.py && python3 main.py"`)

* `return frost, messtage` gibt **zwei** Werte zurück, wie auf der Folie „Mehrere Rückgabewerte“. Die Reihenfolge muss stimmen, Python prüft sie nicht.
* Jeder Aufruf legt **neue**, leere Dictionaries an. Fichtelberg 127, Chemnitz 51.
* Alles steht in **einer** Datei, wie bei Ihnen in Visual Studio Code: Konstanten und Funktionen oben, das Hauptprogramm unten.

--{{0}}--
Dass die Namen draußen wieder `frost` und `messtage` heißen, ist Zufall und Bequemlichkeit. Sie könnten auch `frost_tage` heißen, es kommt nur auf die Reihenfolge an. Wie man Funktionen auf mehrere Dateien verteilt, damit andere Programme sie mitbenutzen können, lernen Sie in Vorlesung 09.

### Schritt 3 - Mittelwerte als zweite Funktion

Das Mittelwertmuster aus Vorlesung 06 wird zur Funktion `mittel_frost`. Es zählen nur Jahre mit mindestens 300 Messtagen. Neu ist farbig markiert:

```python -hole_daten.py
import os
import urllib.request

basis = "https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/"
dateien = ["data/fichtelberg/produkt_klima_tag_18900801_20251231_01358.txt",
           "data/chemnitz/produkt_klima_tag_18820101_20251231_00853.txt"]
for dateiname in dateien:
    os.makedirs(os.path.dirname(dateiname), exist_ok=True)
    urllib.request.urlretrieve(basis + dateiname, dateiname)
```
<!-- data-marker="0 0 0 200 info fullLine; 27 0 27 200 info fullLine; 28 0 28 200 info fullLine; 29 0 29 200 info fullLine; 30 0 30 200 info fullLine; 31 0 31 200 info fullLine; 32 0 32 200 info fullLine; 33 0 33 200 info fullLine; 34 0 34 200 info fullLine; 35 0 35 200 info fullLine; 40 0 40 200 info fullLine; 41 0 41 200 info fullLine; 42 0 42 200 info fullLine;" -->
```python main.py
MINDESTTAGE = 300
STATIONEN = {
    "Fichtelberg": ("data/fichtelberg/"
                    "produkt_klima_tag_18900801_20251231_01358.txt"),
    "Chemnitz": ("data/chemnitz/"
                 "produkt_klima_tag_18820101_20251231_00853.txt"),
}

def auswerten(dateiname):
    frost = {}
    messtage = {}
    with open(dateiname) as datei:
        datei.readline()
        for zeile in datei:
            teile = zeile.split(";")
            jahr = teile[1][0:4]
            minimum = float(teile[16])
            if jahr not in frost:
                frost[jahr] = 0
                messtage[jahr] = 0
            if minimum != -999:
                messtage[jahr] = messtage[jahr] + 1
                if minimum < 0:
                    frost[jahr] = frost[jahr] + 1
    return frost, messtage


def mittel_frost(frost, messtage, start):
    summe = 0
    anzahl = 0
    for jahr in range(start, start + 30):
        schluessel = str(jahr)        # Schlüssel sind Text: "1961"
        if schluessel in frost and messtage[schluessel] >= MINDESTTAGE:
            summe = summe + frost[schluessel]
            anzahl = anzahl + 1
    return round(summe / anzahl, 1)


for name in STATIONEN:
    frost, messtage = auswerten(STATIONEN[name])
    for start in [1961, 1995]:
        print(name, start, "bis", start + 29, "→",
              mittel_frost(frost, messtage, start), "Frosttage")
```
@LIA.eval(`["hole_daten.py", "main.py"]`, `none`, `sh -c "python3 hole_daten.py && python3 main.py"`)

Wozu die Mindesttage? Jahre mit weniger als 300 Messtagen:

<!-- data-type="none" -->
| Station     | unvollständige Jahre (Messtage)      | 1961–1990 und 1995–2024 |
| :---------- | :----------------------------------- | :---------------------- |
| Fichtelberg | 1890 (132), 1891 (275), 1915 (92)    | alle vollständig        |
| Chemnitz    | 1901 (151), 1939 (243), 1945 (59), 1946 (214) | alle vollständig, aber 1976 umgezogen (357 → 416 m) |

In unseren Zeiträumen ändert die Prüfung nichts. Wer `start` ändert, ist trotzdem geschützt: 1915 zählte sonst mit 92 Messtagen wie ein ganzes Jahr. Einen Umzug der Station erkennt die Prüfung dagegen nicht.

> [!NOTE] Merke
> **Schon 3 Funktionen! Langsam wird es unübersichtlich - zumal die Namen nicht immer aussagekräftig sind - Fügen Sie Kommentare ein, die erklären, was eine Funktion tut.** 

                                     {{1}}
*******************************************************************************

<!-- data-type="none" -->
| Station     | 1961–1990 | 1995–2024 | Rückgang                  |
| :---------- | --------: | --------: | :------------------------ |
| Fichtelberg |     171,2 |     154,7 | 16,5 Tage, knapp 10 %     |
| Chemnitz    |      94,6 |      79,6 | 15,0 Tage, knapp 16 %     |

**Antwort auf die Leitfrage:** Der Fichtelberg ist keine Ausnahme. Auch in Chemnitz fehlen heute rund 15 Frosttage, gemessen am Ausgangswert sogar mehr. Das sind zwei Stationen, noch kein Beweis für ganz Sachsen.

Die 28 Tage aus Vorlesung 06 bezogen sich auf 1891–1920. Für Chemnitz fehlen die Jahre 1902–1934, deshalb vergleichen wir heute ab 1961.

*******************************************************************************

--{{0}}--
`MINDESTTAGE` steht als Konstante oben, damit man die Grenze an einer Stelle ändern kann. Sie gilt für alle Stationen gleich, deshalb ist sie kein Parameter. Die Prozentangaben: 16,5 von 171,2 sind 9,6 Prozent, 15,0 von 94,6 sind 15,9 Prozent. In absoluten Tagen ist der Rückgang an beiden Orten fast gleich, Chemnitz hatte aber von vornherein weniger Frosttage zu verlieren. Eine Einschränkung verrät erst die Metadatendatei: Die Station Chemnitz ist 1976 umgezogen, von 357 auf 416 Meter Höhe. Der Zeitraum 1961 bis 1990 mischt also zwei Standorte. Solche Stationswechsel können eine Messreihe verfälschen; in Vorlesung 14 kommen wir darauf zurück.

### Schritt 4 - Eine dritte Station

Freiberg ist **ein Eintrag** im Dictionary, sonst ändert sich nichts:

```python -hole_daten.py
import os
import urllib.request

basis = "https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/"
dateien = ["data/fichtelberg/produkt_klima_tag_18900801_20251231_01358.txt",
           "data/chemnitz/produkt_klima_tag_18820101_20251231_00853.txt",
           "data/freiberg/produkt_klima_tag_19450701_19930430_01441.txt"]
for dateiname in dateien:
    os.makedirs(os.path.dirname(dateiname), exist_ok=True)
    urllib.request.urlretrieve(basis + dateiname, dateiname)
```
<!-- data-marker="6 0 6 200 info fullLine; 7 0 7 200 info fullLine;" -->
```python main.py
MINDESTTAGE = 300
STATIONEN = {
    "Fichtelberg": ("data/fichtelberg/"
                    "produkt_klima_tag_18900801_20251231_01358.txt"),
    "Chemnitz": ("data/chemnitz/"
                 "produkt_klima_tag_18820101_20251231_00853.txt"),
    "Freiberg": ("data/freiberg/"
                 "produkt_klima_tag_19450701_19930430_01441.txt"),
}

def auswerten(dateiname):
    frost = {}
    messtage = {}
    with open(dateiname) as datei:
        datei.readline()
        for zeile in datei:
            teile = zeile.split(";")
            jahr = teile[1][0:4]
            minimum = float(teile[16])
            if jahr not in frost:
                frost[jahr] = 0
                messtage[jahr] = 0
            if minimum != -999:
                messtage[jahr] = messtage[jahr] + 1
                if minimum < 0:
                    frost[jahr] = frost[jahr] + 1
    return frost, messtage


def mittel_frost(frost, messtage, start):
    summe = 0
    anzahl = 0
    for jahr in range(start, start + 30):
        schluessel = str(jahr)        # Schlüssel sind Text: "1961"
        if schluessel in frost and messtage[schluessel] >= MINDESTTAGE:
            summe = summe + frost[schluessel]
            anzahl = anzahl + 1
    return round(summe / anzahl, 1)


for name in STATIONEN:
    frost, messtage = auswerten(STATIONEN[name])
    for start in [1961, 1995]:
        print(name, start, "bis", start + 29, "→",
              mittel_frost(frost, messtage, start), "Frosttage")
```
@LIA.eval(`["hole_daten.py", "main.py"]`, `none`, `sh -c "python3 hole_daten.py && python3 main.py"`)

Die Freiberger Temperaturreihe in unserer Datei endet im April 1993. Für 1995 bis 2024 bricht das Programm ab: `ZeroDivisionError: division by zero`. Kein einziges Jahr erfüllt die Bedingung, `anzahl` bleibt 0. Abhilfe in `mittel_frost`, vor der Division:

```python
    if anzahl == 0:
        return None
```

Warum nicht `return 0`? Null Frosttage wäre eine Aussage über das Wetter. `None` sagt ehrlich: Für diesen Zeitraum gibt es keinen Wert. Das ist dieselbe Unterscheidung wie bei Freiberg 1948 in Vorlesung 06.

--{{0}}--
Die Prüfung `if anzahl == 0` sagt genau, welchen Fall wir erwarten, und behandelt ihn dort, wo er entsteht. In Vorlesung 09 lernen Sie mit `try` und `except` einen zweiten Weg kennen, für Fehler, die man nicht vorher prüfen kann, etwa ob eine Datei lesbar ist.

### Ergebnis

Mit der Abhilfe aus Schritt 4 (farbig) und Docstrings:

```python -hole_daten.py
import os
import urllib.request

basis = "https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/"
dateien = ["data/fichtelberg/produkt_klima_tag_18900801_20251231_01358.txt",
           "data/chemnitz/produkt_klima_tag_18820101_20251231_00853.txt",
           "data/freiberg/produkt_klima_tag_19450701_19930430_01441.txt"]
for dateiname in dateien:
    os.makedirs(os.path.dirname(dateiname), exist_ok=True)
    urllib.request.urlretrieve(basis + dateiname, dateiname)
```
<!-- data-marker="39 0 39 200 info fullLine; 40 0 40 200 info fullLine;" -->
```python main.py
MINDESTTAGE = 300          # weniger Messtage: Jahr zählt nicht
STATIONEN = {
    "Fichtelberg": ("data/fichtelberg/"
                    "produkt_klima_tag_18900801_20251231_01358.txt"),
    "Chemnitz": ("data/chemnitz/"
                 "produkt_klima_tag_18820101_20251231_00853.txt"),
    "Freiberg": ("data/freiberg/"
                 "produkt_klima_tag_19450701_19930430_01441.txt"),
}

def auswerten(dateiname):
    """Frosttage und Messtage pro Jahr aus einer DWD-Datei."""
    frost = {}
    messtage = {}
    with open(dateiname) as datei:
        datei.readline()
        for zeile in datei:
            teile = zeile.split(";")
            jahr = teile[1][0:4]
            minimum = float(teile[16])
            if jahr not in frost:
                frost[jahr] = 0
                messtage[jahr] = 0
            if minimum != -999:
                messtage[jahr] = messtage[jahr] + 1
                if minimum < 0:
                    frost[jahr] = frost[jahr] + 1
    return frost, messtage


def mittel_frost(frost, messtage, start):
    """Mittlere Frosttage über 30 Jahre ab start, None ohne Daten."""
    summe = 0
    anzahl = 0
    for jahr in range(start, start + 30):
        schluessel = str(jahr)        # Schlüssel sind Text: "1961"
        if schluessel in frost and messtage[schluessel] >= MINDESTTAGE:
            summe = summe + frost[schluessel]
            anzahl = anzahl + 1
    if anzahl == 0:
        return None
    return round(summe / anzahl, 1)


for name in STATIONEN:
    frost, messtage = auswerten(STATIONEN[name])
    for start in [1961, 1995]:
        print(name, start, "bis", start + 29, "→",
              mittel_frost(frost, messtage, start), "Frosttage")
```
@LIA.eval(`["hole_daten.py", "main.py"]`, `none`, `sh -c "python3 hole_daten.py && python3 main.py"`)

<!-- data-type="none" -->
| Vorher (Vorlesung 06)                    | Nachher                                              |
| :--------------------------------------- | :--------------------------------------------------- |
| zwei kopierte Blöcke                     | eine Funktion `auswerten`, für jede Station aufgerufen |
| Messtage an zwei Stellen nachtragen      | eine Konstante `MINDESTTAGE`, eine Bedingung          |
| dritte Station: einen Block kopieren     | dritte Station: ein Eintrag in `STATIONEN`            |
| um das Programm zu verstehen, alles lesen | Hauptprogramm lesen, Funktionen nur bei Bedarf       |

--{{0}}--
Freiberg 1961 bis 1990 hat 91,5 Frosttage im Mittel, ähnlich wie Chemnitz. Für 1995 bis 2024 steht dort `None`. Schöner wäre die Ausgabe „keine Daten“; das ist eine kleine Übung für zu Hause. Die vollständige Fassung mit Höchstwerten und Ergebnisdateien liegt in `examples/07_Funktionen/auswertung.py`.

### Kommentare und Docstrings

Drei Funktionen, ein Hauptprogramm: Ohne Erklärung versteht das in drei Wochen niemand mehr, auch Sie selbst nicht.

<!-- data-type="none" -->
| | `# Kommentar` (Vorlesung 02) | `"""Docstring"""` |
| :-- | :-- | :-- |
| steht | hinter `#`, überall | in der ersten Zeile unter `def` |
| für | wer den Code **liest** | wer die Funktion **benutzt** |
| sagt | **warum** etwas so ist | **was** hineingeht und herauskommt |

```python
def mittel_frost(frost, messtage, start):
    """Mittlere Frosttage über 30 Jahre ab start.

    frost und messtage: Dictionaries, Jahr als Text -> Anzahl.
    Gibt None zurück, wenn kein Jahr genug Messtage hat.
    """
    ...                       # Rumpf wie im Ergebnis

help(mittel_frost)
```
@Pyodide.eval

> Ein Kommentar wiederholt nicht den Code. `anzahl = anzahl + 1  # anzahl um 1 erhöhen` sagt nichts Neues, `str(jahr)  # Schlüssel sind Text: "1961"` erklärt eine Falle.

--{{0}}--
Die drei Punkte `...` stehen hier nur als Platzhalter für den Rumpf, damit das Beispiel kurz bleibt; Python akzeptiert sie als leere Anweisung. `help` zeigt den Docstring an, genauso wie bei eingebauten Funktionen: Probieren Sie `help(round)`. In Visual Studio Code erscheint der Docstring auch, wenn Sie mit der Maus über den Namen der Funktion fahren. Spätestens wenn Funktionen in Vorlesung 09 in eigene Dateien wandern, ist der Docstring oft das Einzige, was andere von ihr lesen.

## Kontrollfragen

**Was gibt dieses Programm aus?**

```python
def verdopple(x):
    x = x * 2
    return x

x = 5
y = verdopple(x)
print(x, y)
```

[( )] `10 10`
[(X)] `5 10`
[( )] `5 5`
[( )] eine Fehlermeldung, weil `x` zweimal vorkommt
***
Das `x` in der Funktion ist ein **anderes** `x` als das im Hauptprogramm: ein lokaler Parameter, der beim Aufruf den Wert 5 bekommt. Die Funktion ändert nur ihr eigenes `x`. Das `x` draußen bleibt 5. Anders in Schritt 1 des Live Hackings: Dort hat die Funktion kein eigenes `frost` angelegt, sondern mit `frost[jahr] = …` das Dictionary von draußen verändert.
***

**Und dieses Programm?**

```python
def ergaenze(werte):
    werte.append(-999)
    return len(werte)

januar = [-1.9, 0.1]
n = ergaenze(januar)
print(n, januar)
```

[( )] `3 [-1.9, 0.1]`
[(X)] `3 [-1.9, 0.1, -999]`
[( )] `2 [-1.9, 0.1]`
[( )] eine Fehlermeldung, weil `werte` lokal ist
***
`werte` ist ein neuer Name für **dieselbe** Liste, die draußen `januar` heißt. `append` verändert diese Liste, nicht eine Kopie. Bei `verdopple` war es anders: `x = x * 2` erzeugt einen neuen Wert und hängt nur den lokalen Namen um. Methoden wie `append` verändern Listen und Dictionaries dagegen dort, wo sie liegen.
***

**Welche Aussagen stimmen?**

[[X]] Eine Funktion ohne `return` gibt `None` zurück.
[[ ]] `print` in einer Funktion gibt den Wert an den Aufrufer zurück.
[[X]] Nach `return` wird der Rest der Funktion nicht mehr ausgeführt.
[[X]] Eine Funktion muss definiert sein, bevor sie aufgerufen wird.
[[ ]] Lokale Variablen einer Funktion sind nach dem Aufruf im Hauptprogramm verfügbar.
***
`print` zeigt nur an, zurückgegeben wird mit `return`. Lokale Variablen verschwinden nach dem Aufruf, das war der `NameError` auf der Folie „Sichtbarkeit von Daten“.
***

**Ergänzen Sie die Funktion.**

Die Funktion soll den Mittelwert aller gültigen Werte zurückgeben, oder `None`, wenn es keinen gültigen Wert gibt.

```python
def mittel_ohne_fehlwerte(werte):
    summe = 0
    anzahl = 0
    for wert in werte:
        if wert != -999:
            summe = summe + wert
            anzahl = anzahl + 1
    # ... Ihre Ergänzung
```

<details>
<summary>**Lösung**</summary>

```python
    if anzahl == 0:
        return None
    return summe / anzahl
```

Ohne die Prüfung gäbe es bei einem Zeitraum ohne Messwerte eine Division durch null, genau der Fall Freiberg 1995–2024 im Live Hacking.

</details>

## Nächste Woche

Nächste Woche ist **Demonstration**: Ein Mikrocontroller misst, MicroPython steuert ihn. Bis hierher kamen alle Daten fertig aus einer Datei. Dann sehen Sie, wie sie entstehen.

![Der Roboter Arduino Alvik, per USB-Kabel mit dem Laptop verbunden, auf dem die Messwerte als Grafik erscheinen](images/00_Motivation/Alvik_Experiment_II.jpeg)<!-- style="max-height: 30vh;" -->

Den Roboter Arduino Alvik kennen Sie aus Vorlesung 00. Nächste Woche schauen wir hinein.

Im Januar geht es mit Vorlesung 09 weiter: Die Funktionen von heute wandern in eine eigene Datei, ein **Modul**. Dort ersetzen wir auch `teile[16]`: Eine Funktion sucht die Spalte über ihren Namen `"TNK"`. Und Sie lernen mit `try` und `except`, erwartete Fehler abzufangen, etwa eine fehlende Datei.

**Zur Vorbereitung**

- [ ] Öffnen Sie in Visual Studio Code den Ordner `examples/07_Funktionen/` und führen Sie `frosttage_stationen.py` aus. Ändern Sie die Ausgabe so, dass statt `None` der Text „keine Daten“ erscheint.
- [ ] Bauen Sie in `frosttage_stationen.py` absichtlich einen Fehler ein: Lassen Sie beim Aufruf von `mittel_frost` ein Argument weg. Welche Zeile nennt die Fehlermeldung, die mit dem Aufruf oder die mit `def`?
- [ ] Schreiben Sie eine Funktion `laengste_frostperiode(minima)` mit dem Muster aus Vorlesung 04. Rufen Sie sie mit mindestens zwei verschiedenen Listen auf, auch mit einer leeren.

**Zur Übung**

Blatt 7 steht nach der Vorlesung in [OPAL](https://bildungsportal.sachsen.de/opal/auth/RepositoryEntry/469368834). Versuchen Sie sich **vor** der Übung an den Aufgaben, gern auch zu zweit. Besprochen wird es in der Übung ab dem 14.12.

**Zum Wiederholen:** Die Begriffe dieser Vorlesung finden Sie in der [Kurslandkarte](https://tubaf-ifi-liascript.github.io/VL_EAVD/kurslandkarte/#termin=7).
