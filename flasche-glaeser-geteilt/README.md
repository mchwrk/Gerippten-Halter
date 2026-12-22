# Geteilt: Flasche links, zwei Gerippte rechts

Eine 1,0-l-Apfelweinflasche am linken Gabelbein, zwei leere Gerippte in einem mittig befestigten Doppelkorb am rechten. Das verteilt das Gewicht und lässt mehr Platz für Fuß und Rahmen als [alles an einem Gabelbein](../flasche-und-glaeser/README.md).

[Zurück zur Übersicht](../README.md)

![Flasche links, zwei Gläser rechts](bilder/flasche-glaeser-geteilt.png)

> **Bitte noch nicht drucken und nicht anbauen.** Die Auflage ist nur für ein rundes Gabelbein mit 28 mm gebaut. Miss dein Gabelbein an beiden Ösen in Breite und Tiefe. Ist es oval, flach oder konisch, muss zuerst die Mulde im CAD angepasst werden. Ohne schriftliche Freigabe des Gabelherstellers für die Last je Öse auch leer nicht anbauen.

> **Ungetesteter Prototyp.** Der Halter wurde noch nicht gebaut oder gefahren, die Festigkeit ist nur berechnet. Voll hängen links rund 2,3 kg, rechts rund 1 kg. Löst sich etwas, kann es ins Vorderrad geraten und einen Sturz verursachen, dazu kommen Glasscherben. Lass Entwurf und Montage vor der ersten Fahrt von einer fachkundigen Person ansehen. Nutzung auf eigene Gefahr.

> **Lenkeinschlag:** Flaschenkorb und Doppelkorb können bei weitem Einschlag ans Unterrohr stoßen, der Flaschenkorb nach grober Schätzung ab etwa 55 bis 60°, der Doppelkorb eventuell schon ab 45°. Prüfe das zuerst mit einer Attrappe.

## Vorher messen und klären

| Maß | Der Entwurf rechnet mit |
|---|---|
| Flasche | 1,0 l Mehrweg, 86 mm breit, 318 mm hoch |
| Flaschenverschluss | 32 mm breit (geschätzt, ebenso die Form der Schulter) |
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

**Attrappe aus Karton, vor dem Drucken:** links 14 cm breit (je 7 cm vor und hinter dem Gabelbein), 13 cm nach außen, 35 cm hoch. Rechts je 11 cm nach vorn und nach hinten, 12 cm nach außen, 15 cm hoch. Lenker voll einschlagen und Pedale drehen: Rahmen, Bremse, Schuh und Knie dürfen sie nicht berühren.

### Frage an den Gabelhersteller

Frag nach der erlaubten Last je Öse und dem Drehmoment. Diese Werte wirken gleichzeitig auf eine Öse. Sie sind geschätzt, die Vorspannung der Schraube kommt dazu. Ob die Ösen das halten, ist nicht bekannt.

| Fall | Zug | Quer | Moment am Gabelbein |
|---|---|---|---|
| Flasche: Bremsung 5 g, untere Öse | 290 N | 295 N | 4,3 Nm |
| Flasche: Schlagloch 10 g, obere Öse | 95 N | 95 N | 0,9 Nm |
| Gläser: Bremsung 5 g, untere Öse | 55 N | 80 N | 1,1 Nm |
| Gläser: Rempler 60 N vorn, untere Öse | 75 N | 75 N | 1,1 Nm |

## Druckdateien

| Drucker | Dateien |
|---|---|
| Bambu Lab A1 mini | [Platte 1](druck/flasche-glaeser-geteilt_bambu-a1-mini_platte-1.3mf), [Platte 2](druck/flasche-glaeser-geteilt_bambu-a1-mini_platte-2.3mf) |
| Bambu Lab P1P, P1S, P2S | [alle Teile](druck/flasche-glaeser-geteilt_bambu-p1-p2s.3mf) |
| Creality Ender 3 | [Platte 1](druck/flasche-glaeser-geteilt_ender-3_platte-1.3mf), [Platte 2](druck/flasche-glaeser-geteilt_ender-3_platte-2.3mf) |
| Andere Drucker | [Flaschenkorb](druck/flaschenkorb.stl), [Doppelkorb](druck/doppelkorb-glaeser.stl), [Kappe](druck/kappe.stl) |

