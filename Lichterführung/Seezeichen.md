# Das System hinter den Seezeichen

Logik der IALA-Seezeichen für Segler: Jedes Seezeichen beantwortet genau eine Frage, und die Antwort ist über mehrere Kanäle zugleich codiert.

## Die Kanäle

| Kanal | Wann sichtbar | Codiert über |
|---|---|---|
| Farbe + Form | Tag | Körperfarbe, Tonnenform, Toppzeichen |
| Licht | Nacht | Lichtfarbe + Rhythmus |

Beide Kanäle tragen dieselbe Information, ähnlich wie Redundanz bei der Fehlerkorrektur. Wer also nachts den Rhythmus nicht ganz erkennt, hat meist noch die Lichtfarbe als zweiten Hinweis.

## Die Fragen, die die Zeichenarten beantworten

| Zeichenart | Frage | Tag | Nacht |
|---|---|---|---|
| Lateral | Auf welcher Seite des Fahrwassers bin ich? | rot / grün, Zylinder / Kegel | rot / grün, Rhythmus frei |
| Kardinal | In welcher Himmelsrichtung vom Zeichen ist sicheres Wasser? | gelb-schwarz, zwei Kegel | weiß, schnelles Blitzen (Zifferblatt) |
| Einzelgefahr | Wo genau ist die Gefahr, rundum befahrbar? | rot-schwarz, zwei Kugeln | weiß, Fl(2) |
| Sichere Wasser | Hier ist rundum frei | rot-weiß senkrecht, eine Kugel | weiß, Iso / Oc / LFl |
| Sonder | Kein Navigationshinweis (Kabel, Übungsgebiet) | gelb, X | gelb, Rhythmus frei |

Die Unterscheidung relativ (Lateral: abhängig von deiner Fahrtrichtung) und absolut (Kardinal: Himmelsrichtung) ist der wichtigste Denkschritt. Lateralzeichen gelten nur in Hauptfahrtrichtung, Kardinalzeichen immer.

## Die Eselsbrücken sind keine Willkür

**Kardinal, Toppzeichen:** Die beiden Kegel zeigen mit ihrer Spitze, wo das Schwarz sitzt.

- Nord: beide Spitzen oben (schwarz oben)
- Süd: beide Spitzen unten
- Ost: Basis an Basis, Form wie ein Ei (O)
- West: Spitze an Spitze, Form wie eine Sanduhr (W)
  
Die Farbe folgt den Spitzen: Das Schwarz sitzt immer dort, worauf die Kegelspitzen zeigen.
Nord: Spitzen zeigen nach oben, also schwarz oben, gelb unten.
Süd: Spitzen zeigen nach unten, also schwarz unten, gelb oben.
Ost: Spitzen zeigen nach oben und unten, also schwarz oben und unten, gelb in der Mitte.
West: Spitzen zeigen zur Mitte, also schwarz in der Mitte, gelb oben und unten.

**Kardinal, Licht:** Die Blitzzahl entspricht der Uhrzeit am Zifferblatt: Ost 3, Süd 6, West 9. Nord (12) bleibt dauernd schnell, weil 12 Blitze zu lang wären. Süd bekommt einen Langblitz zusätzlich, damit man beim Mitzählen 6 nicht mit 3 oder 9 verwechselt.

**Einzelgefahr:** zwei Kugeln, zwei Blitze, die Zahl 2 wiederholt sich.

**Sichere Wasser:** nur eine runde Kugel, symmetrisches Muster, weil es "rundum" bedeutet.

## Die Lichtcharakteristik als Grammatik

Eine Kennung besteht aus Bausteinen:

> **Typ (Gruppe) Farbe Periode**, z. B. Fl(2) W 10s = zwei weiße Blitze alle 10 Sekunden

Typen:

- **F:** fest
- **Fl:** Blitz (Licht kürzer als Dunkel)
- **Oc:** unterbrochen (Licht länger als Dunkel)
- **Iso:** gleich lang
- **Q / VQ:** schnell / sehr schnell
- **LFl:** Langblitz

Die Lichtfarbe folgt der Zeichenart (rot/grün lateral, weiß kardinal, gelb sonder). Der Rhythmus differenziert innerhalb der weißen Zeichen (Kardinal vs. Einzelgefahr vs. Sichere Wasser).