# Krisen-Rechner

[Deutsche Fassung unten](#deutsch)

**Licences in brief:** The MIT licence covers only the code (`index.html`). The model data in `daten/modell/` is licensed under CC BY-SA 4.0. The map borders in `daten/karte/` are licensed under CC BY-NC-SA 4.0 and may therefore only be used non-commercially. The repository contains no war data from the Correlates of War project (COW); readers can load it themselves (see below).

The calculator belongs to “Wenn Krisen sich bündeln” (When crises cluster), part 2 of a German series of four articles. For 70 countries and every year from 1902 to 2015 it shows how likely an upheaval was in the following five years and whether one came. An upheaval is a change of the political system, a strong expansion or erosion of democracy, or an outbreak of internal violence such as a coup. The calculator shows what occurred together in history. It cannot tell whether crises cause upheavals, because a third factor can drive both. Nor does it predict whether an upheaval leads to more democracy, less democracy or violence.

## Why this calculator exists

It started with a book. In *The Fourth Turning* (1997), William Strauss and Neil Howe describe a cycle in which the United States falls into a great crisis every 80 to 100 years. They expected the next one between 2005 and 2026. Since 2020 one shock has followed the next: a pandemic, Russia's war against Ukraine, a wave of inflation, a new war in the Middle East. At the same time, democracies are under pressure.

I read the book out of personal interest and wanted to know whether there is a pattern behind such events, tested with data and without assuming the book's four phases. One country is not enough for that, because large upheavals are rare. So I analysed crises and political upheavals in up to 70 countries from all regions of the world. The guiding question: when several crises come together, for example an economic crisis, a weak government and a disaster, does an upheaval follow more often than after a single crisis or none?

The results are in the four articles. The calculator makes the data of part 2 accessible: every country and year can be looked up, and you can try out what one crisis more or less would have changed in the model.

## Open

- **In the browser:** https://sebastian-gasior.github.io/Krisen-Rechner/
- **Offline:** download the repository (Code → Download ZIP), unpack it and open `index.html`. No server is needed.
- **Language and display:** top right. English is the default, German via “Deutsch” or the address `index.html#sprache=de`. The choice is kept in your browser; light or dark initially follows your browser setting.
- **Self-test:** `index.html#selbsttest` checks the calculations and the interface in the browser and shows the result at the end of the page.

## A tour of the calculator

The pictures show the version without war data: Germany in 1930, region Europe, light display. Click a picture to open it at full size.

### Controls

![Control bar with year, view, region, map symbols, language and display](bilder/controls.png)

Choose a year with the slider or the arrows, or let *Play* run through the years. *View* switches between the map and the tiles. *Region* and the + and − buttons set the section of the map; the mouse wheel or a double-click zooms, dragging moves it. *On the map* turns the symbols on and off: number of crises, upheavals in the five years after, prosperity level. Language and display are on the right. The bar stays at the top of the window while you scroll.

### Map and country

![Map of Europe in 1930 with Germany selected and the panel with its probability](bilder/map.png)

The colour shows how likely an upheaval was to begin within the next five years: petrol below the average of 25.8%, light grey around it, copper above. Hatched countries have no data or are not among the 70; grey ones had no leader of their own, such as colonies. The symbols show the number of crises, the direction of an upheaval in the five years after (more democracy, less democracy, violence) and the prosperity level as a battery. Click a country to select it. The panel on the right gives its leader at the end of the year, the probability and the range of the estimate. *All symbols and patterns* below the map explains every sign.

### Tiles

![Tile view with all 70 countries](bilder/tiles.png)

All 70 countries as tiles of equal size, arranged roughly by geography, so that small countries are as easy to read as large ones. Each tile shows the country code, the probability, the regime type (CA closed autocracy, EA electoral autocracy, ED electoral democracy, LD liberal democracy), the number of crises and the prosperity level. A dash means no value for that year, n/a means no data.

### What happened next

<a href="bilder/box-what-happened-next.png"><img src="bilder/box-what-happened-next.png" width="356" alt="Box What happened next"></a>

The prediction for a year refers to the five years after it. This box shows what actually happened then: the kind of upheaval, its trigger and, for violence, the names of conflicts with their source. Here Germany 1933: less democracy, from electoral democracy to electoral autocracy.

### What if?

<a href="bilder/box-what-if.png"><img src="bilder/box-what-if.png" width="357" alt="Box What if? with regime type, crises and history"></a>

Add or remove crises, change the regime type or the history. The value in the panel on the right then shows what the model expects. A change applies only to the selected country and year; *Reset all scenarios* undoes every change. In years without a value the controls are locked.

### Same situation in history

<a href="bilder/box-same-situation.png"><img src="bilder/box-same-situation.png" width="356" alt="Box Same situation in history"></a>

How often was exactly this situation followed by an upheaval within five years, from 1902 to 2015? Same means the same regime type, the same crises and the same history of upheavals. For Germany in 1930: 12 years, 33.3% of them followed by an upheaval.

### Prosperity and life expectancy

<a href="bilder/box-prosperity.png"><img src="bilder/box-prosperity.png" width="445" alt="Box Prosperity and life expectancy"></a>

Output per person and life expectancy in the selected year, each with a level from 1 to 5 compared with the other countries, and how often an upheaval followed at that level in the past. For information only, the calculator does not use these values.

### Neighbouring countries

The fifth box lists the crises of the countries that share a land border. The neighbours come from the COW war data and appear once the three files are loaded (see below).

### In hindsight

![1930 in hindsight: what happened and what the model expected, two maps](bilder/hindsight.png)

Two maps of the same section: on the left what happened in the five years after the selected year, on the right what the model had expected. Changes from *What if?* are not included.

### Over time

![Europe: share of countries with an upheaval and the probability expected by the model, 1902 to 2015](bilder/region-over-time.png)

For the selected region: the share of countries in which an upheaval began within five years, by direction, and the mean probability the model expected. The brackets mark the years the model learned from (1902–1975) and the test years it had not seen (1981–2015).

![Germany: probability year by year and actual upheavals](bilder/country-over-time.png)

For the selected country: the probability year by year and the upheavals that actually happened. The bar on the axis marks the five years after the selected year.

![Germany: output per person and life expectancy with the five levels](bilder/prosperity-life-expectancy.png)

Output per person and life expectancy of the selected country, with the boundaries of the five levels as dashed lines. In every chart the mouse pointer shows the values of a year, and a click selects it.

### Dark display

![Map of Europe in the dark display](bilder/dark.png)

The same view in the dark display, with colours adapted to the dark background.

At the end of the page the calculator explains how well it predicts, what it cannot do and which sources it uses.

## Loading war data from COW

The information on wars comes from the Correlates of War project. Its terms of use do not allow passing the data on without written permission, which is why it is missing from this repository. Without it the calculator shows no value in world war years. It does not recognise other war years and treats them like peace years, which affects 285 of the 5,847 years with a value (4.9%). Land neighbours and the names of internal wars are missing. Accuracy, trend and same situations are shown with the values of the analysis.

![Notice in the calculator without war data, with the button to choose the files](bilder/war-data.png)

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

## Data used and why

The aim was to test the idea of clustering crises with data that others collected for their own purposes, and with definitions that were fixed before the first test. Strauss and Howe drew their phases from the same history they use as evidence; fixing the definitions in advance avoids that weakness. The main model was then checked on years it had not seen while learning (see Method).

The 70 countries are all countries in the crisis data of Reinhart and Rogoff that V-Dem and Maddison also cover. The first rounds of the analysis covered 15 countries, 14 in Western Europe plus the USA. There the link depended mainly on the world wars, and outside the wars there were too few upheavals to test it. That is why the analysis covers all regions of the world.

| Data | What it provides | Used for |
|---|---|---|
| V-Dem v16 (Varieties of Democracy) | regime type and democracy index for every year; coups and coup attempts (Powell & Thyne), civil wars (Haber & Menaldo), internal armed conflicts (Brecke via Clio-Infra); life expectancy (UN Population Division via Gapminder) | defining what counts as an upheaval, with one consistent coding for all countries since 1900 |
| Reinhart-Rogoff, Global Crises Data by Country | banking crises, inflation, sovereign defaults | the money crises for 70 countries over the whole period; the file also sets the list of countries. Defaults stand for the bankrupt state that Dalio and Turchin see as a warning sign |
| Maddison Project Database 2023 | output per person, population | economic slumps of 3% or more, the prosperity levels and the population for crises per million inhabitants |
| EM-DAT | deaths from natural and technological disasters | the crisis “epidemic or disaster”: at least 10 deaths per million inhabitants. The influenza years 1918, 1919, 1957 and 1968 are added because EM-DAT does not list them |
| Archigos 4.1 | the leaders of each country with the start and end of their time in office | government crises (at least two regular changes of leader in one year), whether a country had a leader of its own, names in coups |
| Correlates of War (only if you load the files) | wars between states, internal wars, land borders | war years go to the war model; names of internal wars and the land neighbours |
| UCDP/PRIO Armed Conflict Dataset v26.1 | armed conflicts since 1946 | names of internal conflicts |
| CShapes 2.0 | state borders for every year | the map shows the borders of the selected year |

Citations, licences and changes per source are listed under Sources.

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
| `bilder/` | screenshots for this README, contain map borders after CShapes 2.0 | CC BY-NC-SA 4.0, like the map |

Build and test scripts are not part of the repository because they read raw data that may not be passed on.

---

## Deutsch

**Lizenzen in Kürze:** Die MIT-Lizenz gilt nur für den Code (`index.html`). Die Modelldaten in `daten/modell/` stehen unter CC BY-SA 4.0. Die Kartengrenzen in `daten/karte/` stehen unter CC BY-NC-SA 4.0 und dürfen deshalb nur nicht kommerziell genutzt werden. Kriegsdaten aus dem Projekt Correlates of War (COW) enthält das Repo nicht, Leser können sie selbst laden (siehe unten).

Der Rechner gehört zu „Wenn Krisen sich bündeln“, Teil 2 einer Serie aus vier Artikeln. Er zeigt für 70 Länder und jedes Jahr von 1902 bis 2015, wie wahrscheinlich ein Umbruch in den fünf Jahren danach war und ob einer kam. Ein Umbruch ist ein Wechsel des politischen Systems, ein starker Aus- oder Abbau der Demokratie oder ein Ausbruch innerer Gewalt, etwa ein Putsch. Der Rechner zeigt, was in der Geschichte zusammen auftrat. Ob Krisen Umbrüche auslösen, kann er nicht entscheiden, denn ein dritter Umstand kann beides bewirken. Ob ein Umbruch zu mehr Demokratie, zu weniger oder zu Gewalt führt, sagt er nicht voraus.

### Warum es den Rechner gibt

Den Anstoß gab ein Buch. In *The Fourth Turning* (1997) beschreiben William Strauss und Neil Howe einen Kreislauf, nach dem die USA alle 80 bis 100 Jahre in eine große Krise geraten. Die nächste erwarteten sie zwischen 2005 und 2026. Seit 2020 folgt eine Erschütterung auf die nächste: eine Pandemie, Russlands Krieg gegen die Ukraine, eine Welle der Inflation, ein neuer Krieg im Nahen Osten. Zugleich geraten Demokratien unter Druck.

Ich habe das Buch aus privatem Interesse gelesen und wollte wissen, ob hinter solchen Ereignissen ein Muster steckt, geprüft mit Daten und ohne die vier Phasen des Buchs vorauszusetzen. Ein einzelnes Land reicht dafür nicht, große Umbrüche sind zu selten. Deshalb habe ich Krisen und politische Umbrüche in bis zu 70 Ländern aller Weltregionen ausgewertet. Die Leitfrage: Folgt auf mehrere gleichzeitige Krisen, etwa eine Wirtschaftskrise, eine schwache Regierung und eine Katastrophe, öfter ein Umbruch als auf eine einzelne Krise oder auf keine?

Die Ergebnisse stehen in den vier Artikeln. Der Rechner macht die Daten von Teil 2 zugänglich: Jedes Land und jedes Jahr lässt sich nachsehen, und man kann ausprobieren, was eine Krise mehr oder weniger im Modell geändert hätte.

Bilder des Rechners mit Erklärungen stehen oben im englischen Teil, Abschnitt [A tour of the calculator](#a-tour-of-the-calculator).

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

### Verwendete Daten und warum

Ziel war, die Idee gebündelter Krisen mit Daten zu prüfen, die andere für eigene Zwecke gesammelt haben, und mit Definitionen, die vor dem ersten Test feststanden. Strauss und Howe haben ihre Phasen aus derselben Geschichte gewonnen, die ihnen als Beleg dient. Feste Definitionen vorab vermeiden diese Schwäche. Geprüft wurde das Hauptmodell danach an Jahren, die es beim Lernen nicht kannte (siehe Methode).

Die 70 Länder sind alle Länder der Krisendaten von Reinhart und Rogoff, die auch V-Dem und Maddison führen. Die ersten Runden der Auswertung umfassten 15 Länder, 14 aus Westeuropa und die USA. Dort hing der Zusammenhang vor allem an den Weltkriegen, und ohne Krieg gab es zu wenige Umbrüche für eine Prüfung. Deshalb deckt die Auswertung alle Weltregionen ab.

| Daten | Was sie liefern | Wofür |
|---|---|---|
| V-Dem v16 (Varieties of Democracy) | Regimetyp und Demokratie-Index für jedes Jahr; Putsche und Putschversuche (Powell & Thyne), Bürgerkriege (Haber & Menaldo), innere bewaffnete Konflikte (Brecke über Clio-Infra); Lebenserwartung (UN Population Division über Gapminder) | legt fest, was als Umbruch zählt, einheitlich kodiert für alle Länder seit 1900 |
| Reinhart-Rogoff, Global Crises Data by Country | Bankenkrisen, Inflation, Staatsbankrotte | die Geldkrisen für 70 Länder über den ganzen Zeitraum; die Datei bestimmt auch die Länderliste. Staatsbankrotte stehen für den bankrotten Staat, den Dalio und Turchin als Warnzeichen sehen |
| Maddison Project Database 2023 | Wirtschaftsleistung je Einwohner, Bevölkerung | Wirtschaftseinbrüche ab 3 %, die Wohlstandsstufen und die Bevölkerung für Krisen je Million Einwohner |
| EM-DAT | Tote durch Natur- und technische Katastrophen | die Krise „Seuche oder Katastrophe“: mindestens 10 Tote je Million Einwohner. Die Grippejahre 1918, 1919, 1957 und 1968 kommen hinzu, weil EM-DAT sie nicht führt |
| Archigos 4.1 | die Führung jedes Landes mit Beginn und Ende der Amtszeit | Regierungskrisen (mindestens zwei reguläre Wechsel an der Spitze in einem Jahr), ob ein Land eine eigene Führung hatte, Namen bei Putschen |
| Correlates of War (nur wenn du die Dateien lädst) | Kriege zwischen Staaten, innerstaatliche Kriege, Landgrenzen | Kriegsjahre gehen an das Kriegsmodell; Namen innerstaatlicher Kriege und die Landnachbarn |
| UCDP/PRIO Armed Conflict Dataset v26.1 | bewaffnete Konflikte seit 1946 | Namen innerer Konflikte |
| CShapes 2.0 | Staatsgrenzen für jedes Jahr | die Karte zeigt die Grenzen des gewählten Jahres |

Zitate, Lizenzen und Änderungen je Quelle stehen unter Quellen.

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
| `bilder/` | Bildschirmfotos für dieses README, enthalten Kartengrenzen nach CShapes 2.0 | CC BY-NC-SA 4.0 wie die Karte |

Bau- und Prüfskripte liegen nicht im Repo, weil sie Rohdaten lesen, die nicht weitergegeben werden dürfen.
