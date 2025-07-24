# Projektübersicht: Wikalyzer

## Ziel des Projekts

Dieses Programm erlaubt es dem Benutzer, einen Begriff einzugeben, ruft automatisch den zugehörigen Wikipedia-Artikel über eine REST-API ab und analysiert den Artikeltext hinsichtlich verschiedener statistischer Merkmale.

Ziel des Projekts ist die Entwicklung einer plattformunabhängigen Anwendung zur Analyse von Wikipedia-Artikeln.
Über eine benutzerfreundliche Oberfläche werden Artikel abgerufen, statistisch ausgewertet (u. a. Wortanzahl, Satzstruktur, Wortverteilung) und die Ergebnisse strukturiert dargestellt.

---

## Features

- Eingabe eines Begriffs zur Artikelsuche
- Zugriff auf die Wikipedia REST-API (Seitenzusammenfassung)
- Anzeige des Artikeltitels, der Zusammenfassung und des Links zur Seite
- Analyse des Textes:
  - Wortanzahl, Satzanzahl
  - Durchschnittliche Wort- und Satzlänge
  - Häufigkeitsanalyse (Top-Wörter)
  - Wortvielfalt
- Fehlerbehandlung bei nicht vorhandenen Artikeln

---

## Aufgabenverteilung im Team

### flx365 
- GUI-Erstellung mit Avalonia UI
- Benutzerinteraktion (Eingabe, Buttons, Ergebnisanzeige)
- Zugriff auf die Wikipedia REST API (`HttpClient`)
- Entwicklung der Textanalyse-Methoden (Statistik, Listen)
- Bereinigung und Vorverarbeitung des Textes
- Erstellung Seitennavigation

### DorGammler
- GUI-Erstellung mit Avalonia UI
- Benutzerinteraktion (Eingabe, Buttons, Ergebnisanzeige)
- Anzeige der Analyseergebnisse in der Oberfläche
- Erstellung Dashboard UI
- Integration Diagramm (LiveCharts/OxyPlot) im Dashboard
- 

---

## verwendete Bibliotheken

```csharp
using System.Net.Http;                    // API-Zugriffe
using System.Text.Json;                   // JSON-Verarbeitung
using System.Text.RegularExpressions;     // Textbereinigung & Satz-/Worttrennung
using System.Collections.Generic;         // Datenstrukturen (Listen, Dictionary)
using System.Linq;                        // Analyse und Aggregation
using Avalonia;                           // GUI (Avalonia UI Framework)
using Avalonia.Controls;                  // Oberflächenelemente
using CommunityToolkit.Mvvm.ComponentModel;
using Avalonia.Data.Converters;
using System.Globalization;
using Avalonia.Media.Imaging;
using System.IO;
using System.Text.Json;
using Markdig;
using HtmlAgilityPack;
