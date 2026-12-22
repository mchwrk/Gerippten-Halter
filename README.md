# Gerippten-Halter

Halter zum 3D-Drucken für ein **Geripptes (Apfelweinglas, 0,3 l)** an einer starren Fahrradgabel. Je ein Halter links und rechts, zum Transport leerer Gläser. Ein Riemen mit Schnellspanner hält das Glas.

Projektseite: https://mchwrk.de/projekte/gerippten-halter/

![Zwei Halter an der Gabel](bilder/halter-an-der-gabel.png)

**Video:** [Halter am Rad, Glas herausnehmen und einsetzen](video/gerippten-halter-video.mp4) (Computeranimation, 18 Sekunden). Der offene Riemen ist dort länger dargestellt, als er sein soll.

> **Bitte noch nicht drucken und nicht anbauen.** Die Auflage ist nur für ein rundes Gabelbein mit 28 mm gebaut. Miss dein Gabelbein an beiden Ösen in Breite und Tiefe. Ist es oval, flach oder konisch, muss zuerst die Mulde im CAD angepasst werden. Ohne schriftliche Freigabe des Gabelherstellers für die Last je Öse auch leer nicht anbauen.

> **Ungetesteter Prototyp.** Der Halter wurde noch nicht gebaut oder gefahren, die Festigkeit ist nur berechnet. Löst sich ein Halter oder ein Glas, kann es ins Vorderrad geraten und einen Sturz verursachen. Lass Entwurf und Montage vor der ersten Fahrt von einer fachkundigen Person ansehen. Nutzung auf eigene Gefahr.

> **Ältere Dateien nicht mehr verwenden.** Die ersten Fassungen mit Klettband und Metallschellen sind ersetzt: Ein offenes Klettband konnte bis ins Rad reichen.

## Varianten

| Variante | Transportiert | Anbau |
|---|---|---|
| **Gerippten-Halter** (diese Seite) | 2 leere Gläser | je eins links und rechts |
| [Flasche und Gläser geteilt](flasche-glaeser-geteilt/README.md) | 1,0-l-Flasche und 2 leere Gläser | Flasche links, Gläser rechts |
| [Flasche und Gläser an einem Gabelbein](flasche-und-glaeser/README.md) | 1,0-l-Flasche und 2 leere Gläser | alles an einem Gabelbein, wenig Platz für den Schuh |

Alle drei sind ungetestete Entwürfe. Der Rest dieser Seite beschreibt den Gerippten-Halter.

## Vorher messen und klären

| Maß | Der Entwurf rechnet mit |
|---|---|
| Glas | oben 80 mm, unten 55 mm, 134 mm hoch |
| Gabelbein an beiden Ösen, Breite und Tiefe | rund, 28 mm |
| Gewindeösen je Gabelbein | 2 x M5, Abstand 64 mm, außen |
| Überstand der Ösen | höchstens 1 mm |
| Freie Gewindetiefe | mindestens 10 mm |
| Reifenmitte bis Außenseite des Gabelbeins, auf Höhe beider Ösen | 76 mm (geschätzt), nicht unter 60 mm |
| Radachse bis untere Öse, senkrecht | 242 mm (geschätzt), nicht unter 200 mm |
| Untere Öse bis Oberkante des Reifens, senkrecht | messen, bevor die Riemen zugeschnitten werden |
| Reifenbreite | bis 40 mm |

- **Bremsleitung:** Sie darf unter Schiene, Gummi und Riemen nicht eingeklemmt oder geknickt sein. Läuft sie dort, wo der Halter sitzt, nicht anbauen.
- **Carbongabel:** Keine Schelle und kein Band um das Gabelbein legen.

### Frage an den Gabelhersteller

Frag nach der erlaubten Last je Öse und dem Drehmoment. Diese Werte wirken gleichzeitig auf eine Öse. Sie sind geschätzt, die Vorspannung der Schraube kommt dazu. Ob die Ösen das halten, ist nicht bekannt.

| Fall | Zug | Quer | Moment am Gabelbein |
|---|---|---|---|
| Bremsung 5 g, untere Öse | 40 N | 50 N | 0,8 Nm |
| Schlagloch 10 g, obere Öse | 27 N | 23 N | 0,2 Nm |
| Seitlicher Stoß 60 N, untere Öse | 100 N | 95 N | 1,6 Nm |

## Druckdateien

| Drucker | Datei | Inhalt |
|---|---|---|
| Bambu Lab A1 mini | [gerippten-halter_bambu-a1-mini.3mf](druck/gerippten-halter_bambu-a1-mini.3mf) | ein Halter, zweimal drucken |
| Bambu Lab P1P, P1S, P2S | [gerippten-halter_bambu-p1-p2s.3mf](druck/gerippten-halter_bambu-p1-p2s.3mf) | beide Halter |
| Creality Ender 3 | [gerippten-halter_ender-3.3mf](druck/gerippten-halter_ender-3.3mf) | ein Halter, zweimal drucken |
| Andere Drucker | [gerippten-halter_einzeln.stl](druck/gerippten-halter_einzeln.stl) | ein Halter, zweimal drucken |

Links und rechts sind das gleiche Teil. Ein Halter misst 104 x 108 x 110 mm.

Die 3MF-Dateien enthalten kein Druckerprofil und keinen G-Code: Drucker und PETG-Profil im Slicer auswählen und selbst slicen. Bisher ist noch keine der Dateien gedruckt worden.

### Einstellungen

- Material: PETG. PLA wird in der Sonne weich.
- 5 Wände, 40 % Füllung, 0,2 mm Schichthöhe
- Aufrecht drucken, Boden aufs Druckbett, ohne Stützen
- Verbrauch: etwa 404 g für beide Halter

