# Fyndling TEI

Mittelalterliche Kochrezepte in TEI-P5, aus dem Bestand von
[fyndling.de](https://fyndling.de/rezepte/): historische Transkription, moderne
Übersetzung, Anmerkungen zu Lesarten und erschlossene Zutaten mit
Wikidata-Bezug.

**13301 Rezepte** aus **112 Rezeptsammlungen**, dazu
112 Dateien auf Sammlungsebene mit den Quellenangaben.

Die Sammlungen sind überwiegend handschriftlich überliefert; einige der
späteren sind Drucke. „Buch" wäre für die Handschriften falsch: gedruckt
wurde erst ab 1485 (Küchenmeisterei), alles Ältere sind Lagen aus Papier
oder Pergament. Wir sagen deshalb Sammlung, wo es um den Text geht, und
Handschrift oder Druck, wo der Gegenstand gemeint ist. Dank an Helmut W.
Klug für die Präzisierung.

Die Sammlungen sind unterschiedlich weit erschlossen - von einzelnen Rezepten
bis zum vollständigen Bestand. Die Tabelle unten nennt pro Sammlung, wie viele
es sind.

## Aufbau

```
tei/<rezept-id>.xml        ein Rezept
tei/books/<quelle>.xml     Sammlungsebene: Handschrift bzw. Druck, Edition, Lizenz
index.json                 maschinenlesbares Verzeichnis
offene-lesarten.json       alle ungeklärten Wörter und Lesungen, mit Blatt und Alternativen
```

Jede Datei trägt im `teiHeader` die Herkunft ihrer Transkription, die
Sprache des Originals und - wo vorhanden - den Bezug zum CoReMA-Korpus
(`<idno type="corema-sigle">`, `corema-object`, `corema-recipe`).

## Zutaten mit Normdaten

```xml
<ingredient en="pellitory" commodity="wikidata:Q828427" orig="perchtram">Bertram</ingredient>
```

Wo die Lesart nicht entschieden ist, stehen mehrere Kandidaten und
`cert="low"` - das ist eine Kandidatenliste, keine Identifikation:

```xml
<ingredient en="fat, unspecified" orig="vaists"
            commodity="wikidata:Q2789594 wikidata:Q1423543 wikidata:Q427457"
            cert="low">Schmalz</ingredient>
```

## Bücher

| Sammlung | Datierung | Rezepte | CoReMA |
|---|---|---:|---|
| Kunstbuch von mancherley Essen | 1598 | 2636 |  |
| Ein new Kochbuch | 1581 | 2028 |  |
| Kochbuch aus Schwaben, 1565 (Heidelberg, Cpg 555) | 1565 | 795 |  |
| Churer Kochbuch (Staatsarchiv Graubünden, NH.2) | 1559 (Grundstock; Nachträge bis ins späte 17. Jh.) | 523 |  |
| Ein köstlich new Kochbuch | 1598 (2. Auflage, zuerst 1597) | 483 |  |
| Kochbuch, Nürnberg (?), um 1550 (Heidelberg, Cpg 293) | um 1550 | 372 |  |
| Dresdner Kochbuch (Hs. Mscr.Dresd.B.204) | 16. Jh., wohl gegen Ende | 329 |  |
| Das Kochbuch des Balthasar Staindl | 1545 (zuerst 1544) | 294 |  |
| Ménagier de Paris | 1392-1394 (Handschrift 1. Hälfte 15. Jh.) | 289 |  |
| Kochbuch des Meisters Hans | 1460 | 289 | [BS1](https://gams.uni-graz.at/o:corema.bs1) |
| Wien, Österr. Nationalbibl., Cod. 2897 | 1. Hälfte 15. Jh. (Teil I) | 269 | [W1](https://gams.uni-graz.at/o:corema.w1) |
| Berlin, Staatsbibliothek zu Berlin – Preußischer Kulturbesitz –, Handschriftenabteilung; Ms. germ. qu. 1187 | um 1440-1450 (nach 1438) | 269 | [B4](https://gams.uni-graz.at/o:corema.b4) |
| Mondseer Kochbuch | 2. Hälfte 15. Jh. | 268 | [Gr1](https://gams.uni-graz.at/o:corema.gr1) |
| Das Kochbuch der Philippine Welser | um 1545 (Nachträge bis um 1580) | 242 |  |
| Libro de Arte Coquinaria | zwischen 1460 und 1480 (Handschrift) | 225 |  |
| Das Kochbuch der Sabina Welserin | 1553 | 206 |  |
| The Forme of Cury | um 1390 (Handschrift 1420er Jahre) | 192 |  |
| Kölner Küchenmeisterei | 2. Hälfte 15. Jh. oder 16. Jh. (umstritten) | 182 | [K1](https://gams.uni-graz.at/o:corema.k1) |
| Erlanger Kochbuch (MS.B 37) | 15. Jh. | 178 | [Er2](https://gams.uni-graz.at/o:corema.er2) |
| Solothurner Küchenmeisterei | frühestens um 1487 | 152 | [So1](https://gams.uni-graz.at/o:corema.so1) |
| Rasch: Weinbuch | 1580 oder kurz danach | 147 |  |
| Das Kochbuch der Maria Stenglerin | 1554 (Besitzvermerk; Neudruck 1886) | 145 |  |
| Böhmisches Kochbuch - Kuchařství o rozličných krměch | 1535 | 144 |  |
| Rezeptbuch der Sarah Longe | wohl um 1640-1700, Nachträge 18. Jh. | 141 |  |
| Meißnisches Küchenbuch (München, Cgm 4128, 1571) | um 1571 (Vermerk im Band) | 134 |  |
| Wolfenbüttel, Herzog-August-Bibliothek, Cod. Guelf. 42.3-5. Aug. 4° | 16. Jh. (Teil 1 datiert 1543) | 116 | [Wo10](https://gams.uni-graz.at/o:corema.wo10) |
| Koch und Kellermeisterei | 1566 (Seitenbilder: Ausgabe 1571) | 110 |  |
| Das geöffnete Kabinett des Sir Kenelm Digby | 1669 | 105 |  |
| Reichenauer Kochbuch | um 1470 | 104 | [Ka1](https://gams.uni-graz.at/o:corema.ka1) |
| Regensburger Kochbuch (Cgm 5919) | um 1500-1510 | 104 | [M9](https://gams.uni-graz.at/o:corema.m9) |
| Heidelberger Kochbuch (Cod. Pal. germ. 551) | 1450-1455 (Rezeptteil) | 103 | [H2](https://gams.uni-graz.at/o:corema.h2) |
| Das Buch von guter Speise | um 1345-1354 | 101 | [M11](https://gams.uni-graz.at/o:corema.m11) |
| Münchner Kochbuchhandschriften (Cgm 384) | 2. Hälfte 15. Jh. | 83 | [M2](https://gams.uni-graz.at/o:corema.m2) |
| Elsässisches Hausbuch (Cod. Guelf. 16.17 Aug. 4°) | um 1415 oder wenig später | 80 | [Wo2](https://gams.uni-graz.at/o:corema.wo2) |
| Rheinfränkisches Kochbuch | um 1445 | 76 | [B1](https://gams.uni-graz.at/o:corema.b1) |
| Registrum Coquine | 1431-1435 (Handschrift um 1450) | 70 |  |
| Salzburger Kochbuch (M I 128) | 1. Drittel 15. Jh. (Papier um 1419) | 67 | [Sb2](https://gams.uni-graz.at/o:corema.sb2) |
| Salzburger Speisenlehre nach Anthimus (St. Peter, Cod. a VI 10) | 1. Hälfte 15. Jh. | 64 | [Sb3](https://gams.uni-graz.at/o:corema.sb3) |
| Von guten und edlen Speisen (Wel ende edelike spijse) | 2. Hälfte 15. Jh. | 60 |  |
| Haus- und Arzneibuch (Ka2) | um 1445-1470 | 56 | [Ka2](https://gams.uni-graz.at/o:corema.ka2) |
| Klosterkochbuch Rott am Inn (Clm 15632) | 2. Hälfte 15. Jh., vermutlich ab um 1490 | 55 | [M10](https://gams.uni-graz.at/o:corema.m10) |
| Heilsbronner Kochrezepte (MS 457) | 1439-1443 | 54 | [Er1](https://gams.uni-graz.at/o:corema.er1) |
| Tegernseer Speisenbuch | Ende 15./Anfang 16. Jh. (Kalender 1534) | 51 | [M13](https://gams.uni-graz.at/o:corema.m13) |
| Ryff: Confect oder Latwergen büchlin | 1562 (zuerst 1540) | 50 |  |
| Le Viandier de Taillevent | um 1495-1496 (Druck; Urfassung um 1300) | 49 |  |
| Cogan: Der Hafen der Gesundheit | 1584 | 45 |  |
| Clutius: Von den Bienen (Buch 3: Vom Honig) | 1597 | 44 |  |
| Brixner Kochrezepte (Cod. I 5) | um 1430/40 oder Mitte 15. Jh. | 43 | [Br1](https://gams.uni-graz.at/o:corema.br1) |
| Syreniusz: Kräuterbuch (Speisen und Getränke) | 1613 | 42 |  |
| Anonimo Toscano - Libro della cocina | Ende 14. oder Anfang 15. Jh. | 40 |  |
| Königsberger Kochbuch | Mitte bis Ende 15. Jh. | 34 | [B6](https://gams.uni-graz.at/o:corema.b6) |
| Worlidge: Britischer Weingarten (Getränke) | 1676 | 33 |  |
| Günterstaler Notizenbuch | 1464-1487 (Jahre in den Einträgen) | 30 | [Ka3](https://gams.uni-graz.at/o:corema.ka3) |
| Weinbuch im Codex Donaueschingen | ab um 1430 (Wasserzeichen 1429-1431) | 28 |  |
| Alemannisches Büchlein von guter Speise (N1) | 1492-1494 | 26 | [N1](https://gams.uni-graz.at/o:corema.n1) |
| Kogebog (Harpestreng-Handschrift NKS 66) | um 1300 | 25 |  |
| Kochbuch Meister Eberhards | 4. Viertel 15. Jh. (Werk wohl vor 1450) | 23 | [A1](https://gams.uni-graz.at/o:corema.a1) |
| Münchner Kochbuchhandschriften (Cgm 725) | 4. Viertel 15. Jh. | 22 | [M5](https://gams.uni-graz.at/o:corema.m5) |
| Royer: Gartengewächse in der Küche | 1648 | 20 |  |
| Butler: Die weibliche Monarchie (Met, Honig, Wachs) | 1623 (zuerst 1609) | 18 |  |
| Woolley: Das königliche Kabinett (Getränke) | 1670 | 17 |  |
| Sala: Saccharologia (Zucker- und Honigtränke) | 1637 | 16 |  |
| Nürnberg, Germanisches Nationalmuseum, Hs 3227a | um 1389 oder Anfang 15. Jh. (umstritten) | 15 | [N2](https://gams.uni-graz.at/o:corema.n2) |
| Mleczko-Konvolut: Met, Branntwein und Bier (Litauen) | 1630er Jahre (Band 1616-1640) | 14 |  |
| Plat: Delightes for Ladies (Destillierkünste, Bier und Wein) | 1602 (zuerst wohl um 1600) | 14 |  |
| Wellcome MS.550: medizinische Sammelhandschrift, Abschnitt „de potibus“ (Getränke) | frühes 15. Jh. | 14 |  |
| Mittelniederdeutsche Kräuterbier-Rezepte (Crecelius) | 15. Jh. | 13 |  |
| Olaus Magnus: Geschichte der Völker des Nordens (Buch XIII: Nahrung) | 1555 | 13 |  |
| Salzburg, Cod. M III 3 („Speyerer Kompendium“): Lautertränke und Bierbrauen | um 1460 | 13 |  |
| Serres: Schauplatz des Ackerbaus (Getränke) | 1605 (3. Ausgabe, zuerst 1600) | 13 |  |
| Michaelbeurer Kochbuch (Man. cart. 81) | 2. Drittel 15. Jh. (Band: 1444, 1451) | 12 | [Mi1](https://gams.uni-graz.at/o:corema.mi1) |
| Der Curiose Keller-Meister (Met) | 1705 | 11 |  |
| Domostroi: Hausordnung (Met, Kwas, Bier) | Handschrift 17. Jh. (Werk 16. Jh.) | 10 |  |
| Moufet: Insectorum theatrum (Honigtränke und Honigweine) | 1634 | 10 |  |
| Plat: Das Schmuckhaus der Kunst und Natur (Getränke und Kellerpraxis) | 1594 | 9 |  |
| Schwedischer Met und Reisenotizen um 1500 (Aschaneus-Handschrift) | Ende 15. oder Anfang 16. Jh. | 9 |  |
| Kochrezepte im Hildesheimer Arzneibuch (Dombibliothek, Hs. 750) | 3. Drittel 15. Jh. | 9 | [Hi1](https://gams.uni-graz.at/o:corema.hi1) |
| W. M.: Der vollkommene Koch (Getränke und Possets) | 1658 (zuerst 1655) | 8 |  |
| Salzburger Arztbuch (M I 89) | Ende 14./Anfang 15. Jh. | 7 | [Sb1](https://gams.uni-graz.at/o:corema.sb1) |
| Elsholtz: Diaeteticon (Met) | 1682 | 7 |  |
| Wellcome MS.144: Rezeptbuch (sechs Metrezepte) | um 1650 bis 1731 | 6 |  |
| Arzneibuch des Johannes Offenbach (Berlin, Ms. germ. oct. 477), Kochrezepte | 1424-1427 | 6 | [B5](https://gams.uni-graz.at/o:corema.b5) |
| Glauber: Reicher Schatz- und Sammelkasten, Zweite Centuria (Gefrierkonzentration) | 1660 | 6 |  |
| Kochbuch der L. (Leticia?) Cromwell (Met) | um 1650-1675 | 5 |  |
| Hohberg: Georgica Curiosa (Vom Met-Sieden) | 1682 | 5 |  |
| Wirsung: Arzneibuch (Met und Honiggetränke) | 1568 | 5 |  |
| Zincke: Allgemeines Oeconomisches Lexicon (Met) | 1731 | 4 |  |
| Du Chesne: Pharmacopoea dogmaticorum restituta (Hydromel) | 1607 | 4 |  |
| Arzneibuch Wellcome MS.MSL.136 (Met und Honiggetränke) | Mitte 15. Jh. | 4 |  |
| Münchner Kochbuchhandschriften (Cgm 349) | undatierter Nachtrag (Handschrift 2. Hälfte 15. Jh.) | 4 | [M1](https://gams.uni-graz.at/o:corema.m1) |
| Wellcome MS.4054: Receipt book (Met, Metheglin, Braggot) | um 1690-1710 | 4 |  |
| Münchner Kochbuchhandschriften (Cgm 811) | 2. Viertel 15. Jh. | 4 | [M7](https://gams.uni-graz.at/o:corema.m7) |
| Bourgeois: Sammlung von Geheimnissen (Hydromel) | 1653 (zuerst 1635) | 3 |  |
| Hartlib: Das reformierte Gemeinwesen der Bienen (Met) | 1655 | 3 |  |
| Hausbuch aus Dietramszell (Cgm 467) | 1477 (Nachträge bis 1650) | 3 | [M4](https://gams.uni-graz.at/o:corema.m4) |
| München, Bayerische Staatsbibliothek, Cgm 4206 | Mitte 15. Jh. (Papier 1450-1455) | 3 | [M8](https://gams.uni-graz.at/o:corema.m8) |
| Tryon: Neue Braukunst (Bier und Fruchtweine) | 1691 (2. Auflage, zuerst 1690) | 3 |  |
| Wellcome MS.4683: Rezeptbuch der Frances Springatt (drei Metrezepte) | begonnen 1686, Nachträge bis 1824 | 3 |  |
| Wellcome MS.8903: Rezeptbuch der Grace Carteret, Countess Granville (drei Honiggetränke) | um 1662 begonnen, Nachträge bis Mitte 18. Jh. | 3 |  |
| Olearius: Newe Orientalische Reise (Moskauer Met, Kaviar und Katerspeise) | 1647 | 3 |  |
| Penot: Tractatus varii (Hydromel) | 1594 | 3 |  |
| Savary: Handelslexikon (Met) | 1742 (Genf; zuerst Paris 1723) | 3 |  |
| Concordie pharmacopolarum Barcinonensium (Honigwasser nach Pseudo-Mesue) | 1535 (zuerst 1511) | 2 |  |
| Englischer Sammelband mit dem Tractatus de Magnete (Met und Kräutermet) | 14. Jh. | 2 |  |
| Sterzinger Miszellaneen-Handschrift | 1. Viertel 15. Jh. (Papier 1418-1420) | 2 | [Ste1](https://gams.uni-graz.at/o:corema.ste1) |
| Hermann: Der livländische Landmann (Met) | 1695 (2. Auflage, zuerst 1662) | 2 |  |
| Rezeptbuch der Familie Granville (Met) | um 1665-1750 | 2 |  |
| Haus- und Arzneibuch im Codex Donaueschingen 792 | um 1450-1452 | 2 |  |
| Rezeptbuch der Lady Grace Castleton (Met) | um 1650-1700 (Met vielleicht vor 1667) | 2 |  |
| Weigel: Die Haupt-Stände (Met der Lebküchner) | 1698 | 1 |  |
| Catchmay: Arzneibuch (Kräuter-Metheglin) | um 1625 | 1 |  |
| Rezeptbuch der Mary Baumfylde (Met) | begonnen 1626, Nachträge bis 1758 | 1 |  |

## Wie das Material entsteht - und was das bedeutet

**Ehrlich vorweg: hier arbeiten Sprachmodelle mit, und der Bestand ändert
sich laufend. Es gibt keine Gewähr.**

Der Weg eines Rezepts:

1. **Transkription** - bei 63 Sammlungen (7438 Rezepte) aus einer
   Edition oder einem Editionsprojekt übernommen (siehe LICENSE), bei
   49 Sammlungen (5863 Rezepte) von uns selbst am Digitalisat
   erstellt, durch Texterkennung oder Lesung am Bild. Welches von beiden,
   steht pro Datei im `teiHeader` (`sourceDesc/bibl/note`).
2. **Übersetzung** - durch ein Sprachmodell, gegen historische Wörterbücher
   und den eigenen Korpus geprüft
3. **Preflight** - ein zweites Modell sucht Lesefallen, unbelegte
   Behauptungen und Zeilenumbruch-Artefakte
4. **Personas-Review** - mehrere Modelle prüfen dasselbe Rezept aus
   verschiedenen Blickwinkeln: Philologie, Küchenpraxis, Mediävistik,
   Korpus-Konsistenz, bei Getränken zusätzlich Önologie, bei Diätetik
   Medizingeschichte. Sie widersprechen einander, und der Widerspruch ist
   der Zweck.
5. **Redaktion** - ein Mensch entscheidet die strittigen Stellen

Nur Rezepte, die Schritt 5 durchlaufen haben, stehen in diesem Repositorium.

### Was den Unterschied macht: die Prüfinstanzen können nachschlagen

Der entscheidende Punkt an Schritt 3 und 4 ist nicht die Rollenverteilung,
sondern der **Werkzeugzugriff**. Die prüfenden Instanzen sind nicht auf ihr
Sprachmodellwissen zurückgeworfen - sie schlagen jedes strittige Wort in
historischen Wörterbüchern nach, lokal und online, und müssen ihre Lesart
mit einer Fundstelle belegen. Eine Lesart ohne Beleg ist im Verfahren eine
offene Frage, keine Übersetzung.

Genau das unterscheidet das Vorgehen von „mit KI übersetzt". Ohne
Nachschlagemöglichkeit hätte ein Modell zu `bersige`, `hawssen` oder
`zimendtrinttenn` eine plausible Meinung und keine Grundlage.

Welche Werke das sind, steht unten unter
[Nachschlagewerke](#nachschlagewerke): Wörterbücher und Glossare nach
Sprache, Sachquellen, Online-Wörterbücher, Korpora und Normdaten.

### Was das für die Belastbarkeit heißt

- **Die übernommene Transkription ist die härteste Ebene.** Sie stammt
  aus wissenschaftlichen Editionen; Fehler dort sind Fehler der Edition.
- **Die eigene Transkription ist unsere Lesung** und kann irren wie die
  Übersetzung. Wie gründlich sie am Bild geprüft ist, sagt die `<note>`
  im `sourceDesc`: die meisten sind am Scan korrigiert, einzelne ältere
  Texterkennungen sind ausdrücklich nicht korrekturgelesen.
- **Die Übersetzung ist eine Lesart, keine Wahrheit.** Wo mehrere möglich
  sind, steht das in den `<note type="gloss">`-Anmerkungen und in den
  Lesart-Entscheidungen (`<note type="interpretive_choice">` mit den
  erwogenen Alternativen). Ist ein Wort oder eine Lesung ungeklärt, trägt
  die Note `cert="unknown"` - per XPath
  `//note[@type='interpretive_choice'][@cert='unknown']` auffindbar, als
  Liste in `offene-lesarten.json`. Wo wir uns
  geirrt haben, korrigieren wir es - und die Korrekturhistorie zeigt, dass
  ein erheblicher Teil der Lesarten im Lauf der Zeit inhaltlich ersetzt
  wurde.
- **Zutaten-Normdaten sind Zuordnungen, keine Etiketten.** Ein
  Wikidata-Bezug ist unsere Deutung des Wortes an dieser Stelle. Wo wir
  unsicher sind, steht `cert="low"` mit mehreren Kandidaten - bitte nicht
  als Identifikation lesen.
- **Der Bestand ist nicht eingefroren.** Dateien ändern sich, wenn ein
  Rezept erneut geprüft wird. Wer einen festen Stand braucht, pinnt einen
  Commit.

Wer damit wissenschaftlich arbeitet: bitte gegen die Transkription prüfen
und die Anmerkungen mitlesen. Sie sind nicht Beiwerk, sondern der Ort, an
dem die Unsicherheit steht.

Fehler gefunden? Ein Issue hilft dem gesamten Korpus - solche Hinweise
fließen in die Prüfliste ein und werden bei übernommenen Transkriptionen
auch an die Editionsprojekte zurückgemeldet, aus denen sie stammen.

## Nachschlagewerke

Womit die Prüfinstanzen nachschlagen, in vier Gruppen: Wörterbücher und
Glossare im Volltext, Sachquellen im Volltext, Online-Wörterbücher und
Korpora mit Normdaten. **Lokal liegen rund 300
Wörterbücher und Glossare (781 Dateien) und Sachquellen in
581 Dateien** (Stand 2027-01-01).

Zeichen in den Tabellen: ⬇ = von uns neu gelesen oder in der OCR repariert
und auf [fyndling.de/woerterbuecher.html](https://fyndling.de/woerterbuecher.html)
frei herunterladbar; *intern* = urheberrechtlich geschützt oder Rechtslage
offen, wir schlagen darin nach und zitieren mit Fundstelle, geben den
Volltext aber nicht weiter. Alles andere ist gemeinfreie Fremd-OCR (meist
archive.org, BSB).

### Wörterbücher und Glossare

Geordnet wie auf der Download-Seite: nach Sprache, innerhalb jeder Zeile
nach Erscheinungsjahr. Bei Editionen steht das Jahr der Ausgabe, die
Entstehungszeit der Vorlage in Klammern.

| Sprache | Wörterbücher und Glossare |
|---|---|
| Deutsch des Mittelalters | Vocabularius Ex quo (Köln um 1475) ⬇; Melber, Vocabularius praedicantium (Speyer um 1476) ⬇; Teuthonista (Köln 1477) ⬇; Rusticanus terminorum (Nürnberg 1482) ⬇; Brack, Vocabularius rerum (1495) ⬇; Vocabularius Gemma gemmarum (Straßburg 1515) ⬇; Schilter, Glossarium Teutonicum (1728) ⬇; Haltaus, Glossarium Germanicum (1758) ⬇; Scherz/Oberlin, Glossarium Germanicum (1781-84) ⬇; Graff, Althochdeutscher Sprachschatz mit Massmanns Index (1834-46) ⬇; Ziemann, Mhd. Wörterbuch zum Handgebrauch (1838) ⬇; Weber, Wortbuch zu Oswald von Wolkenstein (1847) ⬇; Wackernagel (Hg.), Vocabularius optimus (1847) ⬇; Brinckmeier, Glossarium diplomaticum (1850-63) ⬇; Benecke/Müller/Zarncke, Mhd. Wörterbuch (1854-66); Groote, Wierstraats Reimchronik Neuss (1855) ⬇; Pfeiffer, Wörterbuch zu Megenbergs Buch der Natur (1861) ⬇; Wackernagel, Wörterbuch zum altdeutschen Lesebuch (1861) ⬇; Lexer, Augsburger (1865/66) ⬇ und Nürnberger Chroniken (1874) ⬇; Birlinger, Sprache des Rotweiler Stadtrechtes (1865) ⬇; Tomaschek, Salzburger Taidinge (1870) ⬇; Zingerle, Wörterbuch zu Vintlers Pluemen der Tugent (1874) ⬇; Lexer, Mhd. Handwörterbuch (1872-78) mit Nachträgen; Birlinger, Kölner Chroniken (1875/77) ⬇; Schade, Altdeutsches Wörterbuch (1882) ⬇; Wülcker/Diefenbach, Hoch- und niederdeutsches Wörterbuch (1885); Brucker/Wethly, Straßburger Zunftverordnungen (1889); Basler Chroniken (1890/1902); Egger, Tiroler Weistümer (1891) ⬇; Roth, Glossar zu Senders Augsburger Chronik (1894) ⬇; Steinmeyer/Sievers, Die althochdeutschen Glossen, Bd. 3–4 (1895–98) ⬇; Schmidt, Historisches Wörterbuch der elsässischen Mundart (1901) ⬇; Hampe, Nürnberger Ratsverlässe (1904) ⬇; Jelinek, Mhd. Wörterbuch Böhmen/Mähren (1911) ⬇; Hashagen, Kölner Zunfturkunden (1907, *intern*); Götze, Fnhd. Glossar (1920); Köbler, Mhd. Wörterbuch (3. Aufl. 2014, *intern*) |
| Deutsch: Wörterbücher der Neuzeit | Pinicianus, Promptuarium vocabulorum (1516/1521/1524) ⬇; Trochus, Vocabulorum rerum promptuarium (1517) ⬇; Heyden, Nomenclatura rerum domesticarum (1533) ⬇; Dasypodius, Nomenclatura (1536) ⬇; Gelen, Lexicum symphonum (1537) ⬇; Pesti, Nomenclatura sex linguarum (1538) ⬇; Serranus, Dictionarium latinogermanicum (1539) ⬇; Alberus, Novum dictionarii genus (1540) ⬇; Gessner, Catalogus plantarum (1542) ⬇; Schöpper, Synonyma (1550) ⬇; Schwartzenbach, Synonyma (1554 ⬇ und 1564 ⬇); Frisius, Nomenclator (1556, Speisen und Getränke) ⬇; Maaler, Die Teütsch spraach (1561) ⬇; Roth, Dialogi pueriles (1564) ⬇; de Vivre, Synonymes (1569) ⬇; Simon Roth, Ein Teutscher Dictionarius (1571) ⬇; Frisius, Dictionarium Latinogermanicum (1574) ⬇; Golius, Onomasticon (1579) ⬇; Frischlin, Nomenclator trilinguis (1586) ⬇; Ruland, Dictionariolum et nomenclatura (1586) ⬇; Junius, Nomenclator omnium rerum (1591) ⬇; Artomiusz/Biber, Nomenclator (Latein-Deutsch-Polnisch, Thorn 1591) ⬇; Emmel, Nomenclator quadrilinguis (1592) ⬇; Megiser, Dictionarium quatuor linguarum (Deutsch-Latein-Slowenisch-Italienisch, Graz 1592) ⬇; Veleslavín, Nomenclator quadrilinguis (1598, Auswahl) ⬇; Veleslavín, Sylva quadrilinguis (1598, Register und Proben) ⬇; Volckmar, Dictionarium quadrilingue (1605) ⬇; Siber, Gemma gemmarum (1607, Auszug) ⬇; Sattler, Teutsche Orthographey und Phraseologey (1610) ⬇; Bader, Nomenclator Latino-Gallico-Germanicus (1614) ⬇; Henisch, Teutsche Sprach und Weißheit (1616) ⬇; Decimator, Sylvae vocabulorum III (1620, Auszug Küche/Keller/Fische) ⬇; Zehner, Nomenclator Latino-Germanicus (1622) ⬇; Hulsius, Dictionarium teutsch-französisch-italienisch-lateinisch (1640); Corvinus/Schleder, Fons latinitatis bicornis (1650) ⬇; Schönsleder, Promptuarium Germanico-Latinum (1663) ⬇; Schottelius, Haubtsprache (1663) ⬇; Kramer, Dictionarium teutsch-italiänisch (1678) ⬇; Stieler, Stammbaum und Fortwachs (1691) ⬇; Dentzler, Clavis linguae Latinae (1709) ⬇; Weismann, Lexicon bipartitum (1715, beide Teile) ⬇; Steinbach, Vollständiges Deutsches Wörter-Buch (1734, Bd. I–II) ⬇; Wachter, Glossarium Germanicum (1737) ⬇; Frisch, Teutsch-Lateinisches Wörter-Buch (1741) ⬇; Popowitsch, Mundarten von Teutschland (1780) ⬇; Fulda, Idiotikensammlung (1788) ⬇; Klein, Deutsches Provinzialwörterbuch (1792) ⬇; Grimm, Deutsches Wörterbuch (1854-1961, A-Z); Kaltschmidt, Gesammt-Wörterbuch (1854) ⬇; Dietz, Wörterbuch zu Luthers deutschen Schriften (1870-1872, A-Hals) ⬇; Heyne, Deutsches Wörterbuch (1890-1895) ⬇; Kluge, Etymologisches Wörterbuch (6. Aufl. 1899) ⬇ |
| Deutsch: Sach- und Fachbücher | Fries, Synonima (1519) ⬇; Gersdorff, Vocabularius Herbarum (1528) ⬇; Bock, Teütsche Speißkammer (1550) ⬇; Gessner, Vogelbuch (1557) ⬇, Thierbuch und Fischbuch (1563) ⬇; Estienne/Sebiz, Feldbau (1579) ⬇; Rasch, Weinbuch (1580) ⬇; Coler, Oeconomia (1596) ⬇; Möller, Bericht vom Brotbacken (1602) ⬇; Harsdörffer, Trincir-Buch (1657) ⬇; Marx, Teutsche Material-Kammer (1687); Lehmann, Historischer Schauplatz im Meißnischen Ober-Erzgebirge (1699) ⬇; Florinus, Oeconomus prudens et legalis (1705) ⬇; Woyt, Gazophylacium Medico-Physicum (1709) ⬇; Hübner/Marperger, Natur-Kunst-Berg-Gewerck- und Handlungs-Lexicon (1714) ⬇; Amaranthes, Frauenzimmer-Lexicon (1715) ⬇; Marperger, Küch- und Keller-Dictionarium (1716) ⬇; Flemming, Teutscher Jäger (Teil 1, 1719; Teil 2 mit dem Teutschen Fischer, 1724 ⬇); Zincke, Allgemeines Oeconomisches Lexicon (1731) ⬇; Döbel, Eröffnete Jäger-Practica (1746) ⬇; Krünitz, Oekonomische Encyklopädie (1773-1858); Jacobsson/Rosenthal, Technologisches Wörterbuch (Bd. 1–8, 1781–1795) ⬇; Germershausen, Die Hausmutter in allen ihren Geschäfften (1782-85, 5 Bde.) ⬇; Weiler, Augsburgisches Kochbuch (1788) ⬇; Nemnich, Polyglotten-Lexicon der Naturgeschichte A-Z (1793-95) ⬇; Weber, Ökonomisches Lexicon und Idioticon (1838, Supplement 1844) ⬇; Funk, Neues Fränkisches Kochbuch (1839) ⬇; Thon/Reimann, Fleischerhandwerk (1842) ⬇; Durheim, Schweizerisches Pflanzen-Idiotikon (1856) ⬇; Pritzel/Jessen, Volksnamen der Pflanzen (1882) ⬇; Birlinger, Küchen- und Kellerdeutsch (1890) ⬇; Höfler, Deutsches Krankheitsnamen-Buch (1899) ⬇; Heyne, Das deutsche Nahrungswesen (1901) |
| Mundarten: Bairisch und Österreichisch | Prasch, Glossarium Bavaricum (1689) ⬇; Nicolai, Versuch eines östreichischen Idiotikon (1785) ⬇; Zaupser, Baierisches und oberpfälzisches Idiotikon (1789) ⬇; Hübner, Salzburger Idiotikon (1796); Jirasek, Botanische Provincial-Nomenclatur (1806) ⬇; Höfer, Oberdeutsche Mundart (1815) ⬇; Westenrieder, Glossarium Germanico-Latinum (1816) ⬇; Delling, Baierisches Idiotikon (1820) ⬇; Idioticon Austriacum (1824) ⬇; Castelli, Österreich unter der Enns (1847) ⬇; Loritza, Idioticon Viennense (1847) ⬇; Pangerl, Südböhmische Sprachproben Oberplan (1858–1859) ⬇; Schröer, Heanzen-Mundart (1859) ⬇; Lexer, Kärntisches Wörterbuch (1862) ⬇; Ueberfelder, Kärntnerisches Idiotikon (1862) ⬇; Schmeller, Handschriftliche Nachträge zu den Mundarten Bayerns (hg. Birlinger 1865) ⬇; Mareta, Österreichische Volkssprache R–Str (1865) ⬇; Schöpf, Tirolisches Idiotikon (1866) ⬇; Schmeller, Bayerisches Wörterbuch (1872-77) ⬇; Hügel, Wiener Dialekt (1873) ⬇; Schönwerth, Oberpfälzisches Wörterverzeichniss (1873) ⬇; Hintner, Deferegger Dialekt (1878) ⬇; Unger/Khull, Steirischer Wortschatz (1903) ⬇ |
| Mundarten: Alemannisch und Schwäbisch | Schmid, Versuch eines schwäbischen Idiotikon ([1795]) ⬇; Stalder, Schweizerisches Idiotikon (1806/12) ⬇; Schmid, Schwäbisches Wörterbuch (1831, 1844); Tobler, Appenzellischer Sprachschatz (1837) ⬇; Kuen, Oberschwäbisches Wörterbuch der Bauernsprache (1844) ⬇; Schmidt/Tobler, Idioticon Bernense (1855-57) ⬇; Birlinger, Wörterbüchlein zum Volksthümlichen aus Schwaben (1862) ⬇; Birlinger, Schwäbisch-Augsburgisches Wörterbuch (1864); Birlinger, So sprechen die Schwaben (1868) ⬇; Birlinger, Zum alemannischen Sprachschaze (1875) ⬇; Hunziker, Aargauer Wörterbuch (1877) ⬇; Seiler, Basler Mundart (1879); Schweizerisches Idiotikon (1881 ff., Bd. 1-13, Bd. 12-13 *intern*); Spreng, Idioticon Rauracum (1887) ⬇; Martin/Lienhart, Elsässisches Wörterbuch (1899-1907) ⬇; Fischer, Schwäbisches Wörterbuch (1904-36, Bd. 3-6 ⬇) |
| Mundarten: Mitteldeutsch und Fränkisch | [Häßlein], Nürnbergische Provinzialwörter (1781) ⬇; Rüdiger, Obersächsisches Idiotikon (1783) ⬇; Reinwald, Hennebergisch (1793/1801) ⬇; Schmidt, Westerwäldisches Idiotikon (1800) ⬇; Müller/Weitz, Aachener Mundart (1836) ⬇; Weinhold, Schlesisch (1855) ⬇; Braun/Grossmann/Weiss/Frommann, Mundartproben Franken und Niederbayern (1855–1859) ⬇; Schmitz, Eifler Volk mit Idiotikon (1856) ⬇; Sartorius, Mundart der Stadt Würzburg (1862) ⬇; Haupt, Mundart der drei Franken (1865) ⬇; Dornick, Supplemente Oberlausitz (1867) ⬇; Vilmar, Kurhessen (1868) ⬇; Regel, Die Ruhlaer Mundart (1868, Wortschatz) ⬇; Wegeler, Coblenzer Mundart (1869) ⬇; Schultze, Nordthüringisches Idioticon (1874) ⬇; Spieß, Hennebergisches Idiotikon (1881) ⬇; Albrecht, Leipziger Mundart (1881) ⬇; Pfister, Nachträge zu Vilmars Idiotikon von Hessen (1886) ⬇; Knothe, Schlesisch in Nordböhmen (1888) ⬇; Jecht, Mansfelder Mundart (1888) ⬇; Kehrein, Nassau (1891) ⬇; Hertel, Salzunger Wörterbuch (1893) ⬇; Hertel, Thüringer Sprachschatz (1895) ⬇; Crecelius, Oberhessisch (1897/99) ⬇; Autenrieth, Pfälzisches Idiotikon (1899) ⬇; Göpfert, Wortschatz eines erzgebirgischen Chronisten (1900) ⬇; Ruckert, Unterfränkische Mundart (1901/02) ⬇; Philipp, Zwickauer Mundart (1904–1905) ⬇; Mone/Heilig, Bruhrainisches Idiotikon (1904/05) ⬇; Meisinger, Rappenauer Mundart (1906) ⬇; Müller-Fraureuth, Obersächsisch (1911/14) ⬇; Schön, Saarbrücker Land (1922) ⬇; Maas, Das Willsche Idiotikon (Nürnberg, 1959, *intern*) |
| Mundarten: Sprachinseln, Baltikum, Preußen | Bock, Idioticon Prussicum (1759) ⬇; Hennig, Preußisches Wörterbuch (1785) ⬇; Hupel, Lief- und Ehstland (1795) ⬇; Bernd, Deutsche Sprache in Posen (1820) ⬇; Schmeller, Cimbrisches Wörterbuch (1855) ⬇; Schröer, Ungrisches Bergland (1858) ⬇; Zingerle, Lusernisches Wörterbuch (1869) ⬇; Schröer, Mundart von Gottschee (1870) ⬇; Frischbier, Preußisch (1882/83) |
| Niederdeutsch und Niederländisch | Gemma vocabulorum (1495) ⬇; Vocabularius in quo (um 1509) ⬇; Murmellius, Pappa (1517) ⬇; Plantin, Thesaurus Theutonicae linguae (1573) ⬇; Clutius, Van de Byen (1597) ⬇; Kiliaan, Etymologicum (1599); Chytraeus, Nomenclator Latinosaxonicus (1601) ⬇; Schonevelde, Ichthyologia (1624) ⬇; Richey, Idioticon Hamburgense (1755) ⬇; Strodtmann, Idioticon Osnabrugense (1756) ⬇; Bremisch-niedersächsisches Wörterbuch (1767-71, 1869) ⬇; Dähnert, Pommersch-rügisch (1781) ⬇; Schütze, Holsteinisches Idiotikon (1800-1806) ⬇; Stürenburg, Ostfriesisches Wörterbuch (1857) ⬇; Schambach, Göttingen-Grubenhagen (1858) ⬇; Danneil, Altmärkisch (1859); Gilow, Die planten (Bd. 1, 1872); Schiller/Lübben, Mittelniederdeutsches Wörterbuch (1875-81) ⬇; Doornkaat Koolman, Wörterbuch der ostfriesischen Sprache (1879–1884) ⬇; Feit, Glossar zum Hansischen Urkundenbuch (1886) ⬇; Berghaus, Sprachschatz der Sassen (Bd. I–II, 1880–1883) ⬇; Woeste, Westfälisch (1882) ⬇; Verwijs/Verdam, Middelnederlandsch Woordenboek (1885-1941, mit Beekmans Aanvullingen) ⬇; De Bo/Samyn, Westvlaamsch Idioticon (1892) ⬇; Beck, Idiotikon von Nordsteimke (1898–1899) ⬇; Block, Idiotikon von Eilsdorf (1908, 1910) ⬇; Heukels, Volksnamen van planten (1907); Verdam, Handwoordenboek (1911) mit Supplement (1983, *intern*); Damköhler, Nordharzer Wörterbuch (1927) ⬇; Braekman, Botanisch glossarium (1965), Geneeskundige recepten (1970) und Medische en technische recepten (1975), alle *intern*; Vandewalle, Oude maten (1984, *intern*); Köbler, Mittelniederdeutsches Wörterbuch |
| Latein und Mittellatein | Brunfels, Onomastikon medicinae (1534) ⬇; Lonitzer, Naturalis historiae tomus II (1555) ⬇; Olaus Magnus, Historia de gentibus septentrionalibus (1555) ⬇; Dorn, Dictionarium Paracelsi (1584) ⬇; Ruland, Lexicon alchemiae (1612); Bauhin, Pinax (1623) ⬇; Sommerhoff, Lexicon pharmaceutico-chymicum (1701); Diefenbach, lateinisch-deutsch-böhmisches Wörterbuch (1846) ⬇, Glossarium latino-germanicum (1857) ⬇ und Novum Glossarium (1867) ⬇; Du Cange, Glossarium mediae et infimae latinitatis (ed. Favre 1883-87) ⬇; Köbler, Mittellateinisches Wörterbuch |
| Englisch | Baret, Alvearie (1574); Butler, Feminine Monarchie (1623) ⬇; Gerard/Johnson, Herball (1633); Blount, Glossographia (1656); Phillips, New World of English Words (1658); Blankaart, Physical Dictionary (1684); Holme, Academy of Armory (1688, Auszug); Ludwig, English-German-French (1706) ⬇; Nemnich, Universal European Dictionary of Merchandise (1799) ⬇; Promptorium parvulorum (um 1440, ed. Way 1843-65) ⬇; Halliwell, Archaic and Provincial Words (1846/47); Earle, English Plant Names (1880) ⬇; Catholicon Anglicum (1483, ed. Herrtage 1881) ⬇; Mowat, Sinonoma Bartholomei (1882) ⬇ und Alphita (1887) ⬇; Britten/Holland, English Plant-Names (1886); Wright/Wülcker, Anglo-Saxon and Old English Vocabularies (1884); Nares, Glossary (1888) ⬇; Stratmann/Bradley, Middle-English Dictionary (1891); Macdonell, Glossar zu Digby (1910) |
| Französisch | Palsgrave, Lesclarcissement (1530, ed. Génin 1852); Nicot, Thresor (1606) ⬇; Cotgrave, French and English (1611) ⬇; Furetière, Dictionnaire universel (1690) ⬇; Corneille, Arts et sciences (1694) ⬇; Lémery, Drogues simples (1698); Chomel, Dictionnaire oeconomique (1709) ⬇; Doursther, Poids et mesures (1840); Leroy, Pomologie (1867-79); Godefroy, Ancienne langue française (1880-1902); Huguet, Langue française du seizième siècle (1925-67) |
| Italienisch, Spanisch, Rätoromanisch | Florio, Queen Anna's New World of Words (1611); Covarrubias, Tesoro de la lengua castellana (1611) ⬇; Boerio, Veneziano (1829); Carisch, rätoromanisches Taschen-Wörterbuch (1848) ⬇; D'Ambra, Napolitano (1873); Pallioppi, Dizionari dels idioms romauntschs (1895) ⬇ |
| Nordisch und Slawisch | Schroderus, Lexicon latino-scondicum (1637) ⬇; Jonas Petri Gothus, Lexicon Lincopense mit Index Sueco-Latinus (1640) ⬇; Knapski, Thesaurus (1643) ⬇; Serenius, Dictionarium Suethico-Anglo-Latinum (1741) ⬇; Lind, Teutsch-Schwedisches Lexicon (1749) ⬇; Ihre, Glossarium Suiogothicum (1769) ⬇; Möller, Teutsch-Schwedisches Wörterbuch (1782-85) ⬇; Linde, Słownik (1807-14) ⬇; Jungmann, Slownjk (1835-39); Kott, Česko-německý slovník (1878-1906); Kalkar, Ordbog til det ældre danske Sprog (1881-1907); Söderwall, Fornsvensk ordbok (1884-1918, Supplement 1925-73; Språkbanken, CC BY 4.0) mit Formenlexikon; Sreznevskij, Materialy dlja slovarja drevne-russkago jazyka (1893-1912); Gebauer, Slovník staročeský (Bd. 1, 1903); Slovar' russkogo jazyka XI-XVII vv. (1975 ff., *intern*) |

### Sachquellen

**Sachquellen** sind Fließtexte, keine Wörterbücher: Kochbücher,
Ordnungen, Haushalts- und Handelsbücher, Studien. Sie zeigen, wie ein Wort
in seiner Zeit gebraucht wurde. Die Liste ist lang, deshalb zum Aufklappen:

<details>
<summary>Sachquellen nach Art (581 Dateien)</summary>

| Art | Werke |
|---|---|
| Küchenmeisterei und Koch- und Kellermeisterei | Küchenmeisterei (Petri um 1486; Schöffer und Speyer 1487; Wagner um 1490; Schaur um 1497); Kellermeisterey (1536); Kocherey und Kellermeisterei (Frankfurt 1557, um 1562, 1566, 1571, 1574, 1576; Straßburg 1559); Meister Sebastian (1581) |
| Gedruckte Kochbücher 15.-18. Jh. | Folz, Konfektbuch (1485); Von allen Speisen (Augsburg 1530); Platina deutsch (1542); Ryff, Kochbuch für die Kranken (1545); Staindl, Kochbuch (Augsburg 1545; Ausgabe 1569: Bücher 5–7, Weinanhang, Register); Ein sehr künstlichs Kochbuch (Nürnberg 1559, 1560; Augsburg 1559); Ryff, Confectbuch und Hausapoteck (1593); Deckhardt (Leipzig 1611, DTA, CC BY-NC); Donacher, Hausbüchlein (1627); Stockholmisch Koch Gespreches Vortrab (1647); Neuvermehrtes Koch-Büchlein (um 1650); Haffner, Solothurner Schaw-Platz (1666); Porta, Magia naturalis, Buch 14: Kochkunst (Nürnberg 1680); Prasmofsky (Nürnberg 1685, 1692); Thiemen, Wunderbuch (1687); Nürnbergisches Kochbuch (1691); Harsdörffer/Klett, Neues Trenchir-Büchlein (Jena 1657); Schellhammer (1692, 1697, 1700); Koche-Kunst (Leipzig 1695); Sachsstädter (Annaberg 1697); Schuppe, Traiteur à la mode (Lübeck 1698); Basler Kochbuch (1700); Der allezeit fertige Koch (um 1700); Gaysser, Koch Buoech (Riedlingen 1710, Hs.); Nostradamus/Martius, Zwey Bücher von Schminck und Confect (Augsburg 1573); Bernerisches Koch-Büchlein (1749); Hagger, Neues Saltzburgisches Koch-Buch (Augsburg 1719); Granat-Apffel, Koch-Buch-Anhang (Wien 1741) |
| Handschriften, eigene Lesung | Murer-Arzneibuch (Aarau, 15. Jh.); Cgm 5498 (1470), Cgm 407 (1496) und Clm 2736 (München); Frauenlob-Kräuterbuch (Cpg 583); Cpg 234 und Cpg 485 (Heidelberg, um 1580); Cpg 293 (Kochbuch, Nürnberg?, um 1550, Transkription am Bild); Cpg 555 (Kochbuch, Schwaben 1565, Transkription am Bild); Cpg 307 (Handelsbücher, um 1560, Auszug) und Cpg 308 (Geschirrinventar der Pfalzgräfin Elisabeth, 1576-1580, Auszug); Salzburg UB M III 3; Solothurn S 392; Rezeptbuch HAB Cod. 123 Blank. (nach 1529); HAB Cod. Guelf. 78.1 Aug. 8° (Wo3, Wein und Vokabular, Lesehilfe); Deckhardt, Kochbuch, Hs. Dresden SLUB Mscr.Dresd.B.204 (Kraken-Lesung und Transkription am Bild); Meißnisches Küchenbuch, Hs. München BSB Cgm 4128 (1571, Transkription am Bild) |
| Ältere Editionen und Aufsätze | Beckmann, Beyträge zur Geschichte der Erfindungen (Bd. 1-5, 1786-1805); Hüllmann, Städtewesen des Mittelalters (Bd. 1-2, 1826/27, Auszüge); Menzel, Bienenwirthschaft und Bienenrecht des Mittelalters (1865); Lotter, Das alte Zeidelwesen in den Nürnbergischen Reichswaldungen (1870, *intern*); Altdeutsche Blätter 1 (1836); Maurer-Constant, Buch von guter Speise (1844); Pfeiffer, Alte deutsche Kochbücher (Serapeum 9/10, 1848/49) und Ein komisches Recept (1863); Mone, Günterstaler Almosenordnung und Notizenbuch (ZGO 1-2, 1850-51); Bensen, Ein Hospital im Mittelalter (Rothenburg, 1853); Anzeiger für Kunde der deutschen Vorzeit (1857, 1865), darin Baader, Küchenzettel einer Hochzeit 1584 (1870); Birlinger, Volksthümliches aus Schwaben 2: Sitten und Gebräuche (1862) und Etwas Sprachliches zu Bensens Spital (1871); Birlinger, Tegernseer Kochbüchlein (1864), Büchlein von guter Speise (1865) und Altdeutsche Küchensprache (1878); Stillfried, Anniversarienbuch von Heilsbronn (1877); Siegburger Tischzucht (ZfdA 28, 1884); Geyer, Altdeutsche Tischzuchten (1882); Toischer, Secreta secretorum (1882, 1884); Kriesten, Secretum secretorum (1907); Alemannia 16 (1888); Schultz, Höfisches Leben (1889); De Vreese, Middelnederlandsche recepten (1894); Heyne, Wohnungswesen (1899), Körperpflege und Kleidung (1903) und Das altdeutsche Handwerk (1908); Hampe, Gedichte vom Hausrat (1899) ⬇; Handschin, Küche nach Fischart (1903); Pieth, Essen und Trinken im mhd. Epos (1909); Gürtler, Apfel- und Birnennamen des 16. Jh. (ZfdW 12, 1910, *intern*); Zíbrt, Staročeské umění kuchařské (1927); Liechtenhan, Anthimus (1928); Warner, Antiquitates culinariae (1791); Schmeller, Katalog der deutschen Handschriften (Cgm, 1866); Heinemann, Helmstedter Handschriften III (1888); Borchling, Mittelniederdeutsche Handschriften, 1.–3. Reisebericht (1898, 1900, 1902); Jahrbuch des Vereins für niederdeutsche Sprachforschung 4 (1878), darin Crecelius, Kräuterbier-Rezepte (auch als Transkription am Bild); Scheidt, Grobianus (1551, Neudruck 1882); Hehn, Kulturpflanzen und Hausthiere (1887); Höfler, Ostergebäcke (1906), Gebildbrote der Faschings-, Fastnachts- und Fastenzeit (1908) und Volksmedizinische Botanik der Germanen (1908); Fischer, Mittelalterliche Pflanzenkunde (1929); Carstens, Dithmarsche Gewerbeausdrücke (Nd. Jb. 34, 1908); Richter, Verfassungs- und Verwaltungsgeschichte der Stadt Dresden (1885–1891, Auszug) |
| Neuere Editionen und Studien | Gneiß, Wiener Handwerksordnungsbuch (2017, CC BY 4.0); Weber, Kochrezepte aus S 392 (2026, CC BY-NC-ND); *intern*: Thorndike, Magninus (1934); Eis, Groß-Schützener Gesundheitslehre (1943); Trathnigg, Von der Welser Lebzelterei (1956); Wiswe, Mittelniederdeutsches Kochbuch (1956, Nachlese 1958) und Kulturgeschichte der Kochkunst (1970); Müller, Kochrezepte aus dem 16. Jh. (1967); Annales ESC 30 (1975); Hauser, Koch- und Kellermeisterei (1977); Seifert/Sametschek (1977); Tannahill (1979); Stopp, Sabina Welserin (1980); Lemmer (1991); Gloning, Basel D II 30 (1993); Jansen-Sieben/van Winter (1998); Aichholzer (1999); Armstrong (1999); Foster (2001); Wurm (2007); Ehlert, Küchenmeisterei (2010); Heiles (2011, 2022); Friedl und Guggi, Cgm 415 (2013); Sikorska (2014); Breith (2015); Caparrini (2017); Letsch/Schenk, Bündner Kochbuch (2018); Galka, Erlangen B 37 (2019); Peters (2020/21); Robins (2024); Auszüge aus Handschriftenkatalogen |
| Ordnungen und Rechtsquellen | Augsburger Stadtbuch 1276 (1872); Auer, Stadtrecht von München (1840, Met-Artikel); Württembergische Polizeiordnung 1549 und Metzgerordnung 1554 (Reyscher XII, 1841); Zweibrücker Küchenordnung 1443 und Hofdienst Pfalz-Zweibrücken (Eid 1891, 1897); Augsburger Weinkaufordnung (1524); Reichspolizeiordnung (1548); Bayerische Landesordnung (1553); Klosterordnung Blaubeuren 1558 (1834); Württembergische Gemeine Landtsordnungen (Tübingen 1567, Auswahl Sachteil); Tiroler Landesordnung (1574); Wormser Apothekenordnung und Taxe (Frankfurt 1582); Bremer Apothekerordnung (1644); Speyerer Apothekenordnung und Taxe (1614); Mainzer Apothekenordnung und Arzneitaxe (1618, Auszug); Würzburger Polizeisätze (Ruland, Archiv des Historischen Vereins von Unterfranken 11, 1851; 1342/43 nach CIM4/REM, diplomatisch und modern); Siebenkees, Nürnbergische Brotordnung (1794); Berlepsch, Chronik vom ehrbaren Metzgergewerk (1851, *intern*); Nürnberger Polizeiordnungen (1861); Hofmeister, Zunft zum Weggen Zürich (1866); Hartfelder, Zunft der Metzger und Fischer in Freiburg (1875-78); Grimms Weistümer, Register (1878); Bodemann, Lüneburger Zunfturkunden (1883); Niederösterreichische Weistümer (1886); Brucker, Straßburger Zunftverordnungen (1889); Ermisch, Urkundenbuch der Stadt Freiberg 3: Stadtrecht und Stadtbücher (Codex diplomaticus Saxoniae II 14, 1891); Wuttke, Gesindeordnungen Sachsen (1893); Zürcher Stadtbücher (1901); *intern*: Studer, Rechtsquellen Solothurn (1949, 1987); Rechtsquellen Luzern, Willisau, Zug und Zürich (SSRQ); Guth, Speiseordnungen Domstift Bamberg (1973); Haushofmeisterordnung Heidelberg um 1500 (2018); Köpl, Urkundenbuch Budweis, Maut- und Zolltarif [1388?] (1901); Kern, Deutsche Hofordnungen (1905/07); Posern-Klett, Urkundenbuch der Städte Dresden und Pirna (Codex diplomaticus Saxoniae II 5, 1875); in derselben Reihe Gersdorf, Meißen (II 4, 1873), Ermisch, Chemnitz (II 6, 1879), Knothe, Kamenz und Löbau (II 7, 1883), Posern-Klett, Leipzig 1 (II 8, 1868), Förstemann, Leipzig 3: Klöster (II 10, 1894), Ermisch, Freiberg 1 (II 12, 1883) und Schmidt, Grimma und Nimbschen (II 15, 1895); Hänselmann, Urkundenbuch der Stadt Braunschweig 1 (1873, Auszug) |
| Chroniken und Landesbeschreibungen | Dreytwein, Esslingische Chronik 1548-1564 (1901, Auszug Weinrechnungen); Mone, Jahrgeschichten von Günterstal (Quellensammlung 2, 1854); Chroniken der deutschen Städte: Augsburg (Bd. 1, 3, 5), Braunschweig (Bd. 1-2), Lübeck (Bd. 1-5), Magdeburg (Bd. 1-2), Mainz (Bd. 1-2), Nürnberg (Bd. 3, 5), Regensburg/Landshut/Mühldorf/München (1864-1914); Bader, Frauenstift Günterstal (FDA 5, 1870); Ruppert, Konstanzer Chroniken (1891); Priebatsch, Politische Correspondenz des Kurfürsten Albrecht Achilles, Bd. 3 (1898); Sprecher, Pallas Rhaetica (1617); Olearius, Newe Orientalische Reise (1647, Auszug: Met), Reyse nach Muscow und Persien (1663) und englisch von Davies, Voyages and Travels (London 1662, Auszug: Moskowiter, Hydromel); Miechow, Tractatus de duabus Sarmatiis (Augsburg 1518); Martens, Spitzbergische Reise (1675); Lehmann, Graubünden, Veltlin, Chiavenna und Bormio (1797-99); Campell, Raetiae alpestris topographica descriptio (1884); Fentsch, Nahrung in Ober-, Mittel- und Unterfranken (Bavaria, 1865-66); Albinus, Meißnische Land- und Berg-Chronica (Dresden 1589); Fabricius, Rerum Misnicarum (Jena 1597, Auszug); Möller, Theatrum Freibergense Chronicum (Freiberg 1653) |
| Haushalt, Handel, Preise, Maße | Crescentiis, Vom Ackerbaw (Straßburg 1531, Buch 4: Wein) und De agricultura (Basel 1538, lat.); Mayer, Pomona Franconica Bd. 1-3 (1776-1801, *intern*); Meder, Handelbuch (1558); Feldt, New Feldt vnd Ackerbaw (Frankfurt 1583, Auszug); Kepler, Ulmer Maße (1627); Coler, Oeconomia ruralis et domestica (1645); Bapst, Gifftjagendes Kunst-Haussbuch (Leipzig 1591, Auszug); Boltz, Illuminier Buoch (Basel 1549, Auszug); Schnurr, Kunst-Wunderbüchlein (1648); Thölde, Haligraphia (Eisleben 1603, Auszug); Hohberg, Georgica Curiosa, Teil 1 und 2 (1682, DTA, CC BY-NC); Fischer, Fleißiges Herren-Auge (1690); Weigel, Abbildung der Haupt-Stände (1698, Nahrungshandwerke und Lebküchner); Böckler, Hauß- und Feld-Schule (Teil 1, 1678; Teil 2, 1699: Fischerei und Trenchieren); Florinus, Oeconomus prudens et legalis (1702, Bienen und Meet); Tylkowski, De re agraria (Oliva 1681, Auszug: Met); Der Curiose Keller-Meister (Nürnberg 1705); Marperger, Kauffmanns-Magazin (1708); Roth, Geschichte des Nürnbergischen Handels (Bd. 2 und 4, 1801/02, Auszüge); Jansen, Maße, Gewichte und Münzen (1900, Abt. B, *intern*); Jäger, Heilbronn (1828); Tucher, Baumeisterbuch (1862); Hegel, Augsburger Münze und Preise (1866); Mone, Konstanzer Weinverbrauch 1448 (1867); Tucher, Haushaltbuch des Anton Tucher (1877); Muck, Kloster Heilsbronn (1879); Birlinger, Inventar Pfullendorf 1577 (Alemannia 3, 1875); Stetten, Kunst-, Gewerb- und Handwerksgeschichte Augsburg (1779/88, mit der Stadtmal-Rechnung 1485); Kamann, Nürnberger Haushaltungsbücher (MVGN 6/7, 1886/88); Lamprecht, Deutsches Wirtschaftsleben, Getreide (1886); Wiebe, Preisrevolution (1895); Paumgartner, Briefwechsel (1895); Sander, Reichsstädtische Haushaltung Nürnbergs (1902); Kölle, Ulmer Maßwesen (1903); Zingerle, Inventare Tirol (1909); *intern*: Schönfeldt, Löhne und Preise in Hann. Münden (1903); Könnecke, Gesindekost (1912); Otte, Lebensmittelversorgung Breslau (1936); Demandt, Katzenelnbogener Hof (1950); Janssen, Niederrheinischer Fürstenhof (1970); Goerge, Salzburger Bäcker und Metzger (1980/81); Hemmerth, Würzburger Maße (1816, Tabellen); Braunschweigisches Jahrbuch 37/39, Nassauische Annalen 61, Jahrbuch für fränkische Landesforschung 33; Apothekentaxe der Stadt Dresden (1553); Apoteken Tax der Stadt Annaberg (Leipzig 1563); Fritz (Hg.), Murrhardter Amtsrechnung 1568/69 (2019, *intern*); Ryff, Lustgarten der Gesundtheit (Frankfurt 1546: Haus, Vieh, Feldbau); Hildebrand, Magia naturalis (Leipzig 1610); Gubert, Stratagema oeconomicum (Riga 1649); Glorez, Vollständige Hauß- und Land-Bibliothec, Teil 1, und Continuation, Teil 1 (Regensburg 1701) |
| Kräuter-, Arznei- und Diätbücher | Pfolspeundt, Buch der Bündth-Ertznei (1460, ed. 1868); Ortolf, Arzneibuch (1482); Regimen sanitatis, Ordnung der Gesundheit (Augsburg 1495); Brunschwig, Buch der Cirurgia (1497), Kleines Destillierbuch (1500) und Großes Destillierbuch (1512); Gersdorff, Feldbuch der Wundarznei (1528); Von Pawmen peltzen (Landshut um 1530); Gart der Gesundheit (1487); Fries, Spiegel der Artzney (1529) und Von allerley Speysen (1559); Herr, Schachtafelen der Gesundheit (1533); Bock, Kreutterbuch (1539, 1577); Fuchs, New Kreüterbuch (1543); Ryff, Spiegel und Regiment der Gesundheit (1544), Teutsche Apoteck (1562) und Reformierte Deutsche Apoteck (1573); Wirsung, Artzney Buch (1568); Lonitzer, Kreuterbuch (1573); Gessner, Schatz Euonymi, Teil I und II (1582/83); Tabernaemontanus, Neuw Kreuterbuch (1588/91) ⬇; Hübner, New Speisebüchlein (1603); Fuhrmann, Medicina diaetetica (Stettin 1617); Fernel, Therapeutices (1604) und Pharmacia (1605) ⬇; Guarinonius, Die Grewel der Verwüstung menschlichen Geschlechts (Ingolstadt 1610); Wecker, Antidotarium speciale (Basel 1574, Auszug: Oxymel) und Künstliche Wasser, Öle, Weine (Basel 1569, Auszug; 1605, 1616); Royer, Gartenbeschreibung Hessem (1648, CC0); Occo, Pharmacopoeia Augustana (Augsburg 1597, S. 1-253) und Ausgabe 1622; Birlinger, Elsässisches Arzneibuch (Alemannia 10, 1882); Becher, Parnassus medicinalis (1663, Fische und Register, *intern*); Elsholtz, Vom Garten-Baw (1666, DTA, CC BY-SA) und Diaeteticon (1682); Müller, Deliciae hortenses (1684); Bonnefons/Greflinger, Frantzösischer Küchen-Gärtner (1677); Rhagor, Pflantz-Gart (Bern 1639, Buch II); Alexius Pedemontanus, De secretis, dt. Wecker (1563); Mattioli/Handsch, New Kreuterbuch (1563); Mattioli/Camerarius, Kreutterbuch (Frankfurt 1586, Auszug); Rösslin, Kreutterbuch (Frankfurt 1533, Auszug); Gabelkover, Artzneybuch (1595); Brunfels, Apoteckische Confectionen (1552); Cordus, Dispensatorium pharmacorum (1598, Auszug); Cordus, Historiae stirpium (Straßburg 1561, Auszug: Birnen und Äpfel); Schröder, Medicin-chymische Apotheke (1685); Mattioli, Commentarii in Dioscoridem (Venedig 1554, Buch 5: Wein und Met); Sennert, Institutiones medicinae (Wittenberg 1628, Auszug: Vinum mulsum, *intern*); Pharmacopoea Lugdunensis reformata (Lyon 1674, Auszug: Hydromel, *intern*); Regel, Gothaer mnd. Arzneibuch, Pflanzennamen (1873); Norrbom, Gothaer mnd. Arzneibuch (1921) ⬇ |
| Wein, Bier, Keller, Fisch | Hirnkofen, Weinbuch (1478); Münzer, Libellus de natura vini, und Fink, Gutachten über Weingemächte (Nürnberg 1479, Clm 456, ungeprüfte Lesung); Arnald, Büchlein von Wein und Bier (1530); Von Stahel und Eysen (1532) ⬇; Fronsperger, Weinkauff büchlin (1556); Mangolt, Fischbuch (1557) ⬇; Spindler/Held, Experiment (1566); Greulich, Weinbüchlin (1580); Horn, Hierampelos (1585); Kobrer, Weinhawer und Byerbrewer Practick (1581); Helbach, Oenographia (1604); Heidelberger Bierordnung 1603 und Weinzettel 1610 ⬇; Stengel, Bewerte Bier-Künste (1676); Kellner, Edle Bierbrau-Kunst (1690); Mone, Flussfischerei und Vogelfang (1853) ⬇; Christ, Fischerei in Heidelberg (1893) ⬇; Sütterlin, Neuenheimer Fischersprache (1905) ⬇; Zaunick, Fischbüchlein 1498 (1916, *intern*); Rondelet, De piscibus marinis (1554, 1555); Belon, Nature et diversité des poissons (1555); Schwenckfeld, Therio-tropheum Silesiae (1603); Aldrovandi, De reliquis animalibus exanguibus (1606); Neucrantz, De harengo (1654); Baldner, Fischbuch (1666, Hs.); Willughby/Ray, Historia piscium (1686); Metzger, Rheinischer Weinbau (1827); Scheible, Zech- und Saufrecht (1847); Hamm, Weinbuch (1865); Graesse, Bierstudien (1872); Goethe, Ampelographisches Wörterbuch (1876); Stäntzel, Piscinarium oder Teicht Ordnung (Olmütz 1680); Meibom, De cervisiis (Helmstedt 1668, lat.: Bier und Met); Siebold, Süßwasserfische von Mitteleuropa (1863, CC0); Dehn, Weinbaw-Buch (Leipzig 1629) |
| Grammatiken und Mundartgeschichte | Weinhold, Alemannische (1863), Bairische (1867) und Mhd. Grammatik (1883); Hönig, Kölner Mundart (1877); Prinzinger, Salzburger Mundarten (1882); Kauffmann, Schwäbische Mundart (1890); Bohnenberger, Schwäbisch im 15. Jh. (1892) und Alemannische Mundart (1953); Pfeiffer, Oberösterreichische Pflanzennamen (1894); Heilig, Ostfränkisch (1898); Gebhardt, Nürnberger Mundart (1907); Zimmermann, Badische Volksnamen von Pflanzen und Tieren (1913-33, *intern*); Lübben, Mittelniederdeutsche Grammatik mit Chrestomathie und Glossar (1882); Lasch, Mittelniederdeutsche Grammatik (1914); Sarauw, Niederdeutsche Forschungen 1 (1921); Münch, Ripuarisch-fränkisch (1904, *intern*); Clajus, Grammatica germanicae linguae (1587); Kehrein, Grammatik des 15.-17. Jh. (1863); Müller, Quellenschriften des deutschsprachlichen Unterrichts (1882); Braune, Ahd. Grammatik (1891); Meier, Ältere deutsche Grammatiken in Neudrucken (1894/95); Paul, Mhd. Grammatik (1918); Comenius, Orbis pictus (Nürnberg 1698, Auszug) |
| Andere Sprachen, vor allem Met und Getränke | Englisch: Good Huswifes Handmaide (1594, *intern*); Plat, Jewell House (1594); Cogan, Haven of Health (1584, Auszug: Getränke; 1636); French, Art of Distillation (1651); Hartlib (1655); W. M., Compleat Cook (1658); May, Accomplisht Cook (1660, 1685); Digby, Closet Opened (1669); Woolley, Queen-like Closet (1670, 1672); Worlidge, Vinetum Britannicum (1676); Tryon, New Art of Brewing (1691); Catchmay; Metrezepte aus 23 Wellcome- und 14 Folger-Handschriften. Französisch: Serres (1605); Thresor de santé (1607); Bourgeois (1653); Bonnefons (1654); Lefebvre (1660); Charas (1682); Lémery, Pharmacopée (1697). Weitere: Rosselli, Epulario (Venedig 1596, ital.); Valverde (1625, span.); Koge Bog (1625, dän.); Syreniusz, Zielnik (1613), Mleczko (1630er, *intern*), Bieniewski (1669) (poln.); Sala, Saccharologia (1637), Glauber (1660), Hoeffler/Schrot (1660), Hohberg (1682), Hermann, Lieffländischer Landman (1695) (dt.); Domostroi (1867, russ.); Geete, Ekonomiska traktater (1913, schwed.); Englisch außerdem: Liber cure cocorum (ed. Morris 1862); Babees Book (ed. Furnivall 1868, Auszug: Russell, Boke of Nurture; Boke of Keruynge);Noble Boke off Cookry (ed. Napier 1882); Two Fifteenth-Century Cookery-Books (ed. Austin 1888); Medical Works of the 14th Century (ed. Henslow 1899); Plat, Delightes for Ladies (1602); Markham, English Huswife (1623); Venner, Via recta ad vitam longam (London 1638, Getränke); Raffald, Experienced English House-keeper (1769, Auszug: Made wines); Williams, Accomplished Housekeeper (1797, Auszug: Made wines); zwei Metrezepte im Sammelband mit dem Tractatus de Magnete (14. Jh.). Italienisch außerdem: Mattioli, Di Pedacio Dioscoride (Venedig 1544, Auszug: Vino melato, Hidromelo). Französisch außerdem: Pomet, Histoire générale des drogues (1694); Aldebrandin, Régime du corps (ed. 1911); Savary, Dictionnaire universel de commerce (1742, Artikel Hidromel). Polnisch außerdem: Gołębiowski, Domy i dwory (1830); Tylkowski, Meteorologia curiosa (1669, lat.: Honig und Met); Haur, Ziemiańska generalna oekonomika (1679, Auszug: Met). Lateinisch: Concordie pharmacopolarum Barcinonensium (1535, Honigwasser); Penot, Tractatus varii (1594), Du Chesne, Pharmacopoea dogmaticorum (1607) und Moufet, Insectorum theatrum (1634), jeweils Hydromel |

</details>

### Online-Wörterbücher

Rund 50 Wörterbücher, abgefragt auf Anforderung, die meisten über die
Schnittstelle des [Wörterbuchnetzes](https://woerterbuchnetz.de) der
Universität Trier:

| Bereich | Wörterbücher |
|---|---|
| Alt- und Mittelhochdeutsch, Altsächsisch | BMZ, Lexer mit Nachträgen, MWB, Findebuch zum mhd. Wortschatz (1992); AWB, Splett, Sehrt |
| Frühneuhochdeutsch | FWB, über das Wörterbuchnetz und über fwb-online.de (dort mit den Marzell-Zitaten zu Pflanzennamen) |
| Mittelniederdeutsch | MNWB, Lübben/Walther (1888) |
| Mittellatein | MLW, Lexicon musicum Latinum (LmL) |
| Recht, Etymologie, Namen | Deutsches Rechtswörterbuch (DRW), Etymologisches Wörterbuch, Digitales Familiennamenwörterbuch (DFD) |
| Neuhochdeutsch und Lexika | Grimm (DWB und 2. Auflage, auch über das [DWDS](https://www.dwds.de)), Adelung, Campe, Krünitz, Meyers, Herder, Hederich, Wander, Goethe-Wörterbuch, WDG, DWDS-Wörterbuch |
| Regionale Wörterbücher | Schweizerisches Idiotikon, Elsässisch, Lothringisch, Pfälzisch, Rheinisch (mit Neubearbeitung), Südhessisch, Saarbrücker, Luxemburgisch (drei Wörterbücher), Mecklenburgisch (mit Neubearbeitung), Westfälisch, Winzersprache, Regionalsprache.de |
| Französisch | Anglo-Norman Dictionary (AND), Dictionnaire du Moyen Français (DMF) |
| Rätoromanisch | [Dicziunari Rumantsch Grischun](https://online.drg.ch) (DRG) |
| Dänisch | Moth, von Hand auf [ordnet.dk](https://ordnet.dk) nachgeschlagen (nicht im Werkzeug) |

### Korpora und Normdaten

- die [Mittelhochdeutsche Begriffsdatenbank](https://mhdbdb.plus.ac.at)
  als Normdaten: Schreibvariante → Lemma → Bedeutungsfeld
- die Referenzkorpora Mittelhochdeutsch (ReM, 1050-1350) und
  Frühneuhochdeutsch (ReF, 1350-1650) für Schreibung, Lemma und
  Belegdichte, nicht für die Bedeutung in der Küche
- [Bayerns Dialekte Online](https://bdo.badw.de): bairisch, fränkisch und
  bayerisch-schwäbisch
- die Pflanzennamen-Datenbanken MPS und OEPN (altenglisch)
- die Wikidata-Sachglossen aus 21 CoReMA-Handschriften
- eine Tabelle der Komplexionslehre (warm/kalt, feucht/trocken) als
  Deutungshypothese für Diätetik, nie als Befund
- das Korpus-Glossar und der eigene Korpus: wie dieselbe Schreibung in
  anderen Handschriften gelesen wurde, mit Belegzahl und Zeugen

### Wie nachgeschlagen wird

Alle Quellen sind über ein einheitliches Nachschlagewerkzeug erreichbar. Die
lokalen Volltexte und Korpora laufen bei jeder Abfrage mit; die
Online-Wörterbücher werden auf Anforderung nebenläufig abgefragt und danach
zwischengespeichert, sodass die zweite Suche nach demselben Wort ohne
Netzzugriff auskommt.

## Lizenz

**Zwei Ebenen, siehe LICENSE.** Kurz: übernommene Transkriptionen stehen
unter der Lizenz ihrer Herkunft, mit Namensnennung; eigene
Transkriptionen, Übersetzung, Anmerkungen und Zutatenerschließung sind
unsere Arbeit unter **CC BY-SA 4.0** (Ausnahmen unten). Die Herkunft
steht pro Datei im `teiHeader`.

**Achtung, drei Lizenzen.** 22 Rezepte aus Haus- und Arzneibuch (792) und Rheinfränkisches Kochbuch
stehen unter CC BY-**NC**-SA 4.0, sind also nicht kommerziell nutzbar.
4789 Rezepte aus Churer Kochbuch, Cpg 293, Cpg 555, Dresdner Kochbuch, Meißnisches Küchenbuch und Rontzier (eigene Transkription) stehen ganz unter
**CC BY 4.0**: Transkription, Übersetzung und Anmerkungen. Alle übrigen stehen unter CC BY-SA 4.0. Sie sind trotzdem alle enthalten - was
für welche Datei gilt, steht in der Datei selbst und ist maschinenlesbar:

```
teiHeader/fileDesc/publicationStmt/availability/licence/@target
```

Wer den Bestand kommerziell nutzen will, filtert darüber. Ein Skript, das
das Feld ignoriert und pauschal CC BY-SA annimmt, liegt bei diesen 22
Dateien falsch.

## Zitieren

Jedes Rezept hat eine stabile Adresse:

```
https://fyndling.de/rezepte/<id>/
https://fyndling.de/o:fyndling.<id>
```
Bevorzugt der persistente Bezeichner, er ueberlebt einen Umzug der Daten:

```
https://w3id.org/fyndling/<id>
```

Er handelt die Repraesentation aus: `Accept: text/html` fuehrt zur Seite,
`Accept: application/tei+xml` zur TEI-Datei.

Wo die Handschrift im CoReMA-Korpus erfasst ist, löst auch deren Kennung
auf: `https://fyndling.de/o:corema.<sigle>.<nr>`

Einzelne ganze Bücher liegen zusätzlich als eigener Datensatz mit DOI auf
Zenodo (CC BY 4.0, TEI-Datei, Klartext, Schema). Zum Zitieren des ganzen
Buchs diese DOI nehmen, sie führt immer zur neuesten Fassung:

- Dresdner Kochbuch, SLUB Mscr.Dresd.B.204: [doi:10.5281/zenodo.25392782](https://doi.org/10.5281/zenodo.25392782) (`tei/books/dresden_b204.xml`)
- Meißnisches Küchenbuch, BSB Cgm 4128 (1571): [doi:10.5281/zenodo.25394363](https://doi.org/10.5281/zenodo.25394363) (`tei/books/muenchner_cgm4128.xml`)
- Churer Kochbuch, Staatsarchiv Graubünden NH.2 (1559 ff.): [doi:10.5281/zenodo.25409324](https://doi.org/10.5281/zenodo.25409324) (`tei/books/churer_kochbuch.xml`)
- Frantz de Rontzier, Kunstbuch von mancherley Essen (Wolfenbüttel 1598): [doi:10.5281/zenodo.25409315](https://doi.org/10.5281/zenodo.25409315) (`tei/books/rontzier.xml`)
- Kochbuch aus Schwaben, Heidelberg UB Cod. Pal. germ. 555 (1565): [doi:10.5281/zenodo.25537961](https://doi.org/10.5281/zenodo.25537961) (`tei/books/cpg555.xml`)
- Kochbuch, Nürnberg (?), Heidelberg UB Cod. Pal. germ. 293 (um 1550): [doi:10.5281/zenodo.25770265](https://doi.org/10.5281/zenodo.25770265) (`tei/books/cpg293.xml`)

## Erzeugung

Dieses Repositorium wird generiert, nicht von Hand gepflegt. Änderungen am
Inhalt gehören in den Fyndling-Bestand, nicht hierher - ein Pull Request
auf eine XML-Datei würde beim nächsten Export überschrieben. Fehler bitte
als Issue melden.
