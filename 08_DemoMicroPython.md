<!--

author:   Sebastian Zug & Bernhard Jung & Claude Code (Opus 5.5)
email:    sebastian.zug@informatik.tu-freiberg.de & bernhard.jung@informatik.tu-freiberg.de
version:  0.2.0
language: de
narrator: Deutsch Female

comment:  Demonstration: Ein Mikrocontroller misst, MicroPython steuert ihn — wie Messdaten entstehen und wo sie ihre Fehler herbekommen.

logo:     ./images/Readme/Wetterstation.png

import:   https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/config.md
          https://github.com/liascript/CodeRunner

-->

[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://github.com/TUBAF-IfI-LiaScript/VL_EAVD/blob/master/08_DemoMicroPython.md)

# Demonstration: Datenerhebung mit MicroPython

| Parameter                | Kursinformationen                                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| **Veranstaltung:**       | @config.lecture                                                                                                |
| **Semester**             | @config.semester                                                                                               |
| **Hochschule:**          | `Technische Universität Freiberg`                                                                              |
| **Inhalte:**             | `Mikrocontroller, Sensoren, MicroPython, Web Serial, Messfehler, Metadaten, FAIR, Regelkreis` |
| **Link auf Repository:** | [https://github.com/TUBAF-IfI-LiaScript/VL_EAVD/blob/master/08_DemoMicroPython.md](https://github.com/TUBAF-IfI-LiaScript/VL_EAVD/blob/master/08_DemoMicroPython.md) |
| **Autoren**              | @author                                                                                                        |

--------------------------------------------------------------------------------

**Leitfrage:** _Wo kommen die Daten eigentlich her?_

**Fragen an die heutige Veranstaltung ...**

* Wie wird aus einer physikalischen Größe eine Zahl in einer Datei?
* Welche Annahmen stecken in einem Messprogramm — und wann gehen sie schief?
* Warum hat jede Zahl im Datensatz eine Genauigkeit, einen Messort und ein Ausfallrisiko?

<!-- kurslandkarte:knopf-start -->

<a href="https://tubaf-ifi-liascript.github.io/VL_EAVD/kurslandkarte/#termin=8" style="display: inline-block; padding: 0.5em 1.1em; background-color: #00718A; color: #ffffff; text-decoration: none; font-family: 'IBM Plex Sans', 'Segoe UI', system-ui, sans-serif; font-weight: 600;">🗺️ Diese Vorlesung in der Kurslandkarte →</a>

<!-- kurslandkarte:knopf-ende -->

**Einordnung:** Vorlesung 08, Woche 9, letzter Termin vor der Weihnachtspause · Werkzeug: Demonstration mit MicroPython · nicht prüfungsrelevant

> **Zum Nacharbeiten: die Ansicht „Lehrbuch“.** Im Hörsaal zeigen die Folien nur die Kernbotschaften. Die Erklärungen dazu stehen im Lehrbuch: oben rechts auf das Symbol mit den Schiebereglern klicken und „Lehrbuch“ wählen. Ein eigenes Board brauchen Sie nicht: Die Knöpfe „Verbinden und starten“ sind für die Vorführung.

--------------------------------------------------------------------------------

## Bis hierher kamen alle Daten fertig aus einer Datei

Die Fichtelberg-Datei war einfach da. **Hinter jeder Spalte steht aber ein Messgerät** auf dem Messfeld der Wetterwarte. Heute vor zwei Jahren, am 14.12.2024:

<!-- data-type="none" -->
| Spalte    | Wert        | gemessen mit                                  |
| :-------- | :---------- | :-------------------------------------------- |
| `TMK`     | −4,5 °C     | Thermometer in der Wetterhütte, 2 m hoch      |
| `UPM`     | 88 %        | Feuchtemesser, ebenfalls in der Hütte         |
| `PM`      | 875,1 hPa   | Luftdruckmesser (Barometer)                   |
| `FX`      | 20,6 m/s    | Windmesser (stärkste Böe des Tages)           |
| `RSK`     | 6,3 mm      | Niederschlagsmesser                           |
| `SHK_TAG` | 25 cm       | Schneepegel                                   |

![Messfeld der Wetterwarte Fichtelberg: weiße Wetterhütten auf Gestellen, davor graue Kästen mit Sensoren, im Hintergrund der Turm](images/08_DemoMicroPython/Wetterwarte_Fichtelberg.jpg "Foto: Fiver, der Hellseher, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Wetterstadion_auf_dem_Fichtelberg.JPG), CC BY-SA 4.0")<!-- style="max-height: 30vh;" -->

Heute stehen wir auf der anderen Seite: **Wir bauen das Messgerät und erzeugen die Datei selbst.**

--{{0}}--
Die Zeile stammt aus derselben Datei, die wir in Vorlesung 06 eingelesen haben. Die weißen Kästen sind Wetterhütten: Ihre Lamellen lassen Luft durch, halten aber Sonne und Regen ab, damit das Thermometer die Lufttemperatur misst und nicht die Wärme der Sonne. Früher hat ein Beobachter die Geräte mehrmals am Tag abgelesen, heute messen elektronische Sensoren alle paar Sekunden, und ein Rechner bildet daraus die Tageswerte. Drei der Größen kann unser kleines Board heute auch messen: Temperatur, Luftfeuchte und Luftdruck. In Vorlesung 06 haben wir gesehen, dass Lücken, Fehlwerte und Gerätewechsel Spuren in der Datei hinterlassen. Heute sehen wir, woher solche Spuren kommen.

### Sensoren und Mikrocontroller

Ein **Sensor** wandelt eine Größe (Temperatur, Druck, Beschleunigung) in ein elektrisches Signal. Lesen, umrechnen und speichern muss es ein Rechner, und zwar **dauerhaft, pünktlich und unbeaufsichtigt**. Dafür ist ein Laptop der falsche Rechner.

<!-- data-type="none" -->
| Anforderung an der Messstelle       | Laptop                               | Mikrocontroller                         |
| :---------------------------------- | :----------------------------------- | :-------------------------------------- |
| Strom aus Batterie oder Solarzelle  | einige Stunden                       | Wochen bis Monate                       |
| Messen genau im Takt                | Betriebssystem macht nebenbei anderes | tut nur das eine Programm               |
| Neustart nach Stromausfall          | Minuten, ggf. Anmeldung              | unter einer Sekunde, Programm läuft los |
| Kälte, Feuchte, Erschütterung       | Lüfter, Bildschirm, Akku             | keine beweglichen Teile                 |
| viele Messstellen                   | teuer                                | wenige Euro je Chip                     |

Ein **Mikrocontroller** ist ein kleiner Rechner auf einer Platine, der Sensoren ausliest und die Werte speichert oder an einen Server überträgt. **Arduino** (seit 2005) hat solche Platinen preiswert und leicht programmierbar gemacht, deshalb messen heute auch Freiwillige, nicht nur Ämter.

--{{0}}--
Der Mikrocontroller ist kein schlechterer Laptop, sondern ein Spezialist. Er hat kein Betriebssystem, das Updates einspielt, in den Ruhezustand geht oder einen Virenscanner startet; er führt nur unser einziges Programm aus, immer wieder, im selben Takt. Er braucht so wenig Strom, dass eine Batterie lange reicht, und fällt der Strom aus, läuft er nach dem Wiedereinschalten sofort weiter. Genau das braucht eine Messstelle auf dem Fichtelberg, an einem Brückenpfeiler oder in einem Bohrloch. Der Laptop kommt erst später ins Spiel: Er holt die gesammelten Daten ab und wertet sie aus, so wie wir das seit Oktober tun.

### Community Projekte

<!-- data-type="none" -->
| Projekt          | misst                  | Gerät                                 | Daten                    |
| :--------------- | :--------------------- | :------------------------------------ | :----------------------- |
| Safecast         | Radioaktivität         | Geigerzähler + Arduino + GPS, im Auto | frei, ohne Bedingungen   |
| Sensor.Community | Feinstaub              | Staubsensor + kleine WLAN-Platine     | frei, als Archiv         |

--{{0}}--
Bisher kamen unsere Daten von einem Amt, dem Deutschen Wetterdienst. Die beiden Projekte zeigen den anderen Weg: Freiwillige bauen Messgeräte aus günstigen Bauteilen, stellen sie auf und veröffentlichen alles. Beide sind entstanden, weil Menschen den amtlichen Daten nicht genügten: Es gab zu wenige Messpunkte, oder die Werte kamen zu spät.

#### Safecast: Strahlung nach Fukushima

Nach dem Reaktorunglück von Fukushima im März 2011 gab es kaum Messwerte für einzelne Straßen. Freiwillige bauten deshalb einen Geigerzähler, der während der Fahrt misst.

* **bGeigie Nano:** Geigerzähler, Arduino, GPS-Empfänger und SD-Karte in einer Box am Autofenster.
* Jede Zeile der Logdatei: Zeit, Ort, Zählrate.
* Laut Startseite mehr als 260 Millionen Messwerte, gemeinfrei (Lizenz CC0).
* Karte: [map.safecast.org](https://map.safecast.org)

![bGeigie Nano, geöffnet: oben die Anzeige (52 Zählungen pro Minute, Uhrzeit), darunter GPS-Empfänger, Arduino und Speicherkarte](images/08_DemoMicroPython/Safecast_bGeigie_Nano.jpg "Foto: Jhelebrant, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Safecast_bGeigie_Nano_opened.jpg), CC BY-SA 4.0")<!-- style="max-height: 30vh;" -->

--{{0}}--
Ein **Geigerzähler** zählt, wie oft pro Minute ein radioaktives Teilchen durch sein Zählrohr fliegt. Safecast hat ihn mit einem Arduino und einem GPS-Empfänger verbunden. So bekommt jede Zählung einen Ort und eine Zeit, und eine Autofahrt liefert eine Linie aus Messpunkten statt eines einzelnen Wertes. Die Freiwilligen fuhren damit durch die Präfektur Fukushima und luden die Logdateien hoch. Inzwischen messen Menschen weltweit, zum Beispiel auch in der Ukraine. Für uns wichtig: Jede Messung hängt an Annahmen. Das Gerät misst in Fensterhöhe des Autos, während der Fahrt, mit einem bestimmten Zählrohr. Wer die Daten auswertet, muss das wissen.

#### Sensor.Community: Feinstaub vom Balkon

2015 begann in Stuttgart ein Projekt namens „luftdaten.info“: Bürgerinnen und Bürger hängen selbst gebaute Feinstaubsensoren an Balkon und Hauswand.

* **Bausatz:** Staubsensor SDS011, WLAN-Platine ESP8266, Kabel, ein Abflussrohr als Gehäuse.
* Der Sensor zählt Staubteilchen per Laserlicht und schickt die Werte alle paar Minuten ins Netz.
* Heute Sensor.Community mit Messpunkten in vielen Ländern, Schwerpunkt Deutschland.
* Karte: [Sensoren in Freiberg](https://maps.sensor.community/#16/50.9268/13.3385), alle alten Messwerte zum Herunterladen.

![Bausatz: Abflussrohr als Gehäuse, Staubsensor (in der Tüte), WLAN-Platine, Temperatur- und Feuchtesensor, Netzteil, Kabel](images/08_DemoMicroPython/Feinstaubsensor_Bausatz.jpg "Foto: Bleeptrack, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Feinstaubsensor.jpg), CC0, unten beschnitten")<!-- style="max-height: 30vh;" -->

--{{0}}--
Feinstaub sind Teilchen in der Luft, die so klein sind, dass man sie nicht sieht; Stuttgart lag damals regelmäßig über den Grenzwerten. Die amtlichen Messstationen sind teuer und stehen nur an wenigen Stellen. Der Bausatz kostet einen Bruchteil davon, dafür ist er ungenauer: Eine Untersuchung der Landesanstalt für Umwelt Baden-Württemberg fand, dass Sensoren aus verschiedenen Lieferungen unterschiedliche Werte liefern und der ungeregelte Lüfter die angesaugte Luftmenge schwanken lässt. Das ist dieselbe Frage wie heute bei unseren Boards: Misst der Sensor, was draufsteht?

### Was unterscheidet diese Daten vom DWD?

Überlegen Sie kurz: Sie werten Feinstaubwerte von 200 Balkonsensoren aus. Was müssen Sie über die Daten wissen, bevor Sie einer Zahl trauen?

<details>
<summary>Mögliche Antworten</summary>

* **Wer hat wo gemessen?** Balkon, Hauswand, Straßenseite oder Hof, in welcher Höhe.
* **Mit welchem Gerät?** Gleicher Sensortyp heißt nicht gleiche Werte, wie unser Temperatursensor heute zeigt: Er meldet 125 °C im Hörsaal.
* **Wann ist etwas ausgefallen?** Freiwillige ziehen um, das WLAN fällt aus, der Sensor verschmutzt.
* **Wie genau ist die Zeit?** Die Uhr des Geräts und die Uhr des Servers können auseinanderlaufen.

Der DWD hat dieselben Fragen, beantwortet sie aber in seinen Metadaten, etwa beim Umzug der Station Chemnitz 1976.

</details>

## Unser Messgerät: Arduino Nano 33 BLE Sense Rev 2

Eine Platine von 45 × 18 mm mit einem Rechner und sechs Sensoren:

![Arduino Nano 33 BLE Sense Rev 2 von oben: links die USB-Buchse, rechts unter der silbernen Kappe der Mikrocontroller, in der Mitte die Sensoren; neben dem Beschleunigungssensor sind die Achsen X, Y, Z aufgedruckt](images/08_DemoMicroPython/Nano33BLESenseRev2.jpg "Foto: Arduino, [docs.arduino.cc](https://docs.arduino.cc/hardware/nano-33-ble-sense-rev2/), CC BY-SA 4.0, beschnitten")<!-- style="max-height: 22vh;" -->

<!-- data-type="none" -->
| Baustein    | Aufgabe                                                                 |
| :---------- | :---------------------------------------------------------------------- |
| nRF52840    | **Mikrocontroller** (unter der silbernen Kappe): 64 MHz, 1 MB Programmspeicher, 256 KB Arbeitsspeicher, Bluetooth |
| BMI270      | Beschleunigung und Drehung (**heute im Einsatz**)                        |
| BMM150      | Magnetfeld, also ein Kompass                                            |
| HS3003      | Temperatur und Luftfeuchte                                              |
| LPS22HB     | Luftdruck                                                               |
| APDS9960    | Helligkeit, Farbe, Annäherung, Handbewegungen                           |
| MP34DT06JTR | Mikrofon                                                                |

> **Python läuft nur auf größeren Controllern.** MicroPython braucht mindestens etwa 256 KB Programmspeicher und 16 KB Arbeitsspeicher. Der klassische Arduino Uno hat 32 KB und 2 KB, dort bleibt nur C++.

--{{0}}--
Die Sensoren hängen alle an einem gemeinsamen Datenbus der Platine; der Rechner fragt sie der Reihe nach ab. Für den Laptop ist der Arbeitsspeicher des Boards winzig, etwa ein Dreißigtausendstel. Trotzdem passt dort ein ganzer Python-Interpreter hinein: MicroPython, eine abgespeckte Fassung von Python für Mikrocontroller. Der Interpreter liest unser Programm Zeile für Zeile und führt es aus, genau wie Python auf dem Laptop. Auf dem Arduino Uno reicht der Platz dafür nicht. Dort schreibt man C++, ein Übersetzer auf dem Laptop macht daraus Maschinenbefehle, und nur die kommen auf den Chip. Das ist schneller, aber eine weitere Sprache, die wir in diesem Kurs nicht lernen.

### Wie das Programm den Sensor erreicht

Die Sensoren hängen an **zwei Leitungen**, dem Datenbus. Jeder Sensor hat eine feste **Adresse**; der Rechner ruft eine Adresse auf, nur dieser Sensor antwortet.

<!-- style="max-width: 900px;" -->
```ascii
+------------+   Datenbus I2C
|  nRF52840  +---------+---------------+---------------+---------------+---------------+
|  Rechner   |         |               |               |               |               |
+------------+  +------+-----+  +------+-----+  +------+-----+  +------+-----+  +------+-----+
                |   BMM150   |  |  APDS9960  |  |   HS3003   |  |  LPS22HB   |  |   BMI270   |
                |  Adr. 16   |  |  Adr. 57   |  |  Adr. 68   |  |  Adr. 92   |  |  Adr. 104  |
                +------------+  +------------+  +------------+  +------------+  +------------+
                  Magnetfeld      Helligkeit      Temperatur      Luftdruck     Beschleunigung
                                    Gesten         Feuchte                         Drehung
```

> Wir müssen im Programm erklären, welchen Sensor wir unter welcher Adresse ansprechen wollen. Der Treiber für den Sensor HS3003 kennt die Adresse 68 und die Befehle, um Temperatur und Feuchte zu messen. Achtung! Die Formate der Antworten der Sensoren unterscheiden sich.

--{{0}}--
Ein Bus funktioniert wie eine Gemeinschaftsleitung: Alle Sensoren hören mit, aber nur der mit der aufgerufenen Adresse antwortet. Fragt man den Bus, wer da ist, mit `bus.scan()`, antwortet unser Board mit den fünf Adressen 16, 57, 68, 92 und 104. Das Mikrofon fehlt in der Liste, es hängt an eigenen Anschlüssen.

### Das Programm Zeile für Zeile

Oben wird der Bus eingerichtet, unten in der Schleife gemessen und ausgegeben: **jede Sekunde eine Zeile mit Zeit, Temperatur und Feuchte.**

```python klima.py
from machine import Pin, I2C
from hs3003 import HS3003
from time import ticks_ms, sleep_ms

bus = I2C(1, scl=Pin(15), sda=Pin(14))
sensor = HS3003(bus)

while True:
    t = sensor.temperature()
    h = sensor.humidity()
    print(ticks_ms(), t, h, sep=";")
    sleep_ms(1000)
```

<!-- data-type="none" -->
| Im Programm                         | Bedeutung                                                                       |
| :---------------------------------- | :------------------------------------------------------------------------------ |
| `machine`                           | Modul nur in MicroPython: Zugriff auf die Anschlüsse des Chips                   |
| `Pin(15)`, `Pin(14)`                | Anschlüsse 15 und 14 des Chips, an ihnen hängen die beiden Leitungen             |
| `I2C(1, scl=…, sda=…)`              | der Datenbus: **SCL** gibt den Takt vor, **SDA** trägt die Daten                 |
| `HS3003(bus)`                       | **Treiber** für den Sensor: kennt seine Befehle, rechnet Bits in °C und % um     |
| `sensor.temperature()`              | ruft über den Bus Adresse 68 auf und holt einen Messwert                         |
| `ticks_ms()`                        | Millisekunden seit dem Einschalten, **keine Uhrzeit**                            |
| `print(…, sep=";")`                 | eine Textzeile, Werte durch Semikolon getrennt wie in der DWD-Datei              |
| `sleep_ms(1000)`                    | 1000 Millisekunden warten                                                        |

> **Wie schnell sollte ich messen?** So schnell, wie sich die Größe ändert: Die Raumtemperatur ändert sich in Minuten, ein Wert pro Sekunde reicht. Ein Klopfer dauert Millisekunden, dafür braucht es gleich 800 Werte pro Sekunde.

--{{0}}--
Sie müssen sich diese Namen nicht merken; sie stehen in jedem Programm für dieses Board gleich am Anfang. Die Eins in `I2C(1, …)` wählt eine von zwei solchen Bus-Einheiten des Chips. Der Treiber ist eine Datei mit Funktionen wie denen aus Vorlesung 07, ein sogenanntes Modul; jemand anderes hat es für genau diesen Sensor geschrieben. Eigene Module legen wir im Januar in Vorlesung 09 an. Gleich sehen wir, dass auch ein Treiber Fehler haben kann. Und `ticks_ms` zählt nur ab dem Einschalten: Das Board weiß nicht, wie spät es ist. Wer die Messung später einordnen will, muss Datum und Uhrzeit des Starts selbst notieren.

## Aufwärmen: Wie warm und feucht ist es hier?

Der DWD misst auf dem Fichtelberg Temperatur und relative Luftfeuchte. Unser Board kann das auch, mit dem Sensor HS3003. Ein Wert pro Sekunde: so langsam, dass wir mitlesen können.

Das Programm kennen Sie von der vorigen Folie: jede Sekunde eine Zeile mit Zeit, Temperatur und Feuchte.

<button onclick="window.eavdSerial.starten('klima_naiv')" style="padding: 0.4em 1em;">Verbinden und starten</button>
<button onclick="window.eavdSerial.stoppen()" style="padding: 0.4em 1em;">Stoppen</button>
<button onclick="window.eavdSerial.speichern('klima_naiv')" style="padding: 0.4em 1em;">Als CSV speichern</button>
<span id="eavd-status-klima_naiv">nicht verbunden</span>

<canvas id="eavd-kurve-klima_naiv" width="1000" height="300" style="width: 100%; border: 1px solid #ccc;"></canvas>

<pre id="eavd-zeilen-klima_naiv" style="height: 6em; overflow: hidden; font-size: 0.8em;"></pre>

<script>
// Web Serial für VL 08 (Nano 33 BLE Sense Rev 2 mit MicroPython, Chrome/Edge am Desktop).
// Jede Folie ruft eavdSerial.starten("name") auf; das Programm aus PROGRAMME wird im
// Einfüge-Modus der MicroPython-Konsole geschickt (Strg-E ... Strg-D). Ist das Board schon
// verbunden, wird nur das Programm gewechselt. Die Programmtexte müssen mit den Codeblöcken
// der Folien übereinstimmen.
// Elemente je Folie: eavd-status-NAME, eavd-kurve-NAME (canvas), eavd-zeilen-NAME (pre).
if (!window.eavdSerial) (function () {
  const zeilen = (a) => a.join("\r\n");
  const PROGRAMME = {
    klima_naiv: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from hs3003 import HS3003",
        "from time import ticks_ms, sleep_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = HS3003(bus)",
        "",
        "while True:",
        "    t = sensor.temperature()",
        "    h = sensor.humidity()",
        "    print(ticks_ms(), t, h, sep=';')",
        "    sleep_ms(1000)",
      ]),
      kopf: "ms;temperatur;feuchte",
      kurven: [{ name: "Temperatur", einheit: "°C", farbe: "#C0392B" },
               { name: "Feuchte", einheit: "%", farbe: "#00718A" }],
      fenster: 120,
    },
    klima: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from hs3003 import HS3003",
        "from time import ticks_ms, sleep_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = HS3003(bus)",
        "",
        "while True:",
        "    sensor.temperature()",
        "    sleep_ms(100)",
        "    t = sensor.temperature()",
        "    h = sensor.humidity()",
        "    if t >= 125:                  # größter möglicher Wert",
        "        t, h = -999, -999         # als Fehlwert markieren",
        "    print(ticks_ms(), t, h, sep=';')",
        "    sleep_ms(900)",
      ]),
      kopf: "ms;temperatur;feuchte",
      kurven: [{ name: "Temperatur", einheit: "°C", farbe: "#C0392B" },
               { name: "Feuchte", einheit: "%", farbe: "#00718A" }],
      // Fehlwert -999 als Lücke zeichnen; in der CSV bleibt er stehen
      umrechnen: (w) => w.map((v) => (v === -999 ? NaN : v)),
      fenster: 120,
    },
    tuer: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from bmi270 import BMI270",
        "from time import ticks_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = BMI270(bus, accel_odr=800, accel_scale=16)",
        "",
        "while True:",
        "    x, y, z = sensor.accel()",
        "    print(ticks_ms(), x, y, z, sep=';')",
      ]),
      kopf: "ms;x;y;z",
      // beim Start liefert der Sensor einige Zeilen 0;0;0 (in Ruhe unmöglich): weglassen
      gueltig: (w) => w.some((v) => v !== 0),
      // eine Kurve: Abweichung des Betrags von 1 g, symmetrisch um null
      umrechnen: (w) => [Math.hypot(w[0], w[1], w[2]) - 1],
      kurven: [{ name: "|a| − 1 g", einheit: "g", farbe: "#00718A", symmetrisch: true }],
      fenster: 4000,
    },
  };
  const MAX_ALLE = 600000;

  let port = null, leser = null, schreiber = null, aktiv = null;
  let reihen = [], letzte = [], alle = [], quelle = null;   // quelle: Programm, von dem "alle" stammt

  const el = (id) => document.getElementById(id + "-" + aktiv);
  const status = (t, name) => {
    const s = document.getElementById("eavd-status-" + (name || aktiv));
    if (s) s.textContent = t;
  };
  const senden = (text) => schreiber.write(new TextEncoder().encode(text));
  const warten = (ms) => new Promise((r) => setTimeout(r, ms));

  async function starten(name) {
    if (!("serial" in navigator)) {
      status("Dieser Browser kennt Web Serial nicht (Chrome oder Edge am Desktop nötig).", name);
      return;
    }
    if (!port) {
      try {
        port = await navigator.serial.requestPort();
        await port.open({ baudRate: 115200 });
      } catch (e) { port = null; status("Abgebrochen: " + e.message, name); return; }
      schreiber = port.writable.getWriter();
      lesen();
    }
    aktiv = name;
    reihen = PROGRAMME[name].kurven.map(() => []);
    letzte = []; alle = []; quelle = name;
    await senden("\x03\x03");                         // laufendes Programm abbrechen
    await warten(200);
    await senden("\x05" + PROGRAMME[name].code + "\x04");
    status("verbunden, Programm läuft");
    zeichnen();
  }

  async function lesen() {
    const dec = new TextDecoder();
    let rest = "";
    leser = port.readable.getReader();
    try {
      while (port) {
        const { value, done } = await leser.read();
        if (done) break;
        rest += dec.decode(value, { stream: true });
        const teile = rest.split("\n");
        rest = teile.pop();
        if (!aktiv) continue;
        const p = PROGRAMME[aktiv], spalten = p.kopf.split(";").length;
        for (const z of teile) {
          const t = z.trim().split(";");
          if (t.length !== spalten) continue;          // Echo der Konsole überspringen
          const w = t.slice(1).map(Number);
          if (w.some(isNaN)) continue;
          if (p.gueltig && !p.gueltig(w)) continue;
          const k = p.umrechnen ? p.umrechnen(w) : w;
          k.forEach((v, i) => reihen[i].push(v));
          letzte.push(z.trim());
          if (alle.length < MAX_ALLE) alle.push(z.trim());
        }
        reihen = reihen.map((r) => r.length > p.fenster ? r.slice(-p.fenster) : r);
        if (letzte.length > 5) letzte = letzte.slice(-5);
      }
    } catch (e) { status("Lesefehler: " + e.message); }
    finally { leser.releaseLock(); }
  }

  function zeichnen() {
    const name = aktiv, c = el("eavd-kurve");
    if (c && name) {
      const p = PROGRAMME[name], g = c.getContext("2d"), w = c.width, h = c.height;
      const n = p.kurven.length, hoehe = h / n;
      g.clearRect(0, 0, w, h);
      g.font = "14px sans-serif";
      p.kurven.forEach((k, i) => {
        const r = reihen[i] || [], oben = i * hoehe;
        const ok = r.filter(Number.isFinite);           // Lücken (Fehlwerte) nicht skalieren
        let lo, hi;
        if (k.symmetrisch) { hi = Math.max(1, ...ok.map(Math.abs)); lo = -hi; }
        else if (ok.length) { lo = Math.min(...ok); hi = Math.max(...ok);
          const rand = Math.max(0.5, (hi - lo) * 0.1); lo -= rand; hi += rand; }
        else { lo = 0; hi = 1; }
        const y = (v) => oben + hoehe - 5 - ((v - lo) / (hi - lo)) * (hoehe - 10);
        g.strokeStyle = "#ddd"; g.beginPath(); g.moveTo(0, oben + hoehe); g.lineTo(w, oben + hoehe); g.stroke();
        g.strokeStyle = k.farbe; g.lineWidth = n > 1 ? 2 : 1; g.beginPath();
        let neu = true;
        r.forEach((v, j) => {
          if (!Number.isFinite(v)) { neu = true; return; }
          const px = (j / p.fenster) * w;
          neu ? g.moveTo(px, y(v)) : g.lineTo(px, y(v)); neu = false;
        });
        g.stroke();
        g.fillStyle = k.farbe;
        const zuletzt = r.length ? r[r.length - 1] : null;
        const jetzt = zuletzt === null ? "–" : Number.isFinite(zuletzt) ? zuletzt.toFixed(2) + " " + k.einheit : "Fehlwert";
        g.fillText(k.name + ": " + jetzt + "   (Skala " + lo.toFixed(1) + " … " + hi.toFixed(1) + ")", 8, oben + 18);
      });
      const z = el("eavd-zeilen"); if (z) z.textContent = letzte.join("\n");
    }
    if (port && aktiv === name) requestAnimationFrame(zeichnen);
  }

  async function stoppen() {
    if (!port) return;
    const p = port, name = aktiv;
    try { await senden("\x03"); } catch (e) {}
    port = null; aktiv = null;
    try { await leser.cancel(); } catch (e) {}
    try { schreiber.releaseLock(); await p.close(); } catch (e) {}
    status("gestoppt", name);
  }

  function speichern(name) {
    if (!alle.length || quelle !== name) {
      status("noch keine Daten zum Speichern", name); return;
    }
    const d = new Date(), zwei = (n) => String(n).padStart(2, "0");
    const datei = name + "_" + d.getFullYear() + "-" + zwei(d.getMonth() + 1) + "-" +
      zwei(d.getDate()) + "_" + zwei(d.getHours()) + "-" + zwei(d.getMinutes()) + ".csv";
    const text = PROGRAMME[name].kopf + "\n" + alle.join("\n") + "\n";
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob([text], { type: "text/csv" }));
    a.download = datei;
    document.body.appendChild(a); a.click(); a.remove();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
    status(alle.length + " Zeilen gespeichert als " + datei, name);
  }

  window.eavdSerial = { starten, stoppen, speichern };
})();
""
</script>