Die 3MF-Dateien enthalten kein Druckerprofil und keinen G-Code: Drucker und PETG-Profil im Slicer auswählen und selbst slicen. Bisher ist noch keine der Dateien gedruckt worden.

### Einstellungen

- Flaschenkorb: PETG, 10 Wände, 70 % Füllung
- Doppelkorb: PETG, 6 Wände, 60 % Füllung. Er ist 198 mm lang und passt auf den A1 mini nur um 45° gedreht, so liegt er in den Dateien
- Kappe: PETG, 5 Wände, 40 % Füllung
- Verbrauch: rund 830 g
- 0,2 mm Schichthöhe. PLA wird in der Sonne weich, deshalb PETG.
- Körbe mit dem Boden aufs Druckbett, Kappe auf den Kopf, alles ohne Stützen

Manche Slicer übernehmen die Einstellungen aus der 3MF nicht. Dann die Werte von Hand setzen, sonst stimmt die Festigkeitsrechnung nicht.

## Material

- 4 Schrauben M5x20 mit trockener Nylon-Klemmbeschichtung, 4 große Scheiben M5 (15 mm außen)
- 4 Edelstahlhülsen, 8 mm außen, 5,3 mm innen, 10 mm lang
- 2 x ORTLIEB Spanngurt mit Metallklemmschnalle und Hebel, Nylon, 20 mm breit, 100 cm lang (1 Paar), und 3 x 50 cm (2 Paare)
- 15 Dreistegschieber aus Metall, 20 mm. Außen breiter als die Öffnung der Schnalle, damit sie als Endstopper halten
- 2 Stücke Fahrradschlauch (28 Zoll, schmal), je 11 cm, als Randschoner
- Feste EPDM-Gummileiste 1,5 mm (etwa 60 Shore A), 5 mm breit: 2 x 157 mm und 2 x 110 mm
- Moosgummi EPDM 2 mm, selbstklebend: Streifen 17 x 157 mm und 17 x 110 mm für die Schienen, dazu Boden- und Randpolster
- Kofferwaage für die Zugprobe

Riemen zuschneiden, gemessen ab Schnalle: Flasche 3 x 12,5 cm mit Schnalle, dazu ein Mittelstück von 58 cm und ein äußeres Stück von 36 cm aus den Resten der 100-cm-Riemen. Je Glas 7 cm mit Schnalle und 36 cm. Schnittkanten verschmelzen. Nicht länger lassen.

## Montage

