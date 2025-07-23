## Einführung

### Was ist Wikalyzer?

Der Wikalyzer erlaubt es dem Benutzer, einen Begriff einzugeben, ruft automatisch den zugehörigen Wikipedia-Artikel über eine REST-API ab und analysiert den Artikeltext hinsichtlich verschiedener statistischer Merkmale. Zudem ist es möglich einen eigenen Text analysieren zu lassen.

Ziel des Projekts ist die Entwicklung einer plattformunabhängigen Anwendung zur Analyse von Wikipedia-Artikeln. Über eine benutzerfreundliche Oberfläche werden Artikel abgerufen, statistisch ausgewertet (u. a. Wortanzahl, Satzstruktur, Wortverteilung) und die Ergebnisse strukturiert dargestellt.

### Funktionen

- Eingabe eines Begriffs zur Artikelsuche
   - Suchfilter unterstützen bei der Suche
   - unterstützte Filter:
        - Artikel
        - Benutzer/Verfasser
        - Dateien/Bilder
- Suche eines Begriffes + Anzeige verwandter Wikipedia-Artikel
- Anzeige des Artikels + Analysefunktionen 
- Analyse des Textes:
  - Wortanzahl, Satzanzahl
  - Durchschnittliche Wort- und Satzlänge
  - Häufigkeitsanalyse (Top-Wörter)
  - Wortvielfalt
  - Lesedauer
  - Flesch-Wert
  - Längster Satz
- Übersichtliches Dashboard   
- Visualisierung der Wortverteilung per Diagramm
- Export der Analyse als .pdf


### Tech-Stack – Wikalyzer

#### Plattform & Runtime
- **.NET 8** – Moderne plattformübergreifende Runtime
- **Avalonia UI** – Cross-Plattform UI-Framework (MVVM, XAML-basiert)
- **MVVM Toolkit**

#### Web & APIs
- **Wikipedia REST API (rest_v1)**  
  - Endpunkte wie `/page/html/{title}` für Artikel-HTML  
  - Optional: Action API (`action=query`) für Suche und Vorschau
- **HttpClient** – Asynchrone Webkommunikation

#### Textverarbeitung & Analyse
- **Markdig** – Markdown-Parser (für Parsing & Formatierung)
- **Regex** – Text-Transformationen und Formatfilterung
- **Eigene `TextAnalyzer`-Klasse** – Berechnung von:
  - Wortanzahl, Satzstruktur, Lesbarkeitswerten
  - häufige Wörter, Wortvielfalt, Lesedauer etc.

#### UI & Darstellung
- **TextBlock-Rendering** – Dynamische Anzeige strukturierter Inhalte
- **ItemsControl** mit `RenderedBlocks` – Markdown → UI-Elemente
- **Farbliche Darstellung & Typografie** – Avalonia Styles (z. B. `FontWeight`, `Foreground`)

#### Test & Debug
- **Konsole für Logging** – Debug-Ausgaben zu HTTP, Parsing etc.
- **MVVM Commands** – Automatisch generiert durch `[RelayCommand]`

#### Datenquellen & Formate
- **Wikipedia-Artikel als HTML (Markdown transformiert)**
- **JSON-Datenverarbeitung** mit `System.Text.Json`

Das Projekt folgt einer klassischen MVVM-Architektur (Model-View-ViewModel) mit zusätzlicher Trennung für Services und Konvertierungen.

```plaintext
Wikalyzer/
├── Assets/           # Statische Dateien wie Bilder, Icons, Themes
├── Converters/       # IValueConverter für UI-Logik (z. B. bool → Visibility)
├── Models/           # Datenmodelle für Artikel, Suchergebnisse, Statistiken
├── Services/         # REST-API-Zugriffe, Parser, Datenbeschaffung
├── ViewModels/       # Reaktive ViewModel-Klassen (MVVM)
├── Views/            # Avalonia-UI-Definitionen (*.axaml)
├── App.axaml         # Globale Styles & App-Ressourcen
├── App.manifest      # Anwendungsmanifest (z. B. Icon, DPI, Rechte)
├── Program.cs        # Einstiegspunkt der App (Main-Methode)
├── ViewLocator.cs    # Bindet Views automatisch an zugehörige ViewModels

```

## Installation und Erste Schritte