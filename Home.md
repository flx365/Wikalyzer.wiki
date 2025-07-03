# Planung

# Projektübersicht: Wikalyzer – Wikipedia-Analyse mit C#

## Ziel des Projekts

Dieses Programm erlaubt es dem Benutzer, einen Begriff einzugeben, ruft automatisch den zugehörigen Wikipedia-Artikel über eine REST-API ab und analysiert den Artikeltext hinsichtlich verschiedener statistischer Merkmale.

Ziel des Projekts ist die Entwicklung einer plattformunabhängigen Anwendung zur Analyse von Wikipedia-Artikeln.
Über eine benutzerfreundliche Oberfläche werden Artikel abgerufen, statistisch ausgewertet (u. a. Wortanzahl, Satzstruktur, Wortverteilung) und die Ergebnisse strukturiert dargestellt.

---

## Hauptfunktionen

- Eingabe eines Begriffs zur Artikelsuche
- Zugriff auf die Wikipedia REST-API (Seitenzusammenfassung)
- Anzeige des Artikeltitels, der Zusammenfassung und des Links zur Seite
- Analyse des Textes:
  - Wortanzahl, Satzanzahl
  - Durchschnittliche Wort- und Satzlänge
  - Häufigkeitsanalyse (Top-Wörter)
  - Wortvielfalt
- Fehlerbehandlung bei nicht vorhandenen Artikeln
- (Optional) Visualisierung der Wortverteilung per Diagramm
- (Optional) Export der Analyse als `.txt` oder `.json`

---

## Team und Aufgabenverteilung

### Person A
- Zugriff auf die Wikipedia REST API (`HttpClient`)
- Extraktion und Verarbeitung des JSON-Textes (`System.Text.Json`)
- Entwicklung der Textanalyse-Methoden (Statistik, Listen)
- Bereinigung und Vorverarbeitung des Textes (Regex)

### Person B
- GUI-Erstellung mit Avalonia UI
- Benutzerinteraktion (Eingabe, Buttons, Ergebnisanzeige)
- Anzeige der Analyseergebnisse in der Oberfläche
- Integration einfacher Diagramme (LiveCharts/OxyPlot)

---

## vorraussichtlich verwendete Bibliotheken

```csharp
using System.Net.Http;                    // API-Zugriffe
using System.Text.Json;                   // JSON-Verarbeitung
using System.Text.RegularExpressions;     // Textbereinigung & Satz-/Worttrennung
using System.Collections.Generic;         // Datenstrukturen (Listen, Dictionary)
using System.Linq;                        // Analyse und Aggregation
using Avalonia;                           // GUI (Avalonia UI Framework)
using Avalonia.Controls;                  // Oberflächenelemente
using LiveChartsCore;                     // (Optional) Diagramme
using System.IO;                          // (Optional) Export
