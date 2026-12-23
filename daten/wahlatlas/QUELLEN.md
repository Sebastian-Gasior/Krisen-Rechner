# Quellen des Wahlatlas / Sources of the Wahlatlas

Gilt für die Daten in den drei Ordnern unter `daten/wahlatlas/`. Jeder Ordner hat eine eigene Lizenzdatei (`LICENSE`). Je Quelle: was im Atlas steht, welche Änderungen vorgenommen wurden, Lizenz oder Bedingung und das Zitat in der Form, die die Quelle verlangt. Der Code in `wahlatlas.html` steht unter MIT, siehe `LICENSE` im Hauptordner.

Applies to the data in the three folders under `daten/wahlatlas/`. Each folder has its own licence file (`LICENSE`). For each source: what the atlas contains, what was changed, licence or condition, and the citation in the form the source asks for. The code in `wahlatlas.html` is licensed under MIT, see `LICENSE` in the main folder.

| Quelle / Source | Im Atlas / In the atlas | Änderungen / Changes | Lizenz / Licence |
|---|---|---|---|
| GERDA, `federal_cty_harm` (Commit 922cbc370faa, 21.12.2026) | `wahlen/wahlen.js`: Zweitstimmen und Wahlbeteiligung je Kreis bei den Bundestagswahlen 1990–2025, Kreisgrenzen von 2021 / list votes and turnout per district in the federal elections 1990–2025, district boundaries of 2021 | Anteile mal gültige Stimmen, auf ganze Stimmen gerundet; sieben Parteien, übrige als Sonstige; Grüne 2021 im Saarland mit dem Vermerk „keine Landesliste“ / shares times valid votes, rounded to whole votes; seven parties, the rest grouped as Other; Grüne 2021 in Saarland marked “no state list” | CC BY 4.0 |
| GERDA, `federal_muni_harm_21_first` (gleicher Stand / same version) | `wahlen/erststimmen.js`: Erststimmen je Kreis 1990–2025 und je Partei ein Kennzeichen, ob sie im ganzen Kreis, in einem Teil oder gar nicht mit einem Kandidaten antrat / constituency votes per district 1990–2025 and a marker per party for a candidate in the whole district, in part of it or not at all | von den Gemeinden zu Kreisen summiert und je Kreis gerundet; Gemeinden, die die Quelle bei einem Nachbarn zählt, entfallen; im Landkreis Leipzig 1994 eine Stimme nach dem Verfahren der größten Reste verschoben / added up from municipalities to districts and rounded per district; municipalities counted with a neighbour are left out; one vote in Landkreis Leipzig 1994 moved by the largest-remainder method | CC BY 4.0 |
| INKAR 2025, BBSR (Gebietsstand 31.12.2023) | `kreise/kreise.js`: 13 Größen je Kreis und Jahr, 1995–2024 / 13 figures per district and year | Auszug, Werte unverändert / extract, values unchanged | dl-de/by-2-0, © BBSR Bonn 2025 |
| Siedlungsstruktureller Kreistyp 2023, BBSR | `kreise/kreise.js`: Kreistyp je Kreis / settlement type per district | Auszug / extract | dl-de/by-2-0, © BBSR Bonn 2025 |
| BKG, VG2500 (Stand 31.12.2025) | `karte/karte.js`: Grenzen der 400 Kreise und 16 Länder / borders of the 400 districts and 16 states | auf 100 m gerastert und vereinfacht, Innenpunkt je Kreis berechnet, im Atlas eingefärbt / snapped to a 100 m grid and simplified, inner point per district computed, coloured in the atlas | dl-de/by-2-0, © BKG (2026) |
| Eigene Arbeit / own work | Flutkreise (Katastrophenfall nach Angaben der Behörden) und die Werte der Serie im Kasten „Was die Serie geprüft hat“, beides in `wahlatlas.html` / flood districts and the values of the series in the box “What the series tested”, both in `wahlatlas.html` | – | MIT wie die Seite / MIT like the page |