> Nur in **Chrome oder Edge am Desktop**: Dort darf eine Webseite nach einem Klick auf die USB-Schnittstelle zugreifen (Web Serial). Vor dem Schließen immer **Stoppen**, sonst bleibt das Board hängen und muss neu eingesteckt werden.

> [!CAUTION]
> 125 °C im Hörsaal? Irgendwas stimmt nicht!

--{{0}}--
Nach dem Klick auf „Verbinden und starten“ fragt der Browser, welches Gerät er verwenden darf. Dann schickt die Seite das Programm an das Board, so als hätten wir es in die Konsole des Boards getippt, und zeichnet, was zurückkommt: oben die Temperatur, unten die Feuchte, darunter die letzten Rohzeilen. „Als CSV speichern“ lädt alle Zeilen seit dem Start als Datei herunter, Semikolon getrennt wie die DWD-Dateien. Wer auf den Sensor haucht, sieht die Feuchte innerhalb von Sekunden steigen, sobald das Programm richtige Werte liefert. Mit dem verbesserten Programm zwei Folien weiter zeigte das Board beim Testen am 14.12.2026 im Büro 18,6 °C und 48 % relative Feuchte.

### Typische Fehlvorstellung: Der Sensor hat den Wert schon

> „Wenn ich den Sensor frage, antwortet er mit dem aktuellen Messwert.“

