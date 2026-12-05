# Überwachungen pro 100'000 Einwohner in der Schweiz (2018–2024)

Interaktives Tableau-Dashboard zu den Überwachungen im Post- und Fernmeldeverkehr in der Schweiz, normalisiert auf die Bevölkerung der Kantone. Individuelle Arbeit im Modul *Open Government Data with Tableau* (HSLU).

*English summary: An interactive Tableau dashboard showing telecom surveillance measures per 100,000 inhabitants for every Swiss canton and the federal authorities from 2018 to 2024. It is built from Swiss open government data and prepared with Tableau Prep.*

![Dashboard](docs/img/dashboard.png)

## Ziel

Das Dashboard gibt einen schnellen Überblick über Grössenordnungen, zeitliche Entwicklungen und kantonale Unterschiede bei den Überwachungen. Es ist für die explorative Nutzung gedacht, zum Beispiel im Datenjournalismus oder in der Verwaltungskommunikation. Über Ursachen oder rechtliche Hintergründe sagen die Visualisierungen nichts aus.

## Aufbau des Dashboards

| Element | Inhalt |
|---|---|
| **Zeitliche Entwicklung** (Line Chart) | Überwachungen pro 100'000 Einwohner pro Jahr, für alle Kantone und Bundesstellen |
| **Räumliche Verteilung** (Karte) | Summe über die gewählten Jahre, in vier Farbstufen (grün = tief, rot = hoch) |
| **Ranking** (Balkendiagramm) | Durchschnittliche jährliche Rate pro Kanton, absteigend sortiert |
| **Jahresfilter** | Mehrfachauswahl 2018–2024, wirkt auf alle drei Charts |

Ein Klick auf einen Kanton in der Karte oder im Ranking filtert die anderen Charts. Mit gedrückter Cmd- bzw. Ctrl-Taste lassen sich mehrere Kantone vergleichen. Die Tooltips zeigen Kanton, Jahr, die absolute Anzahl und die Rate pro 100'000 Einwohner.

## Zentrale Erkenntnisse

- Auch nach der Bevölkerungsnormalisierung bleiben deutliche Unterschiede zwischen den Kantonen (z. B. AR und GE).
- Einzelne Kantone schwanken über die Jahre stark (z. B. BL, NW und OW im Vergleich zu ZH).
- Die Bundesstellen haben vergleichsweise sehr tiefe Zahlen, auch absolut (z. B. NDB).

Die ausführliche Beschreibung mit Screenshots steht in [docs/Dokumentation_Dashboard.docx](docs/Dokumentation_Dashboard.docx).

## Datenquellen

| Datensatz | Herausgeber | Datei(en) |
|---|---|---|
| Statistiken Dienst Überwachung Post- und Fernmeldeverkehr (ÜPF) 2011–2023 | Dienst ÜPF, via [opendata.swiss](https://opendata.swiss) | `data/raw/Jahresstatistiken/` |
| Detaillierte Statistik 2024 der Überwachungen im Post- und Fernmeldeverkehr | Dienst ÜPF | `data/raw/Überwachungen 2024.csv` (bereits auf die Struktur des Haupt-Flows gebracht und mit Bevölkerungszahlen ergänzt) |
| Ständige und nichtständige Wohnbevölkerung nach Jahr, Kanton, … (STAT-TAB `px-x-0102010000_102`) | Bundesamt für Statistik (BFS) | `data/raw/Bevölkerung pro Kanton und Jahr.csv`, `data/raw/px-x-0102010000_102_20251111-115420.csv` |

Die Daten sind Open Government Data der Schweiz; bei einer Weiterverwendung ist die Quelle anzugeben.

## Repository-Struktur

```
├── dashboard/
│   └── Dashboard_Ueberwachungen_pro_100k_Einwohner.twbx   # fertiges Dashboard (Packaged Workbook)
├── prep/
│   ├── 00_Bevoelkerung_Normalisierungsfaktor.tfl           # Bevölkerung pro Kanton/Jahr + Normalisierungsfaktor
│   └── 01_Ueberwachungen_2012-2024_mit_Bevoelkerung.tfl    # Haupt-Flow: Jahresdateien vereinen, harmonisieren, joinen
├── data/
│   ├── raw/                  # Originaldaten (ÜPF-Jahresstatistiken, BFS-Bevölkerung)
│   ├── intermediate/         # Output von Flow 00, Input für Flow 01
│   └── output/               # Datenquelle des Dashboards (.hyper)
└── docs/
    ├── Dokumentation_Dashboard.docx
    └── img/
```

## Datenaufbereitung (Tableau Prep)

**Flow `00_Bevoelkerung_Normalisierungsfaktor.tfl`**
1. Lädt `Bevölkerung pro Kanton und Jahr.csv` (BFS).
2. Entfernt nicht benötigte Spalten, pivotiert nach Bevölkerungstyp und berechnet pro Kanton und Jahr die Gesamtbevölkerung = ständige + nichtständige Wohnbevölkerung.
3. Berechnet den **Normalisierungsfaktor** = 100'000 / Gesamtbevölkerung.
4. Output: `data/intermediate/Gesamtbevölkerung pro Jahr mit Normalisierungsfaktor.csv`

**Flow `01_Ueberwachungen_2012-2024_mit_Bevoelkerung.tfl`**
1. Lädt die Jahresstatistiken 2012–2023 (je ein Excel-Sheet bzw. eine CSV pro Jahr) und die Statistik 2024.
2. Harmonisiert Spaltennamen, Datentypen, Kantonsbezeichnungen und Überwachungsarten über alle Jahre und vereint sie in einer Tabelle (Union).
3. Teilt die Daten in **Kantone** und **Bundesstellen** auf:
   - Kantone werden über Kanton und Jahr mit der kantonalen Bevölkerung gejoint.
   - Bundesstellen (z. B. Bundesanwaltschaft, NDB, Militär) werden mit der Gesamtbevölkerung der Schweiz gejoint.
4. Vereint beide Teile wieder und schreibt den finalen Datensatz.
5. Im Dashboard werden nur die Jahre **2018–2024** verwendet, weil sich Zählweise und Deliktkategorien davor zu stark unterscheiden.

**Berechnung im Dashboard**

```
Überwachungen pro 100'000 Einwohner = Anzahl Überwachungen × Normalisierungsfaktor
```

## Nachbauen

1. Repository klonen oder als ZIP herunterladen.
2. **Nur ansehen:** `dashboard/Dashboard_Ueberwachungen_pro_100k_Einwohner.twbx` in Tableau Desktop, Tableau Public oder Tableau Reader öffnen. Die Daten sind im Packaged Workbook enthalten.
3. **Datenaufbereitung nachvollziehen:** Die Flows in Tableau Prep Builder öffnen. Die Eingabepfade in den Flows sind absolute Pfade vom ursprünglichen Rechner. Prep meldet deshalb fehlende Dateien. Für jeden Input-Schritt die Verbindung auf die entsprechende Datei in `data/raw/` bzw. `data/intermediate/` umlegen (die Dateinamen sind unverändert), danach den Output-Pfad anpassen und den Flow ausführen.
   - Reihenfolge: zuerst `00_…`, dann `01_…`.

## Tools

Tableau Prep Builder · Tableau Desktop

## Autor

Pascal Ingold, Hochschule Luzern (HSLU)