Nicht enthalten sind Umfragedaten zu einzelnen Menschen. Werte aus Umfragen nennt der Atlas nur im Wortlaut der Tabelle aus Teil 4 der Serie, mit Verweis auf den Artikel.

The atlas contains no survey data on individuals. Values from surveys appear only in the wording of the table from part 4 of the series, with a reference to the article.

## Bedingungen / Conditions

- **GERDA:** Namensnennung, Link auf die Lizenz, Änderungen kennzeichnen, keine Andeutung einer Billigung. / Attribution, link to the licence, changes marked, no suggestion of endorsement.
- **BBSR und BKG:** Quellenvermerk wie oben, bei Webseiten mit Link. / Source notice as above, with a link on websites.

## Zitate / Citations

- Heddesheimer, Vincent, Hanno Hilbig, Florian Sichart, and Andreas Wiedemann. 2025. “GERDA: The German Election Database”. Scientific Data 12: 618. https://doi.org/10.1038/s41597-025-04811-5. Data: https://www.german-elections.com/, CC BY 4.0.
- INKAR 2025, Bundesinstitut für Bau-, Stadt- und Raumforschung (BBSR), © BBSR Bonn 2025, Datenlizenz Deutschland – Namensnennung – Version 2.0, https://www.inkar.de/, https://www.bbsr.bund.de/
- © BKG (2026) dl-de/by-2-0, Datenquellen: https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/datenquellen_vg_nuts.pdf

## Rechenweg in Kürze / Calculation in brief

- Anteile sind Stimmen durch gültige Stimmen. Bund, Westen und Osten sind Summen der Stimmen aller Kreise, kein Mittel der Kreisanteile. Westen: Länder Schleswig-Holstein bis Saarland (324 Kreise), Osten: fünf ostdeutsche Länder mit Berlin (76 Kreise). / Shares are votes divided by valid votes. Country, West and East are sums of the votes of all districts, not averages of district shares. West: the states from Schleswig-Holstein to Saarland (324 districts); East: the five eastern states and Berlin (76 districts).
- Die stärkste Partei ergibt sich aus den Stimmen, nie aus gerundeten Anteilen. Einen Gleichstand an der Spitze gibt es in den Daten nicht. / The strongest party follows from the votes, never from rounded shares. There is no tie for first place in the data.
- Stimmensplitting ist der Zweitstimmenanteil minus den Erststimmenanteil. Gezeigt nur bei einem Kandidaten im ganzen Kreis und höchstens 1 % Abweichung der Wählenden beider Stimmen. / Split voting is the list vote share minus the constituency vote share, shown only where the party had a candidate in the whole district and the number of voters differs by at most 1% between the two votes.
- Die Stufen des Gelsenkirchener Wegs gelten nur für westdeutsche Kreise: Ein Kreis erreicht eine Stufe, wenn er in dem Jahr zu den schlechtesten zehn Prozent der 324 westdeutschen Kreise gehört. / The stages of the Gelsenkirchen path apply only to West German districts: a district reaches a stage when it is among the worst ten percent of the 324 West German districts in that year.
- Zusammenhänge sind Rangkorrelationen nach Spearman zwischen Gebieten, getrennt für Westen und Osten. Einen p-Wert nennt der Atlas nur für die Paare, die die Serie vorab festgelegt hat. / Relationships are Spearman rank correlations between areas, separately for West and East. The atlas gives a p-value only for the pairs the series fixed in advance.
- Die Bau- und Prüfskripte liegen nicht im Repo, weil sie Rohdaten lesen, die nicht ins Repo gehören. Die Seite prüft sich selbst unter `wahlatlas.html#selbsttest`. / The build and test scripts are not in the repository because they read raw data that does not belong there. The page tests itself at `wahlatlas.html#selbsttest`.