Unser Programm meldet **125 °C und 100 %**, den größten Wert, den der Sensor überhaupt liefern kann. Laut **Datenblatt**, der technischen Beschreibung des Herstellers, schläft der Sensor, bis er eine Messanfrage bekommt, und braucht dann **33,9 ms**. Der Treiber liest aber sofort.

![Auszug aus dem Datenblatt, Tabelle 7: Statusbits 00 bedeutet gültige Daten, 01 bedeutet veraltete Daten](images/08_DemoMicroPython/HS300x_Statusbits.png "Auszug: Renesas, [HS300x Datasheet](https://docs.arduino.cc/resources/datasheets/REN_HS300x-Datasheet_DST.pdf), R36DS0010EU0701, 2021, S. 13")<!-- style="width: 100%;" -->

<div style="display: flex; gap: 2em; align-items: flex-start;">
<div style="flex: 0 0 auto;">

![Auszug aus dem Datenblatt: Messzeit für Feuchte und Temperatur je nach Auflösung, 14 Bit dauern 33,90 ms](images/08_DemoMicroPython/HS300x_Messzeit.png "Auszug: ebd., S. 12")<!-- style="width: 220px;" -->

</div>
<div style="flex: 1 1 0;">

**Am Board gemessen:**

<!-- data-type="none" -->
| Warten nach der Anfrage | Antwort des Sensors (4 Byte) | Status laut Datenblatt | Temperatur |
| :---------------------- | :--------------------------- | :--------------------- | :--------- |
| 0 ms                    | `7f ff ff fd`                | 01: veraltet           | 125,0 °C   |
| 10 ms                   | `7f ff ff fd`                | 01: veraltet           | 125,0 °C   |
| 30 ms                   | `1d b0 5a 70`                | 00: gültig             | 18,3 °C    |
| 100 ms                  | `1d f3 5a 6c`                | 00: gültig             | 18,3 °C    |

</div>
</div>

<details>
<summary>Was in der Antwort <code>1d b0 5a 70</code> steht (für Neugierige)</summary>

Je zwei Zeichen sind ein Byte, also 8 Bit, in Kurzschrift (hexadezimal: ein Zeichen für je 4 Bit).

<!-- style="max-width: 620px;" -->
```ascii
  Byte 1 und 2 = 1d b0                Byte 3 und 4 = 5a 70
+------+--------------------+      +--------------------+------+
|  00  |   01110110110000   |      |   01011010011100   |  00  |
+------+--------------------+      +--------------------+------+
 Status   Feuchte = 7600              Temperatur = 5788   Rest
 gültig   → 46,4 %                    → 18,3 °C           weg
```

</details>

Dasselbe Muster wie `-999` in den DWD-Dateien (Vorlesung 06): ein Wert, der wie eine Messung aussieht, aber keine ist.

--{{0}}--
Die rechte Tabelle haben wir am Board gemessen. Die ersten beiden Bits der Antwort sind laut Datenblatt Statusbits: 00 heißt „gültig, neu gemessen“, 01 heißt „veraltet, schon einmal abgeholt“. Wer sofort nach der Anfrage liest, bekommt das Ergebnis der vorigen Messung, als veraltet markiert. Liegt diese vorige Messung etwa eine Sekunde zurück, stehen in allen übrigen Bits Einsen; das steht nicht im Datenblatt, das haben wir am Board ausprobiert. Die Skizze zerlegt eine gültige Antwort: Die ersten zwei Byte enthalten die Statusbits und 14 Bit Feuchte, die letzten zwei Byte 14 Bit Temperatur und zwei Füllbits. Die Umrechnung steht im Datenblatt: 7600 geteilt durch 16383, mal 100, ergibt 46,4 % Feuchte; 5788 geteilt durch 16383, mal 165, minus 40, ergibt 18,3 °C. Dass schon nach 30 Millisekunden gültige Werte kamen, obwohl das Datenblatt 33,9 Millisekunden nennt, ist kein Widerspruch: Die Angabe ist ein Richtwert, und auch das Abholen über den Bus dauert. Sicher ist man nur mit Abstand, deshalb warten wir gleich 100 Millisekunden. Dieselbe Formel macht aus dem größten Rohwert 16383 genau 125 °C und 100 %. Der Treiber prüft die Statusbits nicht, er schneidet sie einfach ab. Der Fehler steckt im offiziellen Treiber für diesen Sensor. Wer schnell hintereinander fragt, bekommt jeweils das Ergebnis der vorigen Anfrage und merkt nichts. Wer, wie wir, nur jede Sekunde fragt, bekommt 125 °C. Ein Mensch erkennt den Unsinn sofort, ein Programm, das Mittelwerte bildet, nicht: Zehn Werte mit 18 °C und einer mit 125 °C ergeben fast 28 °C. Deshalb gehört zu jeder Messung die Frage, welche Werte überhaupt möglich sind.

### Messen braucht Zeit

Die Lösung: Messung anstoßen, kurz warten, dann lesen. Kommt trotzdem 125 °C, **markieren wir den Wert wie der DWD mit `-999`**, statt ihn zu löschen.

```python klima.py
from machine import Pin, I2C
from hs3003 import HS3003
from time import ticks_ms, sleep_ms

bus = I2C(1, scl=Pin(15), sda=Pin(14))
sensor = HS3003(bus)

while True:
    sensor.temperature()          # Messung anstoßen
    sleep_ms(100)                 # der Sensor braucht Zeit
    t = sensor.temperature()
    h = sensor.humidity()
    if t >= 125:                  # größter möglicher Wert
        t, h = -999, -999         # als Fehlwert markieren
    print(ticks_ms(), t, h, sep=";")
    sleep_ms(900)
```

<button onclick="window.eavdSerial.starten('klima')" style="padding: 0.4em 1em;">Verbinden und starten</button>
<button onclick="window.eavdSerial.stoppen()" style="padding: 0.4em 1em;">Stoppen</button>
<button onclick="window.eavdSerial.speichern('klima')" style="padding: 0.4em 1em;">Als CSV speichern</button>
<span id="eavd-status-klima">nicht verbunden</span>

<canvas id="eavd-kurve-klima" width="1000" height="300" style="width: 100%; border: 1px solid #ccc;"></canvas>

<pre id="eavd-zeilen-klima" style="height: 6em; overflow: hidden; font-size: 0.8em;"></pre>