1. An beide Flanken der Mulde je eine feste Gummileiste (1,5 mm) kleben, sie trägt beim Bremsen. Dazwischen einen Streifen Moosgummi (2 mm), Löcher an den Ösen frei lassen. Es darf nirgends Kunststoff oder Metall auf dem Gabelbein liegen.
2. Hülsen von der Gabelseite einschieben. Steht eine Öse vor, die Hülse um dieses Maß kürzen, höchstens 1 mm. Beide Hülsen müssen fest auf den Ösen stehen.
3. Flaschenkorb links, Doppelkorb rechts außen ansetzen, ein Glas sitzt vor und eines hinter dem Gabelbein. Beide Gummileisten müssen auf ganzer Länge anliegen, nichts darf kippeln.
4. Schrauben mit Scheiben eindrehen, die untere durch die mittlere Raute. Abwechselnd anziehen, nur mit dem Drehmoment, das der Gabelhersteller nennt. Kein flüssiges Sicherungsmittel verwenden, es kann den Kunststoff angreifen.
5. Moosgummi einkleben, Bodenlöcher frei lassen.
6. Kappe: Mittelstück ungeschnitten durch den geschlossenen Tunnel ziehen und mittig ausrichten, auf jeder Seite einen Dreistegschieber bis dicht an die Kappe schieben. Äußeres Stück um den festen Steg legen und doppelt durch einen eigenen Dreistegschieber zurückfädeln. Keine Löcher in die Riemen machen.
7. Kurze Stücke mit Schnalle an die drei Laschen des Flaschenkorbs, doppelt durch je einen Dreistegschieber, 3 cm Ende überstehen lassen. Die Hebel zeigen nach außen.
8. Flasche fest verschließen, einstellen, Kappe aufsetzen. Jeden Riemen durch die offene Schnalle ziehen und 4 cm dahinter einen Endstopper einfädeln. Immer alle drei Hebel schließen.
9. Kurzes Stück mit Schnalle an die vordere oder hintere Lasche, langes Stück an die Gegenseite. Beide doppelt durch einen Dreistegschieber zurückfädeln, 3 cm Ende überstehen lassen. Schlauchstück als Randschoner aufschieben, Riemen durch die offene Schnalle ziehen und dahinter einen Dreistegschieber als Endstopper einfädeln, höchstens 1,5 cm hinter der Schnalle. Beim Doppelkorb das lange Stück erst nach dem Anschrauben in der Brücke zwischen den Körben befestigen, jedes Glas an seinem eigenen Steg.
10. Glas einsetzen, Riemen mittig darüber, Hebel schließen. Die Schnalle bleibt außen unter dem Rand: Kein Metall darf das Glas berühren.
11. **Zugprobe:** Jede Schnalle schließen und mit einer Kofferwaage etwa 10 kg an jedem Riemen ziehen. Nichts darf rutschen, reißen oder weiß werden.
12. **Riemenprobe am Rad:** Im Stand jeden Riemen einzeln öffnen und so weit wie möglich zum Rad ziehen, Rad drehen, Lenker einschlagen. Kante und Schnalle müssen mindestens 10 mm von Reifen und Speichen wegbleiben. Sonst nicht fahren und den Endstopper näher an die Schnalle setzen.
13. **Bremsprobe:** Bei vollem Lenkereinschlag nach beiden Seiten bremsen. Hebelweg und Wirkung müssen wie vorher sein.
14. Kräftig rütteln. Erste Runde langsam und abseits der Straße, zuerst ganz leer, dann mit leerer Flasche.

## Vor jeder Fahrt

- **Nie mit offenem Riemen fahren.** Alle Hebel zu, alle Endstopper vorhanden. Ohne Endstopper kann ein offener Riemen bis zum Rad reichen und es blockieren.
- Ohne Flasche die Endstopper lösen und die Kappe mit ihren Riemen abnehmen. Vor der nächsten Fahrt mit Flasche wieder einsetzen.
- Der Halter ragt links etwa 20 cm und rechts etwa 19 cm von der Radmitte nach außen. Links ist es schwerer, das zieht am Lenker.
- Schrauben, Riemen und Druckteile auf Lockerung und Risse prüfen, auch das Gabelbein rund um die Ösen. Bei jedem Riss nicht weiterfahren.
- Lenker voll einschlagen: Nichts darf Reifen, Bremse, Rahmen oder Schuhe berühren.
- Gläser nur leer transportieren. Trinkrand vor dem Trinken auf Splitter und Risse ansehen und abspülen.

## Festigkeit

Berechnet, nicht gemessen. Ziel war jeweils Faktor 3:

| Fall | Faktor |
|---|---|
| Flasche: Schlagloch 10 g | 5,6 |
| Flasche: Bremsung 5 g | 3,6 |
| Flaschenkorb: Rempler 60 N | 3,7 |
| Flasche: Zug an den Riemen, je 10 kg | 3,05 |
| Kappe | 13,1 |
| Gläser: Schlagloch 10 g | 6,9 |
| Gläser: Rempler 60 N außen | 3,6 |
| Gläser: Rempler 60 N vorn | 4,8 |
| Gläser: Zug am Riemen 10 kg | 4,1 |

Nicht geprüft: Schrauben, Ösen, Gabel, Riemen und Schnallen, Dauerrütteln, Hitze und Sturz. Die Tests rechnen mit starren Auflagen.

Haften die Druckschichten schlecht, hat der Flaschenkorb bei der Zugprobe mit 10 kg je Riemen rechnerisch keine Reserve mehr. Die Zugprobe ist deshalb Pflicht.

## CAD-Datei

[flasche-glaeser-geteilt_baugruppe.step](cad/flasche-glaeser-geteilt_baugruppe.step): alle Teile mit Gabel, Flasche und Gläsern

Entworfen mit Hilfe von Claude (KI).

## Lizenz

[MIT](../LICENSE)
