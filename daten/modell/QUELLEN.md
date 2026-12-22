# Quellen der Modelldaten / Sources of the model data

Gilt für `modell.js` in diesem Ordner (Lizenz CC BY-SA 4.0, siehe `LICENSE`) und für die Kartengrenzen in `../karte/karte.js` (CC BY-NC-SA 4.0). Je Quelle: was im Rechner steht, welche Änderungen vorgenommen wurden, Lizenz oder Bedingung und das Zitat in der Form, die die Quelle verlangt.

Applies to `modell.js` in this folder (licence CC BY-SA 4.0, see `LICENSE`) and to the map borders in `../karte/karte.js` (CC BY-NC-SA 4.0). For each source: what the calculator contains, what was changed, licence or condition, and the citation in the form the source asks for.

| Quelle / Source | Im Rechner / In the calculator | Änderung / Change | Lizenz / Licence |
|---|---|---|---|
| V-Dem v16 | Regimetyp (`v2x_regime`) je Länderjahr, Lebenserwartung (`e_pelifeex`, UN Population Division über Gapminder), COW-Ländercodes (`COWcode`) zur Zuordnung geladener COW-Dateien / regime type per country-year, life expectancy, COW country codes for matching loaded COW files | Auszug; daraus abgeleitet Umbrüche, Auslöser, Ausgang, Sperre, Vorgeschichte, Stufen / excerpt; upheavals, triggers, outcome, lock-out, history and levels derived from it | CC BY-SA 4.0 |
| Powell & Thyne, Haber & Menaldo, Brecke (Clio-Infra), jeweils in V-Dem v16 / each in V-Dem v16 | Auslöser Putsch und Putschversuch, Bürgerkrieg, innerer bewaffneter Konflikt / triggers coup and coup attempt, civil war, internal armed conflict | abgeleitete Kennzeichen / derived indicators | keine eigene Lizenz, Zitat erbeten / no licence, citation requested |
| Reinhart-Rogoff, Global Crises Data (Stand 23.09.2016) | Bankenkrise, Inflation ab 15 %, Staatsbankrott / banking crisis, inflation of 15% or more, sovereign default | abgeleitete Kennzeichen / derived indicators | keine Lizenz, Zitat / no licence, citation |
| Maddison Project Database 2023 | Wirtschaftsleistung je Einwohner, Kennzeichen Einbruch (−3 %), Bevölkerung 1898–2020 als Nenner für Tote je Million / GDP per capita, contraction indicator (−3%), population 1898–2020 as denominator for deaths per million | Auszug, abgeleitete Kennzeichen und Stufen / excerpt, derived indicators and levels | CC BY 4.0 |
| EM-DAT (abgerufen am 2026-12-13 / accessed 2026-12-13) | Kennzeichen Katastrophe: mindestens 10 Tote je Million Einwohner / disaster indicator: at least 10 deaths per million inhabitants | nur das abgeleitete Kennzeichen, keine Ereignisse, keine Totenzahlen / derived indicator only, no events, no death tolls | Lizenzvertrag von EM-DAT, keine Weitergabe der Datenbank / EM-DAT licence agreement, the database is not passed on |
| Archigos 4.1 | Regierungschef am 31.12. je Länderjahr, Regierungskrise, Namen mit Datum bei Putschen und Putschversuchen / leader on 31 December per country-year, government crisis, names with dates for coups and coup attempts | Auszug, abgeleitet / excerpt, derived | keine Lizenz, Zitat erbeten / no licence, citation requested |
| UCDP/PRIO Armed Conflict Dataset v26.1 | Konfliktnamen (Gegenseite und Gebiet) / conflict names (opposing side and territory) | Auszug / excerpt | CC BY 4.0 |
| CShapes 2.0 | Grenzen, Hauptstädte, Staatsnamen, Gültigkeitsdaten in `../karte/karte.js` / borders, capitals, state names, validity dates | vereinfacht und projiziert / simplified and projected | CC BY-NC-SA 4.0, © ETH Zürich |
| Eigene Arbeit / own work | Seuchenjahre 1918, 1919, 1957, 1968; Koeffizienten und Neuschätzungen; Wahrscheinlichkeiten; deutsche Ländernamen; Kachelplan / pandemic years; coefficients and re-estimates; probabilities; German country names; tile layout | – | CC BY-SA 4.0 (die deutschen Kriegsnamen stehen in `index.html`, MIT / the German war names are part of `index.html`, MIT) |
| Correlates of War | **nicht enthalten.** Leser laden die drei Dateien selbst, der Rechner rechnet sie nur in ihrem Browser um / **not included.** Readers load the three files themselves; the calculator converts them only in their browser | – | Nutzungsbedingungen von COW / COW terms of use |