<script>
// Web Serial für VL 08 (Nano 33 BLE Sense Rev 2 mit MicroPython, Chrome/Edge am Desktop).
// Jede Folie ruft eavdSerial.starten("name") auf; das Programm aus PROGRAMME wird im
// Einfüge-Modus der MicroPython-Konsole geschickt (Strg-E ... Strg-D). Ist das Board schon
// verbunden, wird nur das Programm gewechselt. Die Programmtexte müssen mit den Codeblöcken
// der Folien übereinstimmen.
// Elemente je Folie: eavd-status-NAME, eavd-kurve-NAME (canvas), eavd-zeilen-NAME (pre).
if (!window.eavdSerial) (function () {
  const zeilen = (a) => a.join("\r\n");
  const PROGRAMME = {
    klima_naiv: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from hs3003 import HS3003",
        "from time import ticks_ms, sleep_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = HS3003(bus)",
        "",
        "while True:",
        "    t = sensor.temperature()",
        "    h = sensor.humidity()",
        "    print(ticks_ms(), t, h, sep=';')",
        "    sleep_ms(1000)",
      ]),
      kopf: "ms;temperatur;feuchte",
      kurven: [{ name: "Temperatur", einheit: "°C", farbe: "#C0392B" },
               { name: "Feuchte", einheit: "%", farbe: "#00718A" }],
      fenster: 120,
    },
    klima: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from hs3003 import HS3003",
        "from time import ticks_ms, sleep_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = HS3003(bus)",
        "",
        "while True:",
        "    sensor.temperature()",
        "    sleep_ms(100)",
        "    t = sensor.temperature()",
        "    h = sensor.humidity()",
        "    if t >= 125:                  # größter möglicher Wert",
        "        t, h = -999, -999         # als Fehlwert markieren",
        "    print(ticks_ms(), t, h, sep=';')",
        "    sleep_ms(900)",
      ]),
      kopf: "ms;temperatur;feuchte",
      kurven: [{ name: "Temperatur", einheit: "°C", farbe: "#C0392B" },
               { name: "Feuchte", einheit: "%", farbe: "#00718A" }],
      // Fehlwert -999 als Lücke zeichnen; in der CSV bleibt er stehen
      umrechnen: (w) => w.map((v) => (v === -999 ? NaN : v)),
      fenster: 120,
    },
    tuer: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from bmi270 import BMI270",
        "from time import ticks_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = BMI270(bus, accel_odr=800, accel_scale=16)",
        "",
        "while True:",
        "    x, y, z = sensor.accel()",
        "    print(ticks_ms(), x, y, z, sep=';')",
      ]),
      kopf: "ms;x;y;z",
      // beim Start liefert der Sensor einige Zeilen 0;0;0 (in Ruhe unmöglich): weglassen
      gueltig: (w) => w.some((v) => v !== 0),
      // eine Kurve: Abweichung des Betrags von 1 g, symmetrisch um null
      umrechnen: (w) => [Math.hypot(w[0], w[1], w[2]) - 1],
      kurven: [{ name: "|a| − 1 g", einheit: "g", farbe: "#00718A", symmetrisch: true }],
      fenster: 4000,
    },
  };
  const MAX_ALLE = 600000;

  let port = null, leser = null, schreiber = null, aktiv = null;
  let reihen = [], letzte = [], alle = [], quelle = null;   // quelle: Programm, von dem "alle" stammt

  const el = (id) => document.getElementById(id + "-" + aktiv);
  const status = (t, name) => {
    const s = document.getElementById("eavd-status-" + (name || aktiv));
    if (s) s.textContent = t;
  };
  const senden = (text) => schreiber.write(new TextEncoder().encode(text));
  const warten = (ms) => new Promise((r) => setTimeout(r, ms));

  async function starten(name) {
    if (!("serial" in navigator)) {
      status("Dieser Browser kennt Web Serial nicht (Chrome oder Edge am Desktop nötig).", name);
      return;
    }
    if (!port) {
      try {
        port = await navigator.serial.requestPort();
        await port.open({ baudRate: 115200 });
      } catch (e) { port = null; status("Abgebrochen: " + e.message, name); return; }
      schreiber = port.writable.getWriter();
      lesen();
    }
    aktiv = name;
    reihen = PROGRAMME[name].kurven.map(() => []);
    letzte = []; alle = []; quelle = name;
    await senden("\x03\x03");                         // laufendes Programm abbrechen
    await warten(200);
    await senden("\x05" + PROGRAMME[name].code + "\x04");
    status("verbunden, Programm läuft");
    zeichnen();
  }

  async function lesen() {
    const dec = new TextDecoder();
    let rest = "";
    leser = port.readable.getReader();
    try {
      while (port) {
        const { value, done } = await leser.read();
        if (done) break;
        rest += dec.decode(value, { stream: true });
        const teile = rest.split("\n");
        rest = teile.pop();
        if (!aktiv) continue;
        const p = PROGRAMME[aktiv], spalten = p.kopf.split(";").length;
        for (const z of teile) {
          const t = z.trim().split(";");
          if (t.length !== spalten) continue;          // Echo der Konsole überspringen
          const w = t.slice(1).map(Number);
          if (w.some(isNaN)) continue;
          if (p.gueltig && !p.gueltig(w)) continue;
          const k = p.umrechnen ? p.umrechnen(w) : w;
          k.forEach((v, i) => reihen[i].push(v));
          letzte.push(z.trim());
          if (alle.length < MAX_ALLE) alle.push(z.trim());
        }
        reihen = reihen.map((r) => r.length > p.fenster ? r.slice(-p.fenster) : r);
        if (letzte.length > 5) letzte = letzte.slice(-5);
      }
    } catch (e) { status("Lesefehler: " + e.message); }
    finally { leser.releaseLock(); }
  }

  function zeichnen() {
    const name = aktiv, c = el("eavd-kurve");
    if (c && name) {
      const p = PROGRAMME[name], g = c.getContext("2d"), w = c.width, h = c.height;
      const n = p.kurven.length, hoehe = h / n;
      g.clearRect(0, 0, w, h);
      g.font = "14px sans-serif";
      p.kurven.forEach((k, i) => {
        const r = reihen[i] || [], oben = i * hoehe;
        const ok = r.filter(Number.isFinite);           // Lücken (Fehlwerte) nicht skalieren
        let lo, hi;
        if (k.symmetrisch) { hi = Math.max(1, ...ok.map(Math.abs)); lo = -hi; }
        else if (ok.length) { lo = Math.min(...ok); hi = Math.max(...ok);
          const rand = Math.max(0.5, (hi - lo) * 0.1); lo -= rand; hi += rand; }
        else { lo = 0; hi = 1; }
        const y = (v) => oben + hoehe - 5 - ((v - lo) / (hi - lo)) * (hoehe - 10);
        g.strokeStyle = "#ddd"; g.beginPath(); g.moveTo(0, oben + hoehe); g.lineTo(w, oben + hoehe); g.stroke();
        g.strokeStyle = k.farbe; g.lineWidth = n > 1 ? 2 : 1; g.beginPath();
        let neu = true;
        r.forEach((v, j) => {
          if (!Number.isFinite(v)) { neu = true; return; }
          const px = (j / p.fenster) * w;
          neu ? g.moveTo(px, y(v)) : g.lineTo(px, y(v)); neu = false;
        });
        g.stroke();
        g.fillStyle = k.farbe;
        const zuletzt = r.length ? r[r.length - 1] : null;
        const jetzt = zuletzt === null ? "–" : Number.isFinite(zuletzt) ? zuletzt.toFixed(2) + " " + k.einheit : "Fehlwert";
        g.fillText(k.name + ": " + jetzt + "   (Skala " + lo.toFixed(1) + " … " + hi.toFixed(1) + ")", 8, oben + 18);
      });
      const z = el("eavd-zeilen"); if (z) z.textContent = letzte.join("\n");
    }
    if (port && aktiv === name) requestAnimationFrame(zeichnen);
  }

  async function stoppen() {
    if (!port) return;
    const p = port, name = aktiv;
    try { await senden("\x03"); } catch (e) {}
    port = null; aktiv = null;
    try { await leser.cancel(); } catch (e) {}
    try { schreiber.releaseLock(); await p.close(); } catch (e) {}
    status("gestoppt", name);
  }

  function speichern(name) {
    if (!alle.length || quelle !== name) {
      status("noch keine Daten zum Speichern", name); return;
    }
    const d = new Date(), zwei = (n) => String(n).padStart(2, "0");
    const datei = name + "_" + d.getFullYear() + "-" + zwei(d.getMonth() + 1) + "-" +
      zwei(d.getDate()) + "_" + zwei(d.getHours()) + "-" + zwei(d.getMinutes()) + ".csv";
    const text = PROGRAMME[name].kopf + "\n" + alle.join("\n") + "\n";
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob([text], { type: "text/csv" }));
    a.download = datei;
    document.body.appendChild(a); a.click(); a.remove();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
    status(alle.length + " Zeilen gespeichert als " + datei, name);
  }

  window.eavdSerial = { starten, stoppen, speichern };
})();
""
</script>

--{{0}}--
Der erste Aufruf liefert einen Wert, den wir wegwerfen; er sorgt nur dafür, dass der Sensor zu messen beginnt. Nach 100 Millisekunden ist das Ergebnis fertig. Genau genommen stößt auch der zweite Aufruf eine neue Messung an und liest sofort: Er bekommt also das Ergebnis der ersten Messung, das erst 100 Millisekunden alt ist. Der Sensor markiert es als „veraltet“, die Werte stimmen aber. Unsere Prüfung auf 125 °C fängt nur den groben Fehler ab; wer es genau machen will, wertet die Statusbits selbst aus. In 30 Sekunden Test kam so kein einziger Wert von 125 °C mehr. Zusammen mit der Pause von 900 Millisekunden bleibt es bei etwa einem Wert pro Sekunde. Die Verzweigung ist ein Sicherheitsnetz: Ein Raum mit 125 °C ist unmöglich, also ist der Wert ein Fehler. Wir löschen die Zeile nicht, sondern schreiben `-999` hinein, genau wie der DWD in Vorlesung 06. So sieht man später, dass zu diesem Zeitpunkt gemessen wurde, aber nichts Brauchbares herauskam. Die Kurve zeigt an solchen Stellen eine Lücke, die gespeicherte CSV-Datei enthält die `-999`.

## Zurück zur Hörsaaltür

Im Oktober hat der Alvik an der Hörsaaltür Personen gezählt, mit einem Abstandssensor. Er kam auf 17 Personen, im Raum waren 41.

<div style="display: flex; gap: 1em; align-items: flex-start;">
<div style="flex: 1 1 0;">

![Aufbau im Hörsaal im Oktober: der Roboter an der Tischkante vor der Tür, per USB am Laptop](images/00_Motivation/Alvik_Experiment_I.jpeg)<!-- style="max-height: 28vh;" -->

</div>
<div style="flex: 2 1 0;">

![Live-Anzeige des Personenzählers: oben die Personen je zwei Minuten, unten der gemessene Abstand](images/00_Motivation/personenzaehler_anzeige.png)<!-- style="max-height: 28vh;" -->

</div>
</div>

> **Neue Idee:** Wir kleben einen Sensor an die Tür. Jedes Öffnen und Schließen ist ein Ruck, und den spürt ein **Beschleunigungssensor**.

Heute ist der Tisch die Tür: Ich klopfe, der Sensor spürt es.

<!-- data-type="none" -->
|                         | Alvik vor der Tür (Oktober)     | Sensor an der Tür (heute)       |
| :---------------------- | :------------------------------ | :------------------------------ |
| misst                   | Abstand zur nächsten Person     | Erschütterung der Tür           |
| erkennt die Richtung    | ja, links oder rechts zuerst    | nein                            |
| drei Personen auf einmal | vielleicht eine Zählung        | eine Türbewegung                |
| braucht                 | freien Blick quer durch die Tür | eine Tür, die zufällt           |

--{{0}}--
Ein Beschleunigungssensor misst, wie stark er gerade beschleunigt wird. Liegt er still, misst er nur die Erdanziehung, etwa 1 g. Ein Ruck an der Tür lässt den Wert kurz nach oben und unten ausschlagen. Dieselben Sensoren stecken in jedem Smartphone; daran erkennt es, ob Sie es hochkant oder quer halten. Der Tisch steht heute für die Tür, weil ich im Hörsaal schlecht eine Tür auf den Beamer bringe. Am Ende fragen wir wie im Oktober: Was zählt der Sensor eigentlich, Personen oder Türbewegungen?

### Wie misst ein Beschleunigungssensor?

Im Chip hängt eine winzige Masse an Federn. Ruckt das Gehäuse, bleibt die Masse kurz zurück, und ihr Abstand zu den festen Wänden ändert sich (d₁, d₂). Den Abstand misst der Chip elektrisch.

* Drei solche Anordnungen, eine je Richtung: `x`, `y`, `z`.
* **In Ruhe misst er 1 g**, weil die Schwerkraft an der Masse zieht, obwohl sich nichts bewegt. Unser Board zeigt flach auf dem Tisch 1,02 g.
* Ein Seismometer arbeitet nach demselben Prinzip, nur größer: Masse an Feder, das Gehäuse bewegt sich mit dem Boden.

<!-- style="max-width: 640px; display: block; margin: auto;" -->
``` ascii
+-----------------------------+    +-----------------------------+
|                             |    |                             |
|          +-------+          |    |      +-------+              |
+/\/\/\/\/\+ Masse +/\/\/\/\/\+    +/\/\/\+ Masse +/\/\/\/\/\/\/\+
|          +-------+          |    |      +-------+              |
|    d₁                 d₂    |    |  d₁                 d₂      |
+-----------------------------+    +-----------------------------+

  Ruhe: d₁ und d₂ gleich           ----------------------->
                                   Gehäuse ruckt nach rechts,
                                   die Masse bleibt zurück
```

--{{0}}--
Solche Sensoren heißen MEMS, mikro-elektromechanische Systeme: Mechanik, die so klein ist, dass sie auf einen Chip passt. Die Masse und die Platten sind kammartig ineinander verschränkt; ändert sich ihr Abstand, ändert sich die elektrische Kapazität zwischen ihnen, und die lässt sich sehr genau messen. Dass ein ruhender Sensor 1 g anzeigt, überrascht viele. Er misst nicht die Bewegung, sondern die Kraft, die die Masse aus ihrer Ruhelage drückt, und die Schwerkraft ist immer da. Dass unser Board 1,02 statt 1,00 zeigt, ist ein kleiner Messfehler des einzelnen Chips; jedes Exemplar weicht ein wenig ab.

### Typische Fehlvorstellung: Der Sensor zählt Personen

> „Der Sensor an der Tür zählt, wie viele Personen hereinkommen.“

Er zählt Erschütterungen. Wer die Tür für die nächste Person aufhält, erzeugt einen Ruck für zwei Personen. Wer gegen die Tür stößt, ohne hindurchzugehen, erzeugt einen Ruck für niemanden. Und wer im Raum laut die Tür zum Nebenraum zuschlägt, wird vielleicht mitgezählt.

Erst ein Programm macht aus Erschütterungen Zählungen, und dieses Programm steckt voller Annahmen: Ab welcher Stärke ist es ein Ruck? Wie lange nach einem Ruck zählt der nächste wieder?

--{{0}}--
Das ist dieselbe Lehre wie beim Alvik, wo die Zählerdatei 17 statt 41 Personen meldete. Ein Sensor misst eine physikalische Größe, keine Personen. Alles Weitere sind Regeln, die jemand festgelegt hat. Diese Regeln schreiben wir gleich selbst, mit einem Schwellenwert und einer Funktion aus Vorlesung 07.

### Der Türsensor

Dasselbe Board wie beim Aufwärmen, jetzt mit dem **Beschleunigungssensor BMI270** (Adresse 104 am Bus).

```python tuer.py
from machine import Pin, I2C
from bmi270 import BMI270
from time import ticks_ms

bus = I2C(1, scl=Pin(15), sda=Pin(14))
sensor = BMI270(bus, accel_odr=800, accel_scale=16)

while True:
    x, y, z = sensor.accel()
    print(ticks_ms(), x, y, z, sep=";")
```

Dasselbe Muster wie beim Alvik im Oktober: messen, als Textzeile ausgeben, wiederholen.

<button onclick="window.eavdSerial.starten('tuer')" style="padding: 0.4em 1em;">Verbinden und starten</button>
<button onclick="window.eavdSerial.stoppen()" style="padding: 0.4em 1em;">Stoppen</button>
<button onclick="window.eavdSerial.speichern('tuer')" style="padding: 0.4em 1em;">Als CSV speichern</button>
<span id="eavd-status-tuer">nicht verbunden</span>

<canvas id="eavd-kurve-tuer" width="1000" height="260" style="width: 100%; border: 1px solid #ccc;"></canvas>

<pre id="eavd-zeilen-tuer" style="height: 6em; overflow: hidden; font-size: 0.8em;"></pre>

