# Krisen-Rechner

[Deutsche Fassung unten](#deutsch)

**Licences in brief:** The MIT licence covers only the code (`index.html`). The model data in `daten/modell/` is licensed under CC BY-SA 4.0. The map borders in `daten/karte/` are licensed under CC BY-NC-SA 4.0 and may therefore only be used non-commercially. The repository contains no war data from the Correlates of War project (COW); readers can load it themselves (see below).

The calculator belongs to part 2 of the series “Wenn Krisen sich bündeln” (When crises cluster). For 70 countries and every year from 1902 to 2015 it shows how likely an upheaval was in the following five years and whether one came. An upheaval is a change of the political system, a strong expansion or erosion of democracy, or an outbreak of internal violence such as a coup. The calculator shows what occurred together in history. It cannot tell whether crises cause upheavals, because a third factor can drive both. Nor does it predict whether an upheaval leads to more democracy, less democracy or violence.

## Open

- **In the browser:** https://sebastian-gasior.github.io/Krisen-Rechner/
- **Offline:** download the repository (Code → Download ZIP), unpack it and open `index.html`. No server is needed.
- **Language and display:** top right. English is the default, German via “Deutsch” or the address `index.html#sprache=de`. The choice is kept in your browser; light or dark initially follows your browser setting.
- **Self-test:** `index.html#selbsttest` checks the calculations and the interface in the browser and shows the result at the end of the page.

## Loading war data from COW

The information on wars comes from the Correlates of War project. Its terms of use do not allow passing the data on without written permission, which is why it is missing from this repository. Without it the calculator shows no value in world war years. It does not recognise other war years and treats them like peace years, which affects 285 of the 5,847 years with a value (4.9%). Land neighbours and the names of internal wars are missing. Accuracy, trend and same situations are shown with the values of the analysis.

With three freely available files the calculator works as in the analysis:

1. Download the files from correlatesofwar.org:
   - [Inter-StateWarData_v4.0.csv](https://correlatesofwar.org/wp-content/uploads/Inter-StateWarData_v4.0.csv)
   - [Intra-StateWarData_v4.1.csv](https://correlatesofwar.org/wp-content/uploads/Intra-StateWarData_v4.1.csv)
   - [DirectContiguity320.zip](https://correlatesofwar.org/wp-content/uploads/DirectContiguity320.zip)
2. In the notice at the top of the calculator, click “Choose files” and select the three files, together or one after another.
3. The calculator recognises each file by its checksum (SHA-256, see the table below), builds the war data from them and keeps only the result in your browser's storage (localStorage). Nothing is sent anywhere. “Remove war data” deletes it again. After a new version of the calculator the files have to be chosen once more.

| File | SHA-256 |
|---|---|
| Inter-StateWarData_v4.0.csv | `2535e30b145141c331a07d12d91e498ad8bdd3db32ba8d3bd88c4fda54817731` |
| Intra-StateWarData_v4.1.csv | `f699298571bd300b3cec5fd873e5fdbfe9b536a3704b0207edf0fc9414d4d963` |
| DirectContiguity320.zip | `f1be081934f353f395bb873093b695ea01d7dfcb48e89146bd984c45342ba17a` |

COW's terms of use apply to your download.

## Method

- **Upheaval:** change of regime type according to V-Dem, strong change of the democracy index, or outbreak of internal violence (coup, coup attempt, civil war, internal armed conflict). An upheaval counts only if no other event began in the three years before. Chains therefore count once.
- **Main model:** logistic regression with six types of crisis (banking crisis; economic slump of 3% or more, measured as output per person; inflation of 15% or more; epidemic or disaster, meaning at least 10 deaths per million inhabitants or one of the great influenza years; start of a sovereign default; government crisis), the regime type, an upheaval shortly before and a country's earlier upheavals. It learned from the peace years 1902 to 1975 and was tested on the years 1981 to 2015, which it did not know while learning. The test values (AUC, Brier) are shown in the calculator.
- **War model:** war years, the two years after them and the world war years are computed by a second model that also includes war and defeat. It needs the war data from COW.
- **Range:** the range given with each value shows how much the estimate varies when the countries are redrawn 1,000 times (95 of 100 re-estimates).
- **Prosperity and life expectancy** are shown for information only. The calculator does not use them.

## Limits

- The calculator does not decide questions of cause, see above. It does not predict the direction of an upheaval.
- The war model can hardly be tested on war years. From 1981 on there are only ten such years, and only the world war year is reliably elevated.
- War participations with fewer than 10 own battle deaths per million inhabitants count as peace. The threshold favours large countries: India's wars of 1962, 1965 and 1971 fall below it.
- COW counts a state as a war participant only from 1,000 deployed troops or 100 battle deaths.
- Internal conflicts are covered only until 2000, civil wars until 2006. The data ends in 2015.
- Names of violence and coups are matched by country and year. If another conflict runs in the same country, a name can be off, which is why the source is shown. Wars fought in another country in which the country took part are listed separately under “Involved in”.
- Two known deviations in the data chain stay as the analysis computed them: for Finland in 1940 the democracy index fell by exactly 0.100, the floating-point result lies just below, so the change does not count as an upheaval. Missing crisis data counts as “no crisis”. Recomputed with both corrections, the main model still passes the test with nearly the same values.
- Small islands are missing from the map, and the world map outside Europe is simplified.

## Sources

V-Dem v16 with the series it contains from Powell & Thyne, Haber & Menaldo, Brecke (Clio-Infra) and life expectancy, Reinhart-Rogoff, Maddison Project Database 2023, EM-DAT, Archigos 4.1, UCDP/PRIO, CShapes 2.0 and, only when readers load them, Correlates of War. Citations, licences and changes per source are listed in [daten/modell/QUELLEN.md](daten/modell/QUELLEN.md).

## Files and licences

| File | Content | Licence |
|---|---|---|
| `index.html` | interface, calculations, texts | MIT, see [LICENSE](LICENSE) |
| `daten/modell/modell.js` | model data: coefficients, re-estimates, regime type, crisis indicators, upheavals, names from Archigos and UCDP, prosperity, life expectancy, auxiliary data for rebuilding the war data | CC BY-SA 4.0, see [daten/modell/LICENSE](daten/modell/LICENSE) |
| `daten/karte/karte.js` | map borders after CShapes 2.0, simplified and projected | CC BY-NC-SA 4.0, see [daten/karte/LICENSE](daten/karte/LICENSE) |
| `vorschau.png` | preview image for links (Europe 1930), contains map borders after CShapes 2.0 | CC BY-NC-SA 4.0, like the map |

Build and test scripts are not part of the repository because they read raw data that may not be passed on.

---

## Deutsch

**Lizenzen in Kürze:** Die MIT-Lizenz gilt nur für den Code (`index.html`). Die Modelldaten in `daten/modell/` stehen unter CC BY-SA 4.0. Die Kartengrenzen in `daten/karte/` stehen unter CC BY-NC-SA 4.0 und dürfen deshalb nur nicht kommerziell genutzt werden. Kriegsdaten aus dem Projekt Correlates of War (COW) enthält das Repo nicht, Leser können sie selbst laden (siehe unten).

Der Rechner gehört zu Teil 2 der Serie „Wenn Krisen sich bündeln“. Er zeigt für 70 Länder und jedes Jahr von 1902 bis 2015, wie wahrscheinlich ein Umbruch in den fünf Jahren danach war und ob einer kam. Ein Umbruch ist ein Wechsel des politischen Systems, ein starker Aus- oder Abbau der Demokratie oder ein Ausbruch innerer Gewalt, etwa ein Putsch. Der Rechner zeigt, was in der Geschichte zusammen auftrat. Ob Krisen Umbrüche auslösen, kann er nicht entscheiden, denn ein dritter Umstand kann beides bewirken. Ob ein Umbruch zu mehr Demokratie, zu weniger oder zu Gewalt führt, sagt er nicht voraus.

### Öffnen

- **Im Browser:** https://sebastian-gasior.github.io/Krisen-Rechner/
- **Ohne Netz:** Repo herunterladen (Code → Download ZIP), entpacken und `index.html` öffnen. Ein Server ist nicht nötig.
- **Sprache und Darstellung:** oben rechts. Voreingestellt ist Englisch, Deutsch über „Deutsch“ oder die Adresse `index.html#sprache=de`. Die Wahl bleibt im Browser gespeichert, hell oder dunkel folgt anfangs der Einstellung des Browsers.
- **Selbsttest:** `index.html#selbsttest` prüft Rechnung und Oberfläche im Browser und zeigt das Ergebnis am Ende der Seite.

### Kriegsdaten aus COW laden

Die Angaben zu Kriegen stammen aus dem Projekt Correlates of War. Seine Nutzungsbedingungen erlauben nicht, die Daten ohne schriftliche Erlaubnis weiterzugeben. Deshalb fehlen sie in diesem Repo. Ohne sie zeigt der Rechner in Weltkriegsjahren keinen Wert. Andere Kriegsjahre erkennt er nicht und rechnet sie wie Friedensjahre, das betrifft 285 der 5.847 Jahre mit Wert (4,9 %). Landnachbarn und die Namen innerstaatlicher Kriege fehlen. Treffsicherheit, Verlauf und gleiche Lagen zeigt er mit den Werten der Analyse.

Mit drei frei erhältlichen Dateien rechnet der Rechner wie in der Analyse:

1. Die Dateien von correlatesofwar.org herunterladen:
   - [Inter-StateWarData_v4.0.csv](https://correlatesofwar.org/wp-content/uploads/Inter-StateWarData_v4.0.csv)
   - [Intra-StateWarData_v4.1.csv](https://correlatesofwar.org/wp-content/uploads/Intra-StateWarData_v4.1.csv)
   - [DirectContiguity320.zip](https://correlatesofwar.org/wp-content/uploads/DirectContiguity320.zip)
2. Im Hinweis oben im Rechner „Dateien wählen“ anklicken und die drei Dateien auswählen, zusammen oder nacheinander.
3. Der Rechner erkennt jede Datei an ihrer Prüfsumme, baut daraus die Kriegsdaten und speichert nur das Ergebnis im Speicher deines Browsers (localStorage). Nichts wird verschickt. Mit „Kriegsdaten entfernen“ ist es wieder gelöscht. Nach einer neuen Fassung des Rechners müssen die Dateien noch einmal gewählt werden.

| Datei | SHA-256 |
|---|---|
| Inter-StateWarData_v4.0.csv | `2535e30b145141c331a07d12d91e498ad8bdd3db32ba8d3bd88c4fda54817731` |
| Intra-StateWarData_v4.1.csv | `f699298571bd300b3cec5fd873e5fdbfe9b536a3704b0207edf0fc9414d4d963` |
| DirectContiguity320.zip | `f1be081934f353f395bb873093b695ea01d7dfcb48e89146bd984c45342ba17a` |

Für deinen Download gelten die Nutzungsbedingungen von COW.

### Methode

- **Umbruch:** Wechsel des Regimetyps nach V-Dem, starker Wandel des Demokratie-Index oder Ausbruch innerer Gewalt (Putsch, Putschversuch, Bürgerkrieg, innerer bewaffneter Konflikt). Ein Umbruch zählt nur, wenn in den drei Jahren davor kein anderes Ereignis begann. Ketten zählen so einmal.
- **Hauptmodell:** logistische Regression mit sechs Krisenarten (Bankenkrise; Wirtschaftseinbruch ab 3 %, gemessen an der Wirtschaftsleistung je Einwohner; Inflation ab 15 %; Seuche oder Katastrophe, also mindestens 10 Tote je Million Einwohner oder eines der großen Grippejahre; Beginn eines Staatsbankrotts; Regierungskrise), dem Regimetyp, einem Umbruch kurz davor und den früheren Umbrüchen eines Landes. Gelernt hat es aus den Friedensjahren 1902 bis 1975, geprüft wurde es an den Jahren 1981 bis 2015, die es beim Lernen nicht kannte. Die Prüfwerte (AUC, Brier) stehen im Rechner.
- **Kriegsmodell:** Kriegsjahre, die zwei Jahre danach und die Weltkriegsjahre rechnet ein zweites Modell, das zusätzlich Krieg und Niederlage einbezieht. Es braucht die Kriegsdaten aus COW.
- **Spanne:** Die Spanne zu jedem Wert zeigt, wie stark die Schätzung schwankt, wenn man die Länder 1.000-mal neu zieht (95 von 100 Neuschätzungen).
- **Wohlstand und Lebenserwartung** stehen nur zur Information da. Der Rechner nutzt sie nicht.

### Grenzen

- Über Ursachen entscheidet der Rechner nicht, siehe oben. Die Richtung eines Umbruchs sagt er nicht voraus.
- Das Kriegsmodell lässt sich an Kriegsjahren kaum prüfen. Ab 1981 gibt es nur zehn solche Jahre, gesichert erhöht ist nur das Weltkriegsjahr.
- Kriegsteilnahmen mit weniger als 10 eigenen Gefallenen je Million Einwohner zählen als Frieden. Die Schwelle begünstigt große Länder: Indiens Kriege 1962, 1965 und 1971 liegen darunter.
- COW zählt einen Staat erst ab 1.000 eingesetzten Soldaten oder 100 Gefallenen als Kriegsteilnehmer.
- Innere Konflikte sind nur bis 2000 erfasst, Bürgerkriege bis 2006. Die Daten enden 2015.
- Die Namen zu Gewalt und Putschen sind über Land und Jahr zugeordnet. Läuft im selben Land ein anderer Konflikt, kann ein Name danebenliegen. Deshalb steht die Quelle dabei. Kriege in einem anderen Land, an denen das Land beteiligt war, stehen getrennt unter „Beteiligt an“.
- Zwei bekannte Abweichungen der Datenkette bleiben so, wie die Analyse sie gerechnet hat: Bei Finnland 1940 fiel der Demokratie-Index um genau 0,100, die Rechnung mit Gleitkommazahlen liegt knapp darunter, der Wandel zählt deshalb nicht als Umbruch. Fehlende Krisendaten zählen als „keine Krise“. Nachgerechnet mit beiden Korrekturen besteht das Hauptmodell die Prüfung weiter, mit nahezu gleichen Werten.
- Kleine Inseln fehlen auf der Karte, die Weltkarte außerhalb Europas ist vereinfacht.

### Quellen

V-Dem v16 mit den darin enthaltenen Reihen von Powell & Thyne, Haber & Menaldo, Brecke (Clio-Infra) und der Lebenserwartung, Reinhart-Rogoff, Maddison Project Database 2023, EM-DAT, Archigos 4.1, UCDP/PRIO, CShapes 2.0 und, nur wenn Leser sie laden, Correlates of War. Zitate, Lizenzen und Änderungen je Quelle stehen in [daten/modell/QUELLEN.md](daten/modell/QUELLEN.md).

### Dateien und Lizenzen

| Datei | Inhalt | Lizenz |
|---|---|---|
| `index.html` | Oberfläche, Rechnung, Texte | MIT, siehe [LICENSE](LICENSE) |
| `daten/modell/modell.js` | Modelldaten: Koeffizienten, Neuschätzungen, Regimetyp, Krisenkennzeichen, Umbrüche, Namen aus Archigos und UCDP, Wohlstand, Lebenserwartung, Hilfsdaten für den Nachbau der Kriegsdaten | CC BY-SA 4.0, siehe [daten/modell/LICENSE](daten/modell/LICENSE) |
| `daten/karte/karte.js` | Kartengrenzen nach CShapes 2.0, vereinfacht und projiziert | CC BY-NC-SA 4.0, siehe [daten/karte/LICENSE](daten/karte/LICENSE) |
| `vorschau.png` | Vorschaubild für Links (Europa 1930), enthält Kartengrenzen nach CShapes 2.0 | CC BY-NC-SA 4.0 wie die Karte |

Bau- und Prüfskripte liegen nicht im Repo, weil sie Rohdaten lesen, die nicht weitergegeben werden dürfen.