Manche Slicer übernehmen die Einstellungen aus der 3MF nicht. Dann die Werte von Hand setzen, sonst stimmt die Festigkeitsrechnung nicht.

## Material für zwei Halter

- 4 Schrauben M5x20 mit trockener Nylon-Klemmbeschichtung, 4 große Scheiben M5 (15 mm außen). Länge erst nach dem Messen der Gewindetiefe kaufen
- 4 Edelstahlhülsen, 8 mm außen, 5,3 mm innen, 10 mm lang
- 2 x ORTLIEB Spanngurt mit Metallklemmschnalle und Hebel, Nylon, 20 mm breit, 50 cm lang (1 Paar)
- 6 Dreistegschieber aus Metall, 20 mm. Außen breiter als die Öffnung der Schnalle, damit sie als Endstopper halten
- 2 Stücke Fahrradschlauch (28 Zoll, schmal), je 11 cm, als Randschoner
- Feste EPDM-Gummileiste 1,5 mm (etwa 60 Shore A), 5 mm breit: 4 x 103 mm
- Moosgummi EPDM 2 mm, selbstklebend: 2 Streifen 17 x 103 mm für die Schienen, dazu Boden- und Randpolster
- Kofferwaage für die Zugprobe

Riemen je Glas, gemessen ab Schnalle: 7 cm mit Schnalle und 29 cm. Schnittkanten verschmelzen. Nicht länger lassen.

## Montage

1. An beide Flanken der Mulde je eine feste Gummileiste (1,5 mm) kleben, sie trägt beim Bremsen. Dazwischen einen Streifen Moosgummi (2 mm), Löcher an den Ösen frei lassen. Es darf nirgends Kunststoff oder Metall auf dem Gabelbein liegen.
2. Hülsen von der Gabelseite einschieben. Steht eine Öse vor, die Hülse um dieses Maß kürzen, höchstens 1 mm. Beide Hülsen müssen fest auf den Ösen stehen.
3. Halter außen ans Gabelbein setzen. Beide Gummileisten müssen auf ganzer Länge anliegen, nichts darf kippeln.
4. Schrauben mit Scheiben eindrehen, die untere durch die mittlere Raute. Abwechselnd anziehen, nur mit dem Drehmoment, das der Gabelhersteller nennt. Kein flüssiges Sicherungsmittel verwenden, es kann den Kunststoff angreifen.
5. Boden- und Randpolster einkleben. Das Glas soll satt sitzen, aber nicht klemmen.
6. Kurzes Stück mit Schnalle an die vordere oder hintere Lasche, langes Stück an die Gegenseite. Beide doppelt durch einen Dreistegschieber zurückfädeln, 3 cm Ende überstehen lassen. Schlauchstück als Randschoner aufschieben, Riemen durch die offene Schnalle ziehen und dahinter einen Dreistegschieber als Endstopper einfädeln, höchstens 1,5 cm hinter der Schnalle.
7. Glas einsetzen, Riemen mittig darüber, Hebel schließen. Die Schnalle bleibt außen unter dem Rand: Kein Metall darf das Glas berühren.
8. **Zugprobe:** Jede Schnalle schließen und mit einer Kofferwaage etwa 10 kg an jedem Riemen ziehen. Nichts darf rutschen, reißen oder weiß werden.
9. **Riemenprobe am Rad:** Im Stand jeden Riemen einzeln öffnen und so weit wie möglich zum Rad ziehen, Rad drehen, Lenker einschlagen. Kante und Schnalle müssen mindestens 10 mm von Reifen und Speichen wegbleiben. Sonst nicht fahren und den Endstopper näher an die Schnalle setzen.
10. **Bremsprobe:** Bei vollem Lenkereinschlag nach beiden Seiten bremsen. Hebelweg und Wirkung müssen wie vorher sein.

![Einzelner Halter](bilder/halter-einzeln.png)

## Vor jeder Fahrt

- **Nie mit offenem Riemen fahren.** Alle Hebel zu, alle Endstopper vorhanden. Ohne Endstopper kann ein offener Riemen bis zum Rad reichen und es blockieren.
- Jeder Halter ragt etwa 19 cm von der Radmitte nach außen. Vorsicht an Engstellen.
- Schrauben, Riemen und Druckteile auf Lockerung und Risse prüfen, auch das Gabelbein rund um die Ösen. Bei jedem Riss nicht weiterfahren.
- Lenker voll einschlagen: Nichts darf Reifen, Bremse, Rahmen oder Schuhe berühren.
- Gläser nur leer transportieren. Trinkrand vor dem Trinken auf Splitter und Risse ansehen und abspülen.

## Festigkeit

Berechnet, nicht gemessen. Ziel war jeweils Faktor 3:

| Fall | Faktor |
|---|---|
| Schlagloch | 6,3 |
| Seitlicher Stoß 60 N | 4,5 |
| Zug am Riemen 10 kg | 4,7 |

Nicht geprüft: Schrauben, Ösen, Gabel, Riemen und Schnallen, Dauerrütteln, Hitze und Sturz. Die Tests rechnen mit starren Auflagen.

## CAD-Dateien

- [gerippten-halter.step](cad/gerippten-halter.step): der Halter zum Ändern
- [baugruppe-mit-gabel-und-glas.step](cad/baugruppe-mit-gabel-und-glas.step): Halter mit Gabel, Glas, Riemen und Schrauben

Entworfen mit Hilfe von Claude (KI).

## Lizenz

[MIT](LICENSE)