<script>
// Web Serial für VL 08 (Nano 33 BLE Sense Rev 2 mit MicroPython, Chrome/Edge am Desktop).
// Jede Folie ruft eavdSerial.starten("name") auf; das Programm aus PROGRAMME wird im
// Einfüge-Modus der MicroPython-Konsole geschickt (Strg-E ... Strg-D). Ist das Board schon
// verbunden, wird nur das Programm gewechselt. Die Programmtexte müssen mit den Codeblöcken
// der Folien übereinstimmen.
// Elemente je Folie: eavd-status-NAME, eavd-kurve-NAME (canvas), eavd-zeilen-NAME (pre).
if (!window.eavdSerial) (function () {
  const zeilen = (a) => a.join("\r\n");
  const PROGRAMME = {
    klima_naiv: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from hs3003 import HS3003",
        "from time import ticks_ms, sleep_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = HS3003(bus)",
        "",
        "while True:",
        "    t = sensor.temperature()",
        "    h = sensor.humidity()",
        "    print(ticks_ms(), t, h, sep=';')",
        "    sleep_ms(1000)",
      ]),
      kopf: "ms;temperatur;feuchte",
      kurven: [{ name: "Temperatur", einheit: "°C", farbe: "#C0392B" },
               { name: "Feuchte", einheit: "%", farbe: "#00718A" }],
      fenster: 120,
    },
    klima: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from hs3003 import HS3003",
        "from time import ticks_ms, sleep_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = HS3003(bus)",
        "",
        "while True:",
        "    sensor.temperature()",
        "    sleep_ms(100)",
        "    t = sensor.temperature()",
        "    h = sensor.humidity()",
        "    if t >= 125:                  # größter möglicher Wert",
        "        t, h = -999, -999         # als Fehlwert markieren",
        "    print(ticks_ms(), t, h, sep=';')",
        "    sleep_ms(900)",
      ]),
      kopf: "ms;temperatur;feuchte",
      kurven: [{ name: "Temperatur", einheit: "°C", farbe: "#C0392B" },
               { name: "Feuchte", einheit: "%", farbe: "#00718A" }],
      // Fehlwert -999 als Lücke zeichnen; in der CSV bleibt er stehen
      umrechnen: (w) => w.map((v) => (v === -999 ? NaN : v)),
      fenster: 120,
    },
    tuer: {
      code: zeilen([
        "from machine import Pin, I2C",
        "from bmi270 import BMI270",
        "from time import ticks_ms",
        "",
        "bus = I2C(1, scl=Pin(15), sda=Pin(14))",
        "sensor = BMI270(bus, accel_odr=800, accel_scale=16)",
        "",
        "while True:",
        "    x, y, z = sensor.accel()",
        "    print(ticks_ms(), x, y, z, sep=';')",
      ]),
      kopf: "ms;x;y;z",
      // beim Start liefert der Sensor einige Zeilen 0;0;0 (in Ruhe unmöglich): weglassen
      gueltig: (w) => w.some((v) => v !== 0),
      // eine Kurve: Abweichung des Betrags von 1 g, symmetrisch um null
      umrechnen: (w) => [Math.hypot(w[0], w[1], w[2]) - 1],
      kurven: [{ name: "|a| − 1 g", einheit: "g", farbe: "#00718A", symmetrisch: true }],
      fenster: 4000,
    },
  };
  const MAX_ALLE = 600000;

  let port = null, leser = null, schreiber = null, aktiv = null;
  let reihen = [], letzte = [], alle = [], quelle = null;   // quelle: Programm, von dem "alle" stammt

  const el = (id) => document.getElementById(id + "-" + aktiv);
  const status = (t, name) => {
    const s = document.getElementById("eavd-status-" + (name || aktiv));
    if (s) s.textContent = t;
  };
  const senden = (text) => schreiber.write(new TextEncoder().encode(text));
  const warten = (ms) => new Promise((r) => setTimeout(r, ms));

  async function starten(name) {
    if (!("serial" in navigator)) {
      status("Dieser Browser kennt Web Serial nicht (Chrome oder Edge am Desktop nötig).", name);
      return;
    }
    if (!port) {
      try {
        port = await navigator.serial.requestPort();
        await port.open({ baudRate: 115200 });
      } catch (e) { port = null; status("Abgebrochen: " + e.message, name); return; }
      schreiber = port.writable.getWriter();
      lesen();
    }
    aktiv = name;
    reihen = PROGRAMME[name].kurven.map(() => []);
    letzte = []; alle = []; quelle = name;
    await senden("\x03\x03");                         // laufendes Programm abbrechen
    await warten(200);
    await senden("\x05" + PROGRAMME[name].code + "\x04");
    status("verbunden, Programm läuft");
    zeichnen();
  }

  async function lesen() {
    const dec = new TextDecoder();
    let rest = "";
    leser = port.readable.getReader();
    try {
      while (port) {
        const { value, done } = await leser.read();
        if (done) break;
        rest += dec.decode(value, { stream: true });
        const teile = rest.split("\n");
        rest = teile.pop();
        if (!aktiv) continue;
        const p = PROGRAMME[aktiv], spalten = p.kopf.split(";").length;
        for (const z of teile) {
          const t = z.trim().split(";");
          if (t.length !== spalten) continue;          // Echo der Konsole überspringen
          const w = t.slice(1).map(Number);
          if (w.some(isNaN)) continue;
          if (p.gueltig && !p.gueltig(w)) continue;
          const k = p.umrechnen ? p.umrechnen(w) : w;
          k.forEach((v, i) => reihen[i].push(v));
          letzte.push(z.trim());
          if (alle.length < MAX_ALLE) alle.push(z.trim());
        }
        reihen = reihen.map((r) => r.length > p.fenster ? r.slice(-p.fenster) : r);
        if (letzte.length > 5) letzte = letzte.slice(-5);
      }
    } catch (e) { status("Lesefehler: " + e.message); }
    finally { leser.releaseLock(); }
  }

  function zeichnen() {
    const name = aktiv, c = el("eavd-kurve");
    if (c && name) {
      const p = PROGRAMME[name], g = c.getContext("2d"), w = c.width, h = c.height;
      const n = p.kurven.length, hoehe = h / n;
      g.clearRect(0, 0, w, h);
      g.font = "14px sans-serif";
      p.kurven.forEach((k, i) => {
        const r = reihen[i] || [], oben = i * hoehe;
        const ok = r.filter(Number.isFinite);           // Lücken (Fehlwerte) nicht skalieren
        let lo, hi;
        if (k.symmetrisch) { hi = Math.max(1, ...ok.map(Math.abs)); lo = -hi; }
        else if (ok.length) { lo = Math.min(...ok); hi = Math.max(...ok);
          const rand = Math.max(0.5, (hi - lo) * 0.1); lo -= rand; hi += rand; }
        else { lo = 0; hi = 1; }
        const y = (v) => oben + hoehe - 5 - ((v - lo) / (hi - lo)) * (hoehe - 10);
        g.strokeStyle = "#ddd"; g.beginPath(); g.moveTo(0, oben + hoehe); g.lineTo(w, oben + hoehe); g.stroke();
        g.strokeStyle = k.farbe; g.lineWidth = n > 1 ? 2 : 1; g.beginPath();
        let neu = true;
        r.forEach((v, j) => {
          if (!Number.isFinite(v)) { neu = true; return; }
          const px = (j / p.fenster) * w;
          neu ? g.moveTo(px, y(v)) : g.lineTo(px, y(v)); neu = false;
        });
        g.stroke();
        g.fillStyle = k.farbe;
        const zuletzt = r.length ? r[r.length - 1] : null;
        const jetzt = zuletzt === null ? "–" : Number.isFinite(zuletzt) ? zuletzt.toFixed(2) + " " + k.einheit : "Fehlwert";
        g.fillText(k.name + ": " + jetzt + "   (Skala " + lo.toFixed(1) + " … " + hi.toFixed(1) + ")", 8, oben + 18);
      });
      const z = el("eavd-zeilen"); if (z) z.textContent = letzte.join("\n");
    }
    if (port && aktiv === name) requestAnimationFrame(zeichnen);
  }

  async function stoppen() {
    if (!port) return;
    const p = port, name = aktiv;
    try { await senden("\x03"); } catch (e) {}
    port = null; aktiv = null;
    try { await leser.cancel(); } catch (e) {}
    try { schreiber.releaseLock(); await p.close(); } catch (e) {}
    status("gestoppt", name);
  }

  function speichern(name) {
    if (!alle.length || quelle !== name) {
      status("noch keine Daten zum Speichern", name); return;
    }
    const d = new Date(), zwei = (n) => String(n).padStart(2, "0");
    const datei = name + "_" + d.getFullYear() + "-" + zwei(d.getMonth() + 1) + "-" +
      zwei(d.getDate()) + "_" + zwei(d.getHours()) + "-" + zwei(d.getMinutes()) + ".csv";
    const text = PROGRAMME[name].kopf + "\n" + alle.join("\n") + "\n";
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob([text], { type: "text/csv" }));
    a.download = datei;
    document.body.appendChild(a); a.click(); a.remove();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
    status(alle.length + " Zeilen gespeichert als " + datei, name);
  }

  window.eavdSerial = { starten, stoppen, speichern };
})();
""
</script>

Das Board misst jetzt etwa 800-mal pro Sekunde, zu schnell zum Mitlesen. Gezeichnet wird die Abweichung von der Ruhe, $|a| - 1\,g$.

--{{0}}--
Der Aufbau ist derselbe wie bei `klima.py`, nur mit dem Treiber `bmi270`. `accel_odr=800` bestellt 800 Messwerte pro Sekunde, `accel_scale=16` einen Messbereich bis zum 16-Fachen der Erdanziehung. Danach kommt eine Schleife, wie Sie sie aus Vorlesung 03 kennen: drei Werte lesen, als Zeile mit Semikolons ausgeben. Am Laptop kommen diese Zeilen über das USB-Kabel als Text an, genau wie beim Alvik.

--{{0}}--
Jetzt ist das Board zu schnell zum Mitlesen: Die Zeilen unten fliegen nur noch vorbei, und erst die Kurve zeigt, was passiert. Liegt das Board still, bleibt die Linie bei null. Jeder Klopfer ist ein kurzer, spitzer Ausschlag, der nach wenigen Millisekunden abklingt, weil die Tischplatte nachschwingt. Die Seite zeichnet die letzten fünf Sekunden. Gespeichert werden alle Zeilen seit dem Start; mit dieser Datei arbeiten wir weiter.

## Auswertung: Wie viele Klopfer?

Geplant waren neun Klopfer in drei Gruppen. Unsere Aufnahme vom 14.12.2026: 35 Sekunden, 29 716 Zeilen `ms;x;y;z`, dazu eine Beschreibung in `LIESMICH.txt`.

![Betrag der Beschleunigung über 35 Sekunden mit drei gestrichelten Schwellen bei 1,1, 1,2 und 1,5 g; rechts der stärkste Klopfer vergrößert: er schwingt in rund 60 Millisekunden mehrmals über und unter 1 g](images/08_DemoMicroPython/klopfen_schwellen.png)<!-- style="max-height: 32vh;" -->

Ein Programm braucht zwei Entscheidungen: **Ab welcher Stärke** ist es ein Klopfer? Und **wie lange** nach einem Klopfer zählt der nächste wieder?

--{{0}}--
In der Grafik ist der Betrag der Beschleunigung aufgetragen, also die Länge des Pfeils aus x, y und z. In Ruhe liegt er knapp über 1 g, jeder Klopfer ist eine Spitze. Rechts sehen Sie den stärksten Klopfer in Millisekunden: Die Tischplatte schwingt nach, der Wert springt mehrmals über und unter die Linie. Ein Mensch sieht sofort einen Klopfer, ein Programm sieht viele Überschreitungen. Die beiden Fragen auf der Folie sind dieselben wie beim Personenzähler im Oktober, dort hießen sie `ANTEIL` und `NACHLAUF_MS`.

### Unser Vorgehen

Das Programm geht die Werte **einen nach dem anderen** durch und stellt jedem dieselben zwei Fragen. Nur wenn beide mit „ja“ beantwortet werden, zählt es einen Klopfer.

<!-- style="max-width: 640px;" -->
```ascii
.------------.     .---------------.     .------------.
| CSV‑Datei  +---->| Betrag je     +---->| nächster   |<--------------+
| ms;x;y;z   |     | Zeile         |     | Wert       |               |
'------------'     '---------------'     '------+-----'               |
            Schritt 1                           |                     |
                                                v                     |
                                    +-----------+-----------+  nein   |
                    Schritt 2       | Betrag über Schwelle? +---------+
                                    +-----------+-----------+         |
                                                | ja                  |
                                                v                     |
                                    +-----------+-----------+  nein   |
                                    | länger als Pause seit +---------+
                    Schritt 3       | letztem Klopfer?      |         |
                                    +-----------+-----------+         |
                                                | ja                  |
                                                v                     |
                                    +-----------+-----------+         |
                                    | Klopfer zählen,       +---------+
                                    | Zeit merken           |
                                    +-----------------------+
```

--{{0}}--
Zuerst wird jede Zeile der Datei zu einer Zahl, dem Betrag der Beschleunigung. Dann beginnt die Schleife. Die erste Frage prüft die Stärke: Liegt der Wert über der Schwelle? Die meisten Werte sind Ruhe und scheitern hier. Die zweite Frage verhindert, dass das Nachschwingen der Tischplatte mehrfach gezählt wird: Ist seit dem letzten gezählten Klopfer genug Zeit vergangen? Erst dann wird gezählt, und die Zeit dieses Klopfers wird gemerkt, damit die zweite Frage beim nächsten Wert eine Antwort hat. Schwelle und Pause sind die beiden Stellschrauben; in Schritt 2 und 3 probieren wir verschiedene Werte aus und sehen, wie stark das Ergebnis davon abhängt.

**An der Tür heißt ein gezählter Klopfer:** Jemand hat die Tür **ruckartig** bewegt. Der Sensor misst Änderungen der Geschwindigkeit, nicht die Stellung der Tür.

--{{0}}--
Eine Tür, die langsam und gleichmäßig aufgeschoben wird, beschleunigt kaum und bleibt womöglich unter der Schwelle. Kräftig ausschlagen tut der Wert beim Anstoßen, beim Abbremsen und wenn die Tür ins Schloss fällt. Und steht die Tür offen, gehen alle hindurch, ohne dass der Sensor etwas merkt. Welche Schwelle passt, hängt also davon ab, wie die Menschen mit dieser einen Tür umgehen. Das kann man nur mit Messungen an der echten Tür herausfinden, nicht am Schreibtisch.

### Schritt 1: Daten einlesen

Wie in Vorlesung 06: Zeile für Zeile, an den Semikolons zerlegen, verpackt in eine Funktion wie in Vorlesung 07. Neu ist nur der Betrag $\sqrt{x^2 + y^2 + z^2}$.

```python -hole_daten.py
import os
import urllib.request

basis = "https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/"
dateiname = "data/klopfen/klopfen_2026-12-14.csv"
os.makedirs(os.path.dirname(dateiname), exist_ok=True)
urllib.request.urlretrieve(basis + dateiname, dateiname)
```
```python main.py
DATEI = "data/klopfen/klopfen_2026-12-14.csv"

def lies_betrag(dateiname):
    zeiten = []
    betrag = []
    with open(dateiname) as datei:
        datei.readline()
        for zeile in datei:
            ms, x, y, z = zeile.split(";")
            x, y, z = float(x), float(y), float(z)
            zeiten.append(int(ms))
            betrag.append((x * x + y * y + z * z) ** 0.5)
    return zeiten, betrag

zeiten, betrag = lies_betrag(DATEI)
print(len(betrag), "Werte in", (zeiten[-1] - zeiten[0]) / 1000, "s")
ruhe = betrag[:4000]
print("Ruhe: von", round(min(ruhe), 3), "bis", round(max(ruhe), 3), "g")
print("stärkster Wert:", round(max(betrag), 3), "g")
```
@LIA.eval(`["hole_daten.py", "main.py"]`, `none`, `sh -c "python3 hole_daten.py && python3 main.py"`)