## Zitate / Citations

- Coppedge, Michael, John Gerring, Carl Henrik Knutsen, Staffan I. Lindberg, Jan Teorell et al. 2026. “V-Dem Country-Year Dataset v16”. Varieties of Democracy (V-Dem) Project. https://doi.org/10.23696/vdemds26
- Powell, Jonathan M., and Clayton L. Thyne. 2011. “Global Instances of Coups from 1950 to 2010: A New Dataset”. Journal of Peace Research 48 (2): 249–259.
- Haber, Stephen, and Victor Menaldo. 2011. “Do Natural Resources Fuel Authoritarianism? A Reappraisal of the Resource Curse”. American Political Science Review 105 (1): 1–26.
- Brecke, Peter. 2001. “The Long-Term Patterns of Violent Conflict in Different Regions of the World”. Uppsala Conflict Data Conference. Data via Clio-Infra.
- Reinhart, Carmen M., and Kenneth S. Rogoff. 2009. This Time Is Different. Princeton University Press. Data: Global Crises Data by Country, Harvard Business School, Behavioral Finance & Financial Stability, as of 23 September 2016.
- Bolt, Jutta, and Jan Luiten van Zanden. 2024. “Maddison style estimates of the evolution of the world economy: A new 2023 update”. Journal of Economic Surveys, 1–41. https://doi.org/10.1111/joes.12618
- Emergency Events Database (EM-DAT), UCLouvain / CRED, Brussels, Belgium, accessed 2026-12-13, https://www.emdat.be/
- Goemans, Henk E., Kristian Skrede Gleditsch, and Giacomo Chiozza. 2009. “Introducing Archigos: A Dataset of Political Leaders”. Journal of Peace Research 46 (2): 269–283. Archigos version 4.1 (1 March 2016).
- Davies, Shawn, Therése Pettersson, and Magnus Öberg. 2026. “Organized violence 1989–2025, and violent political protests”. Journal of Peace Research. https://doi.org/10.1093/jopres/xjag046
- Gleditsch, Nils Petter, Peter Wallensteen, Mikael Eriksson, Margareta Sollenberg, and Håvard Strand. 2002. “Armed Conflict 1946–2001: A New Dataset”. Journal of Peace Research 39 (5).
- Schvitz, Guy, Seraina Rüegger, Luc Girardin, Lars-Erik Cederman, Nils Weidmann, and Kristian Skrede Gleditsch. 2022. “Mapping The International System, 1886–2017: The CShapes 2.0 Dataset”. Journal of Conflict Resolution 66 (1): 144–161. © 2023 ETH Zürich.

Wer die Kriegsdaten lädt, zitiert außerdem / Readers who load the war data also cite:

- Sarkees, Meredith Reid, and Frank Wayman. 2010. Resort to War: 1816–2007. Washington DC: CQ Press (COW Inter-State War Data v4.0, Intra-State War Data v4.1).
- Correlates of War Project. Direct Contiguity Data, 1816–2016. Version 3.2. Stinnett, Douglas M., Jaroslav Tir, Philip Schafer, Paul F. Diehl, and Charles Gochman. 2002. “The Correlates of War Project Direct Contiguity Data, Version 3”. Conflict Management and Peace Science 19 (2): 58–66.
