# Gerippten-Halter

Halter zum 3D-Drucken für ein **Geripptes (Apfelweinglas, 0,3 l)** an einer starren Fahrradgabel. Je ein Halter links und rechts, zum Transport leerer Gläser.

Projektseite: https://mchwrk.de/projekte/gerippten-halter/

![Zwei Halter an der Gabel](bilder/halter-an-der-gabel.png)

**Video:** [Halter am Rad, Glas herausnehmen und einsetzen](video/gerippten-halter-video.mp4) (Computeranimation, 18 Sekunden)

> **Ungetesteter Prototyp.** Der Halter wurde noch nicht gebaut oder gefahren, die Festigkeit ist nur berechnet. Löst sich ein Halter oder ein Glas, kann es ins Vorderrad geraten und einen Sturz verursachen. Lass Entwurf und Montage vor der ersten Fahrt von einer fachkundigen Person ansehen. Nutzung auf eigene Gefahr.

## Varianten

| Variante | Transportiert | Anbau |
|---|---|---|
| **Gerippten-Halter** (diese Seite) | 2 leere Gläser | je eins links und rechts |
| [Flasche und Gläser geteilt](flasche-glaeser-geteilt/README.md) | 1,0-l-Flasche und 2 leere Gläser | Flasche links, Gläser rechts |
| [Flasche und Gläser an einem Gabelbein](flasche-und-glaeser/README.md) | 1,0-l-Flasche und 2 leere Gläser | alles an einem Gabelbein, wenig Platz für den Schuh |

Alle drei sind ungetestete Entwürfe. Der Rest dieser Seite beschreibt den Gerippten-Halter.

## Druckdateien

| Drucker | Datei | Inhalt |
|---|---|---|
| Bambu Lab A1 mini | [gerippten-halter_bambu-a1-mini.3mf](druck/gerippten-halter_bambu-a1-mini.3mf) | beide Halter |
| Bambu Lab P1P, P1S, P2S | [gerippten-halter_bambu-p1-p2s.3mf](druck/gerippten-halter_bambu-p1-p2s.3mf) | beide Halter |
| Creality Ender 3 | [gerippten-halter_ender-3.3mf](druck/gerippten-halter_ender-3.3mf) | beide Halter |
| Andere Drucker | [gerippten-halter_einzeln.stl](druck/gerippten-halter_einzeln.stl) | ein Halter, zweimal drucken |

Links und rechts sind das gleiche Teil. Ein Halter misst 113 x 80 x 124 mm.

Die Dateien enthalten kein Druckerprofil und keinen G-Code: Drucker und PETG-Profil im Slicer auswählen und selbst slicen. Bisher ist noch keine der Dateien gedruckt worden.

### Einstellungen

- Material: PETG. PLA wird in der Sonne weich.
- 5 Wände, 40 % Füllung, 0,2 mm Schichthöhe
- Aufrecht drucken, Boden aufs Druckbett, ohne Stützen
- Verbrauch: etwa 286 g für beide Halter

Manche Slicer übernehmen die Einstellungen aus der 3MF nicht. Dann die Werte von Hand setzen. Am besten zuerst nur einen Halter drucken und anprobieren.

## Passt es bei dir?

Der Halter ist für diese Maße gebaut. Bitte vor dem Druck nachmessen:

| Maß | Wert |
|---|---|
| Glas oben | 80 mm |
| Glas unten | 55 mm |
| Glas Höhe | 134 mm |
| Gabelrohr | 28 mm, rund |
| Gewindeösen je Gabelbein | 2 x M5, Abstand 64 mm, außen |
| Überstand der Ösen über das Rohr | höchstens 1 mm |
| Freie Gewindetiefe | mindestens 10 mm |

Außen am Gabelbein darf keine Bremsleitung und kein Kabel verlaufen.

## Material für zwei Halter

- 4 Metallhülsen, 8 mm außen, 5,3 mm innen, 10 mm lang
- 4 Scheiben M5, 15 mm außen
- 4 Schrauben M5x20 mit trockener Nylon-Klemmbeschichtung (Länge erst nach dem Messen der Gewindetiefe kaufen)
- 2 Klettbänder mit Öse, 20 x 400 mm
- Moosgummi, 2 mm, selbstklebend oder mit passendem Kleber

## Montage

1. Halter außen ans Gabelbein setzen. Das Rohr muss an beiden Flanken der V-Nut anliegen und darf nicht kippeln.
2. Hülsen von innen einschieben, bis sie die Ösen berühren. Steht eine Öse vor, die Hülse um diesen Betrag kürzen.
3. Schrauben mit Scheiben eindrehen, die untere durch die mittlere Raute. Abwechselnd mit 2 bis 3 Nm anziehen, aber nie fester, als der Gabelhersteller erlaubt. Kein flüssiges Sicherungsmittel verwenden, es kann den Kunststoff angreifen.
4. Boden und Rand innen mit Moosgummi bekleben. Das Glas soll satt sitzen, aber nicht klemmen.
5. Klettband durch den Schlitz, um den Steg und durch die eigene Öse ziehen. Kräftig daran ziehen: Es darf nicht herausrutschen.
6. Band über das Glas, durch die äußere Lasche und mindestens 50 mm auf sich selbst zurückkletten.

![Einzelner Halter](bilder/halter-einzeln.png)

## Vor jeder Fahrt

- **Nie mit offenem Klettband fahren.** Ein offenes Band bleibt am Halter hängen, reicht bis zum Rad und kann es über die Speichen blockieren. Das kann auch passieren, wenn sich ein nasses oder schmutziges Klettband unterwegs löst. Ohne Flasche oder Glas das Band ganz abnehmen.
- Schrauben und Klettband prüfen, nichts darf wackeln.
- Lenker voll einschlagen: Nichts darf Reifen, Bremse, Rahmen oder Schuhe berühren.
- Jeder Halter ragt etwa 19 cm von der Radmitte nach außen. Vorsicht an Engstellen.
- Nur leere Gläser transportieren. Vor dem Trinken auf Risse und Splitter prüfen und abspülen.

## Festigkeit

Berechnet, nicht gemessen. Ziel war jeweils Faktor 3:

| Fall | Angenommene Last | Faktor |
|---|---|---|
| Schlagloch | 120 N nach unten | 6,2 |
| Stoß von vorn | 60 N | 4,2 |

Nicht geprüft: Dauerrütteln, Hitze, Sturz, Verschraubung und Klettband.

## CAD-Dateien

- [gerippten-halter.step](cad/gerippten-halter.step): der Halter zum Ändern
- [baugruppe-mit-gabel-und-glas.step](cad/baugruppe-mit-gabel-und-glas.step): Halter mit Gabel, Glas und Schrauben

Entworfen mit Hilfe von Claude (KI).

## Lizenz

[MIT](LICENSE)