Die Ruhe liegt zwischen 1,012 und 1,033 g, nicht genau bei 1,000 g; der stärkste Klopfer erreicht 3,485 g.

--{{0}}--
`zeiten` enthält die Millisekunden seit dem Start des Boards, `betrag` die Länge des Beschleunigungspfeils. Die ersten 4000 Werte, knapp fünf Sekunden, enthalten keinen Klopfer; an ihnen sehen wir, wie weit die Werte in Ruhe schwanken. Dass die Ruhe bei 1,02 statt 1,00 g liegt, kennen wir schon von der Folie zum Beschleunigungssensor: Jeder Chip weicht ein wenig ab. Eine Schwelle muss deshalb deutlich über 1,033 g liegen, sonst zählt das Rauschen mit.

### Schritt 2: Eine Schwelle wählen

Dazu kommt eine zweite Funktion: `zaehle_klopfer` bekommt Schwelle und Pause als Parameter. `lies_betrag` ist dieselbe wie in Schritt 1.

```python -hole_daten.py
import os
import urllib.request

basis = "https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/"
dateiname = "data/klopfen/klopfen_2026-12-14.csv"
os.makedirs(os.path.dirname(dateiname), exist_ok=True)
urllib.request.urlretrieve(basis + dateiname, dateiname)
```
```python main.py
DATEI = "data/klopfen/klopfen_2026-12-14.csv"

def lies_betrag(dateiname):
    zeiten = []
    betrag = []
    with open(dateiname) as datei:
        datei.readline()
        for zeile in datei:
            ms, x, y, z = zeile.split(";")
            x, y, z = float(x), float(y), float(z)
            zeiten.append(int(ms))
            betrag.append((x * x + y * y + z * z) ** 0.5)
    return zeiten, betrag

def zaehle_klopfer(zeiten, betrag, schwelle, pause_ms):
    anzahl = 0
    letzter = -1000000          # Zeit des letzten gezählten Klopfers
    for i in range(len(betrag)):
        if betrag[i] > schwelle and zeiten[i] - letzter > pause_ms:
            anzahl = anzahl + 1
            letzter = zeiten[i]
    return anzahl

zeiten, betrag = lies_betrag(DATEI)
for schwelle in [1.04, 1.1, 1.2, 1.5, 2.0]:
    anzahl = zaehle_klopfer(zeiten, betrag, schwelle, 300)
    print("Schwelle", schwelle, "g:", anzahl, "Klopfer")
```
@LIA.eval(`["hole_daten.py", "main.py"]`, `none`, `sh -c "python3 hole_daten.py && python3 main.py"`)

Von 19 bis 1 Klopfer, je nach Schwelle. Bei 1,04 g zählen Nachschwinger mit, bei 2,0 g bleibt nur der stärkste Klopfer übrig.

--{{0}}--
Die Funktion geht alle Werte durch. Liegt ein Wert über der Schwelle und ist seit dem letzten gezählten Klopfer genug Zeit vergangen, zählt sie einen Klopfer und merkt sich die Zeit. Den Startwert für `letzter` wählen wir so klein, dass schon der erste Klopfer zählt. In der Grafik liegen die meisten Spitzen zwischen 1,4 und 1,7 g; mit 1,2 g liegt die Schwelle sicher über dem Rauschen und unter fast allen Spitzen.

### Schritt 3: Die Pause nach dem Klopfer

Die Schwelle bleibt bei 1,2 g. Legen Sie sich fest, **bevor** Sie das Programm ausführen: Wie viele Klopfer zählt es **ohne** Pause, also mit `pause_ms = 0`?

```python -hole_daten.py
import os
import urllib.request

basis = "https://raw.githubusercontent.com/TUBAF-IfI-LiaScript/VL_EAVD/master/"
dateiname = "data/klopfen/klopfen_2026-12-14.csv"
os.makedirs(os.path.dirname(dateiname), exist_ok=True)
urllib.request.urlretrieve(basis + dateiname, dateiname)
```
```python main.py
DATEI = "data/klopfen/klopfen_2026-12-14.csv"

def lies_betrag(dateiname):
    zeiten = []
    betrag = []
    with open(dateiname) as datei:
        datei.readline()
        for zeile in datei:
            ms, x, y, z = zeile.split(";")
            x, y, z = float(x), float(y), float(z)
            zeiten.append(int(ms))
            betrag.append((x * x + y * y + z * z) ** 0.5)
    return zeiten, betrag

def zaehle_klopfer(zeiten, betrag, schwelle, pause_ms):
    anzahl = 0
    letzter = -1000000          # Zeit des letzten gezählten Klopfers
    for i in range(len(betrag)):
        if betrag[i] > schwelle and zeiten[i] - letzter > pause_ms:
            anzahl = anzahl + 1
            letzter = zeiten[i]
    return anzahl

zeiten, betrag = lies_betrag(DATEI)
for pause_ms in [0, 10, 100, 300, 3000]:
    anzahl = zaehle_klopfer(zeiten, betrag, 1.2, pause_ms)
    print("Pause", pause_ms, "ms:", anzahl, "Klopfer")
```
@LIA.eval(`["hole_daten.py", "main.py"]`, `none`, `sh -c "python3 hole_daten.py && python3 main.py"`)

Ihre Vorhersage für `pause_ms = 0`:

[( )] 8, so viele Spitzen sieht man in der Grafik über 1,2 g
[( )] etwa 30
[(X)] mehr als 100
***
**128 Klopfer.** Ohne Pause zählt jeder einzelne Messwert über 1,2 g, und ein Klopfer liefert wegen des Nachschwingens viele davon. Erst ab etwa 300 ms Pause bleibt es bei 8; bei 3000 ms gehen Klopfer verloren, die schneller aufeinander folgen.
***

--{{0}}--
Ob 8 die richtige Antwort ist, verrät die Datei nicht. Schwache Ausschläge gibt es etwa bei 19,3 Sekunden (1,09 g) und 29,2 Sekunden (1,12 g); ob dort jemand leise geklopft hat oder der Tisch nur gewackelt hat, weiß nur, wer dabei war. Genau wie beim Personenzähler im Oktober: Das Programm zählt richtig, was es nach seinen Regeln sieht. Ob das Ergebnis stimmt, entscheidet der Abgleich mit dem, was man über die Messung weiß.

### Wie sicher ist das Ergebnis?

Geplant waren 9 Klopfer. Bei 300 ms Pause hängt das Ergebnis so von der Schwelle ab:

<!-- data-type="none" -->
| Schwelle in g   | gezählte Klopfer |
| :-------------- | :--------------- |
| 1,04            | 19               |
| 1,09 bis 1,10   | 11               |
| 1,13 bis 1,14   | 9                |
| 1,15 bis 1,38   | 8                |
| 1,47 bis 1,50   | 6                |

**Stabil heißt nicht richtig:** 8 kommt über einen weiten Bereich heraus, die geplanten 9 nur in einem schmalen Fenster.

**Passend heißt auch nicht richtig:** Der neunte Treffer bei 1,13 g liegt 0,4 s nach dem stärksten Klopfer (3,5 g). Das ist der nachschwingende Tisch, kein leiser Klopfer.

Und von Klopfern zu Personen an der Tür kommen weitere Annahmen dazu.

Wie viele Personen sitzen heute in diesem Hörsaal? Ehrlich ist eine **Spanne mit Annahmen**, keine einzelne Zahl, und am besten eine zweite, unabhängige Zählung zum Vergleich.

--{{0}}--
Die Tabelle haben wir mit derselben Funktion berechnet, indem wir die Schwelle in kleinen Schritten von 1,04 bis 2,0 g verändert haben. Ein breites Plateau wie bei 8 wirkt überzeugend, weil kleine Änderungen der Schwelle nichts ändern. Trotzdem waren 9 Klopfer geplant. Lässt man sich die Zeiten der gezählten Treffer ausgeben, zeigt sich: Bei 1,13 g kommt zu den acht Klopfern der Schwelle 1,2 g kein neuer Klopfer hinzu, sondern das Nachschwingen nach dem stärksten Schlag bei 24,55 Sekunden. Der Kandidat für den leisen Klopfer bei 19,3 Sekunden erreicht nur 1,09 g und wird auch dort nicht gezählt. Die Zahl, die genau zur Erwartung passt, kommt also aus dem falschen Grund zustande. Wer nur auf die Zahl schaut, merkt das nie. An der Tür wird es noch unsicherer: Eine Türbewegung kann null, eine oder mehrere Personen bedeuten. Das ist kein Versagen der Auswertung, sondern ihr Normalfall. Was hilft: eine Stichprobe von Hand zählen und mit dem Sensor vergleichen, zwei unabhängige Verfahren kombinieren, etwa den Alvik vom Oktober und den Türsensor, und das Ergebnis mit den gewählten Einstellungen dokumentieren. Wie man das sauber festhält, ist Thema am Ende der Vorlesung.

## Vom Messen zum Handeln

Bisher haben unsere Mikrocontroller nur **gemessen**. Sie können aber auch **eingreifen** und ihre Umgebung verändern: Pflanzen gießen, Dinge greifen, heizen.

<div style="display: flex; gap: 1em; align-items: flex-start;">
<div style="flex: 1;">

![FarmBot über einem Hochbeet mit Salat](images/08_DemoMicroPython/FarmBot_Genesis.jpg "Foto: FarmBot, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:FarmBot_Genesis.jpg), CC BY 4.0")<!-- style="max-height: 25vh;" -->

**FarmBot:** fährt auf Schienen über ein Hochbeet, sät, gießt, jätet.

</div>
<div style="flex: 1;">

![Selbst gebauter Roboterarm mit Greifer](images/08_DemoMicroPython/Roboterarm_Arduino.jpg "Foto: Nicolò Bertuccioli, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Braccio_robotico_con_Arduino_01.jpg), CC BY-SA 4.0")<!-- style="max-height: 25vh;" -->

**Roboterarm:** Arduino und fünf Gelenke, greift und legt ab.

</div>
<div style="flex: 1;">

![3D-Drucker RepRap Prusa Mendel mit Filamentrolle](images/08_DemoMicroPython/RepRap_Prusa_Mendel.jpg "Foto: Julianh72, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Prusa_Mendel_RepRap_with_Filament_Spool.jpg), CC BY-SA 3.0")<!-- style="max-height: 25vh;" -->

**3D-Drucker (RepRap):** heizt die Düse auf rund 200 °C und fährt sie Schicht für Schicht.

</div>
</div>

--{{0}}--
Alle drei sind offene Projekte, Baupläne und Programme stehen im Netz. Der **FarmBot** ist ein Gartenroboter: Ein Portal fährt über das Beet, ein Werkzeugkopf setzt Samen, gießt einzelne Pflanzen und entfernt Unkraut. Seine Steuerplatine Farmduino trägt denselben Chip wie der Arduino Mega, dazu kommt ein Raspberry Pi für die Planung. Der **Roboterarm** ist ein Selbstbau: kleine Modellbaumotoren in jedem Gelenk, ein Arduino stellt ihre Winkel. Die **RepRap-Drucker** waren der Anfang der günstigen 3D-Drucker. Sie laufen häufig mit einem Arduino Mega und einer Zusatzplatine namens RAMPS. Der Drucker zeigt beide Seiten des Handelns: Er bewegt etwas, und er heizt. Damit die Düse ihre Temperatur hält, misst ein Fühler ständig, und der Mikrocontroller schaltet die Heizung nach. Das ist dasselbe Prinzip wie im Thermostat Ihrer Heizung. Auch viele Drohnen fliegen mit Software, die so entstanden ist: Das „Ardu“ im Namen des Autopiloten ArduPilot kommt von Arduino.

### Was ist ein Aktor?

**Ein Sensor macht aus der Umgebung ein elektrisches Signal, ein Aktor macht aus einem elektrischen Signal eine Wirkung auf die Umgebung**: Bewegung, Wärme, Licht oder Ton.

<!-- data-type="none" -->
| Aktor              | macht aus Strom          | Beispiel                     |
| :----------------- | :----------------------- | :--------------------------- |
| Elektromotor       | Drehung                  | Räder des Alvik              |
| Schrittmotor       | Drehung in festen Schritten | Achsen von 3D-Drucker und FarmBot |
| Servomotor         | einen bestimmten Winkel  | Gelenke des Roboterarms      |
| Heizwiderstand     | Wärme                    | Düse des 3D-Druckers         |
| Ventil, Pumpe      | fließendes Wasser        | FarmBot gießt                |
| Leuchtdiode, Lautsprecher | Licht, Ton        | Lampe auf dem Nano, Alarm    |

<!-- style="max-width: 520px;" -->
```ascii
+-----------+      +------------------+      +-----------+
|  Sensor   +----->|  Mikrocontroller +----->|   Aktor   |
|  misst    |      |  entscheidet     |      |  wirkt    |
+-----+-----+      +------------------+      +-----+-----+
      ^                                            |
      |              Umgebung                      |
      +--------------------------------------------+
```

--{{0}}--
Sensoren kennen Sie aus dieser Vorlesung: Der HS3003 macht aus Temperatur eine Zahl, der Beschleunigungssensor aus einem Ruck. Ein Aktor arbeitet in die andere Richtung. Der Mikrocontroller selbst kann allerdings kaum Kraft aufbringen: Ein Ausgang liefert gerade genug Strom für eine Leuchtdiode. Motoren und Heizungen brauchen deshalb eine Stufe dazwischen, einen Motortreiber oder ein Relais, das den großen Strom schaltet. Im Alvik übernimmt das der zweite Controller. Sobald Sensor und Aktor zusammenkommen, schließt sich ein Kreis: Was der Aktor bewirkt, misst der Sensor beim nächsten Mal. Genau das sehen wir jetzt am Alvik.

## Ein Roboterbeispiel

Unser Beispiel zum Anfassen: Der Alvik hat einen Abstandssensor und zwei Motoren als Aktoren. Er wertet jeden Messwert **sofort** aus und handelt danach: messen, vergleichen, Motoren stellen, wieder messen.

<!-- data-type="none" -->
| Was         | Alvik                                                                                 |
| :---------- | :------------------------------------------------------------------------------------ |
| Rechner     | Arduino Nano ESP32 mit MicroPython; Motoren und Sensoren hängen an einem zweiten Controller |
| Sensor      | Abstandssensor nach vorn: misst, wie lange Infrarotlicht bis zum Hindernis und zurück braucht, in fünf Zonen von links nach rechts |
| Aktoren     | zwei Räder mit je einem Elektromotor, Raddurchmesser 34 mm                                    |
| Bezug       | derselbe Roboter wie an der Hörsaaltür im Oktober                                     |

<!-- style="max-width: 900px;" -->
```ascii
   Sensoren                                                                  Aktoren

                              +-------------------------------+
                              |  Arduino Nano ESP32           |
                              |  unser MicroPython‑Programm   |
                              +-------+---------------+-------+
                                      |               ^
                              Befehle |               | Messwerte
                                      v               |
+------------------------+    +-------+---------------+-------+    +---------------+    +-------------+
| Abstand vorn, 5 Zonen  +--->|                               +--->| Motortreiber  +--->| 2 Motoren,  |
+------------------------+    |  zweiter Controller (STM32)   |    +---------------+    | Räder       |
| Farbe, Linie am Boden  +--->|  betreibt alle Sensoren       |                         +------+------+
+------------------------+    |  und Aktoren                  |    +---------------+           |
| Neigung, Drehung       +--->|                               +--->| 2 bunte LEDs  |           |
+------------------------+    |                               |    +---------------+           |
| 7 Tasten               +--->|                               |                                |
+------------------------+    |                               |<-------------------------------+
                              +-------------------------------+  Drehgeber: wie weit drehten sich die Räder?
```

![Der Alvik von vorn: oben der Nano ESP32 mit USB-Kabel, im „Gesicht“ zwischen den Augen das Fenster des Abstandssensors](images/08_DemoMicroPython/Alvik_vorn.jpg "Foto: Sebastian Zug, Hörsaal FOR-0270, Oktober 2026")<!-- style="max-height: 22vh;" -->

Mehr zum Alvik: [Produktseite und Datenblatt](https://docs.arduino.cc/hardware/alvik/), [Handbuch](https://docs.arduino.cc/tutorials/alvik/user-manual)

--{{0}}--
So ist der Alvik aufgebaut. Unser Programm läuft auf dem Nano ESP32 oben. Es spricht weder Sensoren noch Motoren direkt an, sondern schickt Befehle an einen zweiten Controller und bekommt Messwerte zurück. Zwischen diesem Controller und den Motoren sitzt ein Motortreiber, genau die Stufe, die ein Mikrocontroller-Ausgang für große Ströme braucht. Laut Datenblatt schafft der Alvik so bis zu 13 Zentimeter pro Sekunde. Die Drehgeber an den Motoren sind selbst Sensoren: Sie melden, wie weit sich die Räder tatsächlich gedreht haben. Für unseren Handfolger brauchen wir nur einen kleinen Teil davon: die mittlere Abstandszone und die beiden Motoren.

--{{0}}--
Der Abstandssensor misst eine Laufzeit. Er schickt einen kurzen Lichtblitz im unsichtbaren Infrarot los und stoppt, wann das Licht zurückkommt. Licht legt in einer Milliardstel Sekunde rund 30 Zentimeter zurück; eine Hand in 15 Zentimetern Abstand bedeutet also hin und zurück eine Nanosekunde. Der Chip (VL53L7CX) misst das für mehrere Felder nebeneinander, der Alvik fasst die vordere Reihe zu fünf Zonen zusammen. Wie beim Nano gilt: Unser Programm spricht den Sensor nicht selbst an. Ein zweiter Controller im Roboter betreibt Sensoren und Motoren, unser Programm fragt ihn über eine Bibliothek.

### Der Regelkreis

**Der Roboter vergleicht immer wieder Messung und Ziel** und stellt daraus die Motoren. Was er tut, verändert die nächste Messung: Das ist ein geschlossener Kreis.

<!-- style="max-width: 860px;" -->
```ascii
                         Fehler                  Tempo                             Hand bewegt sich
 Ziel                    in mm                   in U∕min                                  |
 150 mm   +-------------+     +-----------------+     +-----------+     +-----------+      v
 -------->| vergleichen +---->| mal 1,0 und     +---->| Motoren   +---->| Alvik     +------+------+
          | Abstand     |     | auf ±60 kappen  |     | drehen    |     | fährt     |             |
          | minus Ziel  |     +-----------------+     +-----------+     +-----------+             |
          +------+------+                                                                         |
                 ^                                                                                |
                 |                         +----------------------+                               |
                 +-------------------------+ Abstandssensor       |<------------------------------+
                   gemessener Abstand      | misst die Mitte      |   wirklicher Abstand zur Hand
                                           +----------------------+
```

| Begriff       | Im Alvik                                    | Im Thermostat              |
| :------------ | :------------------------------------------ | :------------------------- |
| Ziel          | 150 mm Abstand                              | 21 °C                      |
| Messung       | Abstandssensor, mittlere Zone               | Thermometer im Raum        |
| Stellgröße    | Tempo der Räder                             | Ventil am Heizkörper       |
| Störung       | Hand bewegt sich                            | Fenster wird geöffnet      |

--{{0}}--
Bei der Hörsaaltür lief der Kreis nur in eine Richtung: Der Sensor misst, die Daten landen in einer Datei, ausgewertet wird später. Beim Alvik führt der Pfeil zurück. Jede Fahrt ändert den Abstand, den der Sensor als Nächstes misst. Niemand muss eingreifen, solange der Kreis funktioniert. Genau das macht ihn aber auch empfindlich: Ein falscher Messwert wird nicht in einer Tabelle sichtbar, sondern sofort in eine Bewegung übersetzt. Die Hand ist die Störung, auf die der Kreis reagieren soll. Sie bewegt sich, ohne den Roboter zu fragen.

### Das Programm

```python handfolgen.py
from arduino_alvik import ArduinoAlvik
from time import sleep_ms, ticks_ms

ZIEL = 150                      # Wunschabstand zur Hand in mm

alvik = ArduinoAlvik()
alvik.begin()

while True:
    links, ml, mitte, mr, rechts = alvik.get_distance("mm")
    fehler = mitte - ZIEL       # zu weit weg: positiv, zu nah: negativ
    tempo = max(-60, min(60, fehler * 1.0))
    alvik.set_wheels_speed(tempo, tempo)
    print(ticks_ms(), mitte, tempo, sep=";")
    sleep_ms(50)
```

**Je größer der Abstand, desto schneller fährt der Roboter**, höchstens 60 Umdrehungen pro Minute (etwa 11 cm/s), vorwärts oder rückwärts.

<!-- data-type="none" -->
| Im Programm                        | Bedeutung                                                                 |
| :--------------------------------- | :------------------------------------------------------------------------ |
| `ArduinoAlvik()`, `alvik.begin()`  | Verbindung zum zweiten Controller aufbauen, der Motoren und Sensoren betreibt |
| `get_distance("mm")`               | fünf Abstände in Millimetern, von links nach rechts; wir nutzen nur `mitte` |
| `fehler = mitte - ZIEL`            | **vergleichen**: wie weit sind wir vom Ziel weg, und in welche Richtung?  |
| `fehler * 1.0`                     | **umrechnen**: 1 mm Abweichung ergibt 1 Umdrehung pro Minute              |
| `max(-60, min(60, …))`             | **kappen**: nie schneller als 60, weder vor noch zurück                   |
| `set_wheels_speed(tempo, tempo)`   | **handeln**: beide Räder gleich schnell, also geradeaus                   |
| `print(…, sep=";")`                | jede Runde eine CSV-Zeile: Zeit, Abstand, Tempo                           |
| `sleep_ms(50)`                     | 20 Runden pro Sekunde                                                     |

--{{0}}--
Fast alles kennen Sie: `get_distance` liefert fünf Werte, die wir wie in Vorlesung 07 in fünf Variablen auspacken. `min` und `max` begrenzen das Tempo nach oben und unten: `min(60, …)` lässt höchstens 60 durch, `max(-60, …)` mindestens minus 60. Neu ist nur die Idee, die Abweichung vom Ziel in eine Geschwindigkeit umzurechnen. Ist die Hand weiter weg als 15 Zentimeter, fährt der Roboter vor; ist sie näher, fährt er zurück; stimmt der Abstand, bleibt er stehen. Die `print`-Zeile macht aus dem Roboter nebenbei einen Datenlogger, genau wie beim Nano.

--{{0}}--
Der Faktor `1.0` entscheidet, wie entschlossen der Roboter fährt. In der Probefahrt mit `0.3` ergab eine Hand fünf Zentimeter zu weit weg nur 15 Umdrehungen pro Minute, knapp 3 Zentimeter pro Sekunde: Der Roboter kroch hinterher und holte die Hand nie ein. Mit `1.0` sind es 50 Umdrehungen. Wird der Faktor zu groß, schießt der Roboter über das Ziel hinaus und pendelt vor und zurück. Die 50 Millisekunden Pause sind übrigens schneller, als der Sensor liefert: In der Probefahrt wiederholte rund ein Drittel der Zeilen den vorigen Abstand.

### Was die Daten zeigen

![Abstand und Tempo des Alvik in einer Probefahrt über 20 Sekunden](images/08_DemoMicroPython/Alvik_Fahrprobe.png)<!-- style="max-height: 45vh;" -->

Probefahrt vom 14.12.2026, 20 s, Hand vor dem Roboter hin und her bewegt.

* **Das Tempo ist der Abstand**, um 150 mm verschoben und bei ±60 abgeschnitten.
* **Der Abstand pendelt** zwischen 68 und 222 mm um das Ziel; nur jede zehnte Messung lag näher als 1 cm daran.
* **An der Grenze** (flache Stücke) fährt der Roboter so schnell er darf, in gut einem Fünftel der Zeit, bevor die Hand wegging.

--{{0}}--
Lesen Sie die beiden Kurven übereinander. Wo der Abstand über der gestrichelten Ziellinie liegt, ist das Tempo positiv, der Roboter fährt vor; darunter fährt er zurück. Weil das Programm nichts anderes tut als abziehen, malnehmen und kappen, sieht die untere Kurve aus wie die obere. Die flachen Stücke sind die Grenze: Zwischen 9 und 10 Sekunden war die Hand nur rund 8 Zentimeter entfernt, der Roboter fuhr mit voller Kraft zurück und kam trotzdem nicht weg, weil die Hand nachkam. Dass der Abstand pendelt, liegt an beidem: Die Hand bewegt sich, und der Roboter reagiert erst auf das, was er gerade gemessen hat. Ganz rechts sehen Sie die Dreiecke: Dort war die Hand weg. Darum geht es auf der nächsten Folie.

### Was schiefgeht: Die Hand ist weg

Ziehen Sie die Hand weg: Der Roboter **beschleunigt** auf das Nächste zu, das er sieht, etwa die Wand. Er weiß nicht, was eine Hand ist, nur wie weit das Nächste entfernt ist.

Das Programm fragt nie, **was** der Sensor misst, sondern nur, **wie viel**.

--{{0}}--
In der Probefahrt sprang der Abstand von einer Messung zur nächsten von 18 Zentimetern auf über 1,8 Meter, und der Roboter gab Vollgas. Während die Hand am Rand des Sensors war, wechselte der Wert sogar mehrmals pro Sekunde zwischen 15 Zentimetern und fast 2 Metern hin und her – und das Tempo zwischen Stillstand und Vollgas. Der Personenzähler im Oktober war hier schlauer: Er lernte zu Beginn, wie weit die Wand entfernt ist, und hielt nur Abstände davor für Menschen. Dieses Wissen fehlt unserem Handfolger. Beim Zählen führt ein falsch gedeuteter Wert höchstens zu einer falschen Zahl, beim Fahren zu einem Roboter, der vom Tisch fällt. Je direkter Daten in Handlungen übergehen, desto teurer wird ein falsch gedeuteter Wert.

## Daten professionell sammeln und aufbewahren

Unsere CSV-Datei mit Datum im Namen reicht für heute. Für die Forschung reicht sie nicht: In einem Jahr weiß niemand mehr, mit welchem Board, welchem Treiber und an welchem Tisch sie entstanden ist.

<!-- data-type="none" -->
| Frage                                  | unsere CSV         | DWD                         | Forschungsrepositorium      |
| :------------------------------------- | :----------------- | :-------------------------- | :-------------------------- |
| Wer hat wo womit gemessen?             | nirgends notiert   | Metadaten je Station        | Pflichtangaben              |
| Was bedeuten Spalten und Einheiten?    | nur `ms;x;y;z`     | Beschreibung je Datei       | Pflichtangaben              |
| Wie finde ich die Daten in zehn Jahren? | Laptop von heute  | Climate Data Center         | dauerhafte Kennung (DOI)    |
| Darf ich sie verwenden?                | unklar             | Lizenz CC BY 4.0            | Lizenz je Datensatz         |

--{{0}}--
Der DWD macht vor, was eine gute Datensammlung braucht: Zu jeder Station gibt es Metadaten mit Ort, Höhe, Geräten und Umzügen, etwa den der Station Chemnitz 1976. Ohne diese Angaben wüssten wir nicht, dass die Chemnitzer Messreihe aus Vorlesung 07 zwei Standorte mischt. Unsere eigene Datei hat davon noch nichts.

### Aggregieren: Was vom Rohwert übrig bleibt

Der DWD veröffentlicht Tagesmittel, nicht jede Einzelmessung. Wer zusammenfasst, entscheidet, was verloren geht.

* Unser Klopfen: 800 Werte pro Sekunde. Ein Mittelwert pro Sekunde lässt jeden Klopfer verschwinden, er dauert nur wenige Millisekunden.
* Die Temperatur: Ein Wert pro Minute genügt, ein Tagesmittel für den Vergleich mit dem Fichtelberg auch.
* Regel: **Rohdaten aufbewahren**, Zusammenfassungen daraus berechnen und den Rechenweg festhalten.

--{{0}}--
Aggregieren heißt, viele Werte zu einem zusammenzufassen, etwa zu einem Mittel, einem Maximum oder einer Anzahl. Was sinnvoll ist, hängt von der Frage ab: Für „Wie warm war der Tag?“ genügt das Mittel, für „Wie oft wurde geklopft?“ braucht man jede Spitze. Weil sich die Frage später ändern kann, bleiben die Rohdaten erhalten. In Vorlesung 12 fassen wir mit pandas ganze Messreihen so zusammen.

### Dokumentieren: Metadaten gehören zur Datei

Neben jede Datei eine kurze Beschreibung, die ohne uns verständlich ist:

```text LIESMICH.txt
Datei:     klopfen_2026-12-14.csv
Inhalt:    Klopfen auf einen Schreibtisch, 35 Sekunden, 29 716 Zeilen
           (Ausschnitt 10 bis 45 s einer Aufnahme von 90 s)
Gerät:     Arduino Nano 33 BLE Sense Rev 2, MicroPython 1.29.0
Sensor:    BMI270, Messbereich ±16 g, bestellt 800 Werte/s;
           über USB kommen etwa 850 Zeilen/s an (Werte teils doppelt)
Spalten:   ms = Millisekunden seit Start des Boards (keine Uhrzeit!)
           x, y, z = Beschleunigung in g, drei Nachkommastellen
Ort:       Board flach auf dem Tisch, Freiberg, 14.12.2026
Geplant:   neun Klopfer in drei Gruppen zu drei
Bekannt:   Treiber bmi270 setzt die Messrate falsch, nur 400 und 800 stimmen
Programm:  strom2.py (wie tuer.py aus Vorlesung 08, mit Zeitbegrenzung)
Lizenz:    CC BY 4.0, Erhebung, Analyse und Visualisierung digitaler Daten,
           TU Bergakademie Freiberg
```

--{{0}}--
Solche Angaben heißen Metadaten: Daten über die Daten. Besonders wichtig sind die Dinge, die niemand aus den Zahlen erraten kann: dass `ms` keine Uhrzeit ist, sondern beim Einschalten des Boards bei null beginnt, dass neun Klopfer geplant waren, und dass der Treiber für den Beschleunigungssensor eine andere Messrate einstellt als bestellt, wenn man nicht 400 oder 800 Werte pro Sekunde wählt. Die Lizenzzeile sagt, wer die Daten wie nutzen darf. Diese Datei liegt so neben den Klopfdaten im Kursrepositorium. Genau solche Angaben haben uns beim DWD geholfen.

### Speichern und teilen: FAIR

Forschungsdaten sollen **FAIR** sein: auffindbar (Findable), zugänglich (Accessible), mit anderen Daten kombinierbar (Interoperable) und wiederverwendbar (Reusable).

* **[PANGAEA](https://www.pangaea.de)**: Erd- und Umweltdaten, betrieben vom Alfred-Wegener-Institut und vom MARUM in Bremen; jeder Datensatz bekommt eine dauerhafte Kennung (DOI).
* **[OpARA](https://opara.zih.tu-dresden.de)**: Repositorium der TU Dresden und der TU Bergakademie Freiberg, in Freiberg betreut vom [Universitätsrechenzentrum](https://tu-freiberg.de/en/universitatsrechenzentrum/service-portfolio/sicherheit/archiving-opara); Daten werden mindestens zehn Jahre archiviert und können mit DOI veröffentlicht werden.
* **[DWD Climate Data Center](https://opendata.dwd.de/climate_environment/CDC/)**: unsere Wetterdaten, mit Metadaten und Lizenz.

Zum Nachlesen: [forschungsdaten.info](https://forschungsdaten.info), das deutschsprachige Portal zum Umgang mit Forschungsdaten; die FAIR-Prinzipien im Original: [Wilkinson u. a. 2016](https://doi.org/10.1038/sdata.2016.18).

--{{0}}--
Die FAIR-Prinzipien wurden 2016 in der Zeitschrift Scientific Data veröffentlicht (Wilkinson und andere) und sind heute bei vielen Förderern Voraussetzung. Eine DOI ist eine dauerhafte Kennung wie die ISBN eines Buches: Auch wenn ein Server umzieht, führt sie zum Datensatz. Ein Repositorium übernimmt, was ein Laptop nicht leisten kann: Sicherung an mehreren Orten, feste Versionen und eine Adresse, die in zehn Jahren noch gilt.

### Faustregeln für eigene Messdaten

Was Sie schon beim nächsten eigenen Versuch beachten können:

* **Rohdaten nie überschreiben.** Originaldatei schreibgeschützt ablegen, jede Auswertung schreibt eine neue Datei.
* **Sprechende Dateinamen** mit Datum im Format Jahr-Monat-Tag, ohne Leerzeichen und Umlaute: `tuer_2026-12-14_17-05.csv` sortiert sich von selbst richtig.
* **Offene Textformate** wie CSV statt nur Excel-Dateien; Trennzeichen und Dezimalzeichen in die Beschreibung schreiben.
* **Fehlwerte einheitlich markieren**, etwa mit `-999` wie der DWD, und das dokumentieren. Nie stillschweigend löschen.
* **Zeit eindeutig machen:** Startzeit und Zeitzone notieren. `ticks_ms()` allein ist keine Uhrzeit.
* **3-2-1-Regel für Sicherungen:** drei Kopien, auf zwei verschiedenen Speichern, eine davon an einem anderen Ort.
* **Personen mitdenken:** Unser Türsensor zählt nur Erschütterungen. Sobald Daten einzelne Menschen erkennbar machen (Kamera, Name, Ort), gilt der Datenschutz.

--{{0}}--
Keine dieser Regeln kostet viel Zeit, wenn man sie von Anfang an befolgt, und jede spart viel Zeit, wenn man es nicht tut. Das Datum im Format Jahr-Monat-Tag ist dafür ein gutes Beispiel: Dateinamen mit Tag-Monat-Jahr sortiert der Rechner falsch, der 01.02. landet vor dem 31.01. Die 3-2-1-Regel klingt übertrieben, bis ein Laptop gestohlen wird oder ein USB-Stick nicht mehr lesbar ist. Und beim Datenschutz lohnt sich ein Blick auf unseren Personenzähler aus dem Oktober: Der Abstandssensor sieht keine Gesichter, er misst nur Entfernungen. Eine Kamera an derselben Stelle würde Menschen erkennbar machen, und dann gelten die Regeln des Datenschutzes. Wer an der Universität ernsthaft Forschungsdaten sammelt, wendet sich an die Universitätsbibliothek und an das Rechenzentrum, das OpARA betreut.

### Zum Weiterschauen

<!-- data-type="none" -->
| Video                                                                                         | Worum es geht                                                             | Von, Lizenz                          |
| :-------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------ | :----------------------------------- |
| [Was sind Forschungsdaten?](https://av.tib.eu/media/68873)                                    | humorvoll: Forschungsdaten sind viel mehr als Zahlen                       | FDM-ndsHAW, 2024, CC BY 4.0          |
| [Was ist FDM?](https://av.tib.eu/media/68163)                                                 | humorvoll: was Forschungsdatenmanagement ist und wem es nützt              | FDM-ndsHAW, 2024, CC BY 4.0          |
| [Die FAIR-Prinzipien](https://av.tib.eu/media/68607)                                          | die vier Buchstaben und was man konkret dafür tut: Kennung, Metadaten, Lizenz | Universität Duisburg-Essen, ORCA.nrw, 2024, CC BY 4.0 |
| [Data Sharing and Management Snafu in 3 Short Acts](https://av.tib.eu/media/31036)            | englisch, Trickfilm: Jemand bittet um Daten, und alles geht schief | NYU Health Sciences Libraries, 2012, CC BY 3.0 |

Alle Videos liegen im AV-Portal der Technischen Informationsbibliothek (TIB) und dürfen mit Namensnennung weitergegeben werden.

--{{0}}--
Wenn Sie nur eines schauen: Der englische Trickfilm aus New York zeigt in wenigen Minuten, wie es klingt, wenn jemand nach Jahren Daten haben möchte und die Gegenseite nicht mehr weiß, wo sie liegen, in welchem Format sie sind und was die Spalten bedeuten. Fast jede Szene passt zu einer Faustregel der vorigen Folie. Die beiden Videos aus Niedersachsen sind kurze, humorvolle Einstiege auf Deutsch, das Video aus Duisburg-Essen erklärt die FAIR-Prinzipien Schritt für Schritt.

## Ausblick

* **Zwei Boards, ein Klopfer:** Zwei Boards auf demselben Tisch spüren denselben Klopfer verschieden stark, und ihre Uhren laufen nicht zusammen. Woran liegt das, am Abstand oder am Sensor?
* **Die Daten kommen wieder:** Die heute gespeicherten Dateien werten wir im Januar mit NumPy und pandas aus (Vorlesungen 10 und 11), Messfehler eingeschlossen.
* **Und der DWD?** Auch dort wechseln Standorte und Geräte. In Vorlesung 14 fragen wir, wann man einem Ergebnis trauen kann.

## Kontrollfragen

**Was meldet der Temperatursensor HS3003, wenn der Treiber ihn eine Sekunde nach der letzten Messung fragt und sofort liest?**

[( )] die aktuelle Raumtemperatur
[( )] die Temperatur von vor einer Sekunde
[(X)] 125 °C und 100 %: lauter Einsen, als „veraltet“ markiert
[( )] eine Fehlermeldung
***
Der Sensor schläft, bis er eine Anfrage bekommt, und braucht dann rund 34 ms. Wer sofort liest, bekommt die alte Antwort. Liegt die letzte Messung etwa eine Sekunde zurück, stehen dort nur Einsen, und die Umrechnung macht daraus den größten möglichen Wert. Python meldet keinen Fehler: Das Programm läuft, die Zahl ist trotzdem falsch.
***

**Wie viele Klopfer zählt die Funktion `zaehle_klopfer` aus der Auswertung hier?**

```python
zeiten = [0, 10, 20, 500, 510, 1200]
betrag = [1.0, 1.5, 1.4, 1.3, 1.0, 1.6]
print(zaehle_klopfer(zeiten, betrag, 1.2, 300))
```

[( )] 2
[(X)] 3
[( )] 4
[( )] 6
***
Über 1,2 g liegen die Werte bei 10, 20, 500 und 1200 ms. Der Wert bei 20 ms kommt nur 10 ms nach dem gezählten bei 10 ms, also innerhalb der Pause von 300 ms: Er gehört zum selben Klopfer. Gezählt werden 10, 500 und 1200 ms. Ohne Pause wären es 4.
***

**Die Hand ist 8 cm vor dem Alvik, das Ziel 15 cm. Welches Tempo stellt `handfolgen.py` ein?**

```python
fehler = 80 - 150
tempo = max(-60, min(60, fehler * 1.0))
```

[( )] -70
[(X)] -60
[( )] 0
[( )] 60
***
Der Fehler ist −70 mm, der Roboter soll also zurückfahren. `min(60, -70)` lässt −70 durch, `max(-60, -70)` kappt auf −60. Das Minus heißt rückwärts.
***

**Welche Aussagen stimmen?**

[[X]] Ein Motor ist ein Aktor: Er macht aus einem elektrischen Signal eine Bewegung.
[[ ]] `ticks_ms()` liefert die Uhrzeit der Messung.
[[X]] Einen unmöglichen Messwert markiert man mit `-999`, statt die Zeile zu löschen.
[[ ]] Wenn ein Ergebnis über einen weiten Bereich der Schwelle gleich bleibt, ist es richtig.
[[X]] Rohdaten bewahrt man auf; Mittelwerte und Zählungen berechnet man daraus.
***
`ticks_ms()` zählt Millisekunden seit dem Einschalten des Boards; die Uhrzeit des Starts muss man selbst notieren. Ein breites Plateau macht ein Ergebnis stabil, aber nicht richtig: Bei den Klopfdaten kamen über einen weiten Bereich 8 heraus, geplant waren 9.
***

## Nächste Woche

Nach den Ferien, am **4. Januar**, geht es mit Vorlesung 09 weiter: Ihre Funktionen wandern in eine eigene Datei, ein **Modul**, so wie der Treiber `hs3003` heute. Eine Funktion sucht eine Spalte über ihren Namen, `try` und `except` fangen erwartete Fehler ab, etwa eine fehlende Datei, und Einstellungen wie Stationen und Dateipfade kommen aus einer Konfigurationsdatei statt fest in den Code.

**Über Weihnachten, wenn Sie mögen**

- [ ] Schauen Sie eines der Videos von der Folie „Zum Weiterschauen“, etwa den englischen Trickfilm über Datenmanagement (knapp 5 Minuten).
- [ ] Nehmen Sie eine Datei aus Ihrem Studium, etwa eine Messreihe aus einem Praktikum, und schreiben Sie eine `LIESMICH.txt` dazu wie auf der Folie „Dokumentieren“.
- [ ] Öffnen Sie die Klopfdaten von Schritt 2 und suchen Sie die Schwelle, bei der genau 9 Klopfer gezählt werden. Lassen Sie sich die Zeiten der Treffer ausgeben: Welcher ist der neunte?

**Zur Übung**

Blatt 8 wiederholt die erste Hälfte des Semesters und steht nach der Vorlesung in [OPAL](https://bildungsportal.sachsen.de/opal/auth/RepositoryEntry/469368834). Besprochen wird es in der Übung ab dem 4. Januar.

**Zum Wiederholen:** Die Begriffe dieser Vorlesung finden Sie in der [Kurslandkarte](https://tubaf-ifi-liascript.github.io/VL_EAVD/kurslandkarte/#termin=8).

Schöne Feiertage!
