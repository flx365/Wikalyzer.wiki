# Einführung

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
- Export der Analyse als .pdf


### Tech-Stack 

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

# Installation


### Voraussetzungen

| Komponente       | Beschreibung                                 |
|------------------|----------------------------------------------|
| .NET SDK         | **Version 8.0**                              |
| Git              | Für das Klonen des Repositories (optional)   |
| OS               | Windows, Linux                               |
| IDE              | Empfohlen: JetBrains Rider oder VS Code      |


> Prüfe die Installation per Konsole:
>
> ```bash
> dotnet --version
> git --version
> ```

---

## IDE-Vorbereitung & Avalonia-Unterstützung

### Avalonia in **JetBrains Rider**
- [Avalonia Extension für Rider installieren](https://plugins.jetbrains.com/plugin/14839-avalonia-support)
- Öffne das Projekt (`File → Open`) und Rider erkennt `.axaml` automatisch
- Für XAML-Preview: Tools → Avalonia → Show Preview Window
- Plattform: **Windows, Linux, macOS**

### Avalonia in **Visual Studio (Windows)**

1. Installiere Visual Studio 2022 oder neuer
2. Füge das **Avalonia Extension Pack** hinzu:
   - [Avalonia for Visual Studio](https://marketplace.visualstudio.com/items?itemName=AvaloniaTeam.AvaloniaforVisualStudio)
3. Öffne die `.sln`-Datei des Projekts

### Avalonia in **Visual Studio Code (Cross-Plattform)**

1. VS Code installieren
2. C# Dev Kit & Roslyn-Omnisharp:
   - [C# Extension (by Microsoft)](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)
3. Avalonia Preview optional über:
   - [Avalonia for VS Code (community)](https://marketplace.visualstudio.com/items?itemName=AvaloniaTeam.avalonia-vscode)

> Tipp: Für Vorschau `dotnet watch` oder Rider verwenden. Avalonia Preview ist in VS Code eingeschränkt.

---

``` bash
# Klone das Repository
git clone .....
cd Wikalyzer

# Abhängigkeiten wiederherstellen
dotnet restore

# Anwendung starten
dotnet run

```
# Erste Schritte und Einführung in das UI

# Dashboard-Ansicht

<img width="1416" height="735" alt="image" src="https://github.com/user-attachments/assets/7349fa89-1da6-46e4-93cf-27730bb15f7d" />

## Layout

### 1. Sidebar (links)
- Hamburger‑Icon zum Ein‑/Ausklappen
- Navigationspunkte:
  1. **Dashboard** (aktuell aktiv)
  2. **Online‑Suche**
  3. **Text analysieren** (Offline‑Suche)

### 2. Hauptbereich

#### a) Titel
- **Dashboard** groß oben links

#### b) KPI‑Cards
- **Offline‑Analysen**: Anzahl bisheriger Offline‑Analysen (z. B. „22“)
- **Online‑Suchen**: Anzahl bisheriger Online‑Suchen (z. B. „27“)
- **Letzte Analyse**: Datum & Uhrzeit der letzten Analyse (z. B. „24.07.2025 08:22“)

#### c) Tortendiagramm “Suche‑Verhältnis”
- Zeigt prozentuales Verhältnis von Online‑ (gelb) zu Offline‑Analysen (grün), z. B. 55 % Online vs. 45 % Offline

#### d) Verlaufsliste
- **Letzte Offline‑Analysen** (linke Liste)  
  - Einträge enthalten z. B. „Offline: 177 Wörter“ plus Text‑Auszug  
- **Letzte Online‑Suchen** (rechte Liste)  
  - Einträge enthalten z. B. „Online: Amerika“ plus Artikel‑Summary

#### e) Schnellzugriff‑Buttons
- **Offline‑Suche starten** (blauer Button)  
- **Online‑Suche starten** (gelber Button)

---

## Interaktionen

- **Sidebar**: Klick auf Einträge wechselt zwischen Dashboard, Online‑Suche und Offline‑Suche.
- **Scrollen** in den Verlauf-Listen zeigt ältere Einträge.
- **Tortendiagramm** aktualisiert sich automatisch bei neuen Analysen.
- **Buttons** unten springen direkt zur jeweiligen Suchfunktion:
  - „Offline‑Suche starten“ → Textanalyseseite
  - „Online‑Suche starten“ → Wikipedia‑Suchseite

# Online‑Suche Ansicht

<img width="1413" height="739" alt="image" src="https://github.com/user-attachments/assets/29e047ca-bee2-4041-82f4-38d39dd781a5" />

<img width="1405" height="724" alt="image" src="https://github.com/user-attachments/assets/5e378f57-4ae4-43cc-92fe-0b25683333f9" />

<img width="988" height="714" alt="image" src="https://github.com/user-attachments/assets/2b09e04b-e331-40c0-a58b-9f06fa4e5776" />

## Layout

### 1. Sidebar (links)
- Hamburger-Icon zum Öffnen/Schließen des Menüs
- Navigationspunkte:
  - **Dashboard**
  - **Online‑Suche** (aktuell aktiv)
  - **Text analysieren** (Offline‑Suche)

### 2. Kopfbereich
- **Titel** „Online‑Suche“ zentriert oben
- **Namespace‑Filter** (ComboBox „Artikel“, „Benutzer“, „Datei/Bild“, „Alle“)
- **Suchfeld** (TextBox mit grauem Platzhalter „Begriff eingeben…“)
- **Suchen‑Button** (hellblau)
- **Ladebalken** (ProgressBar), der während der Suche erscheint

### 3. Ergebnisbereich
- Großer, leerer Bereich („ListBox“) – hier erscheinen nach Klick auf **Suchen** die Treffer:
  - Jeder Eintrag zeigt ein Vorschaubild (sofern verfügbar), den Artikeltitel und einen kurzen Auszug.
- **Double‑Tap** auf einen Eintrag:
  1. Öffnet das zugehörige Artikel‑Fenster.
  2. Lädt und zeigt den kompletten Artikeltext.
  3. Fährt automatisch mit einer Analyse fort.

## Interaktionen

1. **Namespace wechseln**  
   Wähle oben links im Dropdown den gewünschten Bereich (Artikel, Benutzer etc.).

2. **Suchbegriff eingeben**  
   Tippe in das Textfeld und drücke **Enter** oder klicke auf **Suchen**.

3. **Suchergebnisse anzeigen**  
   Nach kurzer Wartezeit erscheinen unten alle gefundenen Einträge.

4. **Artikel öffnen & analysieren**  
   Doppelklicke auf einen Listeneintrag:
   - Öffnet ein neues Fenster mit dem vollständigen Wikipedia‑Artikel.
   - Führt direkt eine Lesbarkeits‑ und Wort‑Statistik durch.

> Hinweis: Solange die Suche läuft, zeigt die App einen Ladebalken an und deaktiviert den **Suchen**‑Button, um weitere Eingaben zu verhindern.

# Offline‑Analyse Ansicht

<img width="1410" height="706" alt="image" src="https://github.com/user-attachments/assets/92b10b1e-6e3d-4cc5-949c-59f117b2d2ff" />

<img width="1405" height="711" alt="image" src="https://github.com/user-attachments/assets/3c60d631-a65a-468e-b5bc-9dca367bba7f" />

## Layout

### 1. Sidebar (links)
- Hamburger‑Icon zum Ein‑/Ausklappen
- Navigationspunkte:
  1. **Dashboard**
  2. **Online‑Suche**
  3. **Text analysieren** (aktuell aktiv)

### 2. Kopfbereich
- **Titel** „Wikipedia‑Text eingeben:“ oben links

### 3. Eingabebereich (links)
- **Großes Textfeld** für Mehrzeilen‑Eingabe  
  - Hier kann man beliebigen Text (z. B. aus Wikipedia) einfügen oder tippen.
- **Analyse‑Button** (grau, aktiviert erst bei Eingabe von Text)
- **Fortschrittsanzeige** (ProgressBar + Hinweis „Analyse läuft…“), erscheint während der Berechnung

### 4. Ergebnisbereich (rechts)
- **Ergebnisse-Box** mit folgenden Feldern:
  - Wörter: Anzahl aller Wörter
  - Sätze: Anzahl erkannter Sätze
  - Ø Wortlänge: Durchschnittliche Länge der Wörter
  - Ø Satzlänge: Durchschnittliche Wortzahl pro Satz
  - Wortvielfalt: Anteil eindeutiger Wörter
  - Lesedauer: Geschätzte Minuten bei 200 Wörtern/Minute
  - Flesch‑Wert: Lesbarkeitsindex
  - bei hovern über die blauen kleinen Plussymbole erscheinen Erklärungen zu den Wörtern
- **Kürzester Satz**, **Längster Satz** und **Top‑Wörter** weiter unten

## Interaktionen

1. **Text eingeben**  
   Füge deinen Text in das linke Textfeld ein.

2. **Analysieren**  
   - Der **Analysieren**‑Button wird aktiv, sobald mindestens ein Zeichen im Textfeld steht.  
   - Klick auf **Analysieren** startet die Hintergrund‑Analyse.

3. **Ergebnis einsehen**  
   Nach Abschluss füllt sich rechts die Ergebnis‑Box mit allen Kennzahlen.  
   Während der Rechnung siehst du oben im linken Bereich eine Fortschrittsanzeige.

> **Tipp:** Du kannst beliebig viele Texte nacheinander eingeben und analysieren – die Statistik aktualisiert sich jeweils neu.
::contentReference[oaicite:0]{index=0}


# Beispielcode

### Artikel suchen mit `WikiRestClient`
Diese Methode verwendet action=query&generator=search der Wikipedia Action-API und liefert Titel, Vorschau und Bild-URL.


```csharp
using Wikalyzer.Services;
using Wikalyzer.Models;

var client = new WikiRestClient(WikiLanguage.De);

// Führe eine Wikipedia-Suche durch (deutsch, max. 5 Treffer)
var results = await client.SearchWithThumbnailsAsync("Berlin", limit: 5);

foreach (var article in results)
{
    Console.WriteLine($"Titel: {article.Title}");
    Console.WriteLine($"Zusammenfassung: {article.Summary}");
    Console.WriteLine($"Vorschaubild: {article.ThumbnailUrl}");
    Console.WriteLine();
}
```
### Markdown aus Wikipedia-HTML erzeugen

Diese Methode nutzt die Wikipedia REST-API (`/api/rest_v1/page/html/...`), lädt den HTML-Inhalt eines Artikels und wandelt ihn in sauberes Markdown um.

```csharp
using Wikalyzer.Services;

var client = new WikiRestClient(WikiLanguage.De);

// Beispielartikel
string title = "Berlin";

// HTML abrufen und in Markdown umwandeln
string markdown = await client.GetArticleMarkdownAsync(title);

Console.WriteLine("--- Markdown-Artikel ---");

```
### **Textanalyse mit `TextAnalyzer`**

Diese Komponente verarbeitet einen gegebenen Markdown- oder Klartextartikel und extrahiert lesbare Metriken zur Qualität und Struktur.

```csharp
using Wikalyzer.Services;

var text = @"
Berlin ist die Hauptstadt von Deutschland.
Sie hat über 3 Millionen Einwohner und eine lange Geschichte.
";

var analyzer = new TextAnalyzer();
var stats = analyzer.Analyze(text);

// Ausgabe der wichtigsten Werte
Console.WriteLine($"Wörter: {stats.WordCount}");
Console.WriteLine($"Sätze: {stats.SentenceCount}");
Console.WriteLine($"Ø Wortlänge: {stats.AverageWordLength:N1}");
Console.WriteLine($"Ø Satzlänge: {stats.AverageSentenceLength:N1}");
Console.WriteLine($"Lesedauer (min): {stats.ReadingTimeMinutes:N2}");
Console.WriteLine($"Flesch-Wert: {stats.FleschReadingEase:N2}");
Console.WriteLine($"Wortvielfalt: {stats.LexicalDiversity:N1} %");

Console.WriteLine("\nTop 10 Wörter:");
foreach (var word in stats.TopWords)
    Console.WriteLine("- " + word);

```
# API
## Wikipedia APIs

Wikalyzer nutzt zwei unterschiedliche öffentliche APIs von Wikipedia:

- **Wikipedia REST API** → für Artikel-HTML, Markdown, Vorschau
- **MediaWiki Action API** → für Artikelsuche, Metadaten, Thumbnails

Beide sind kostenlos nutzbar und erfordern keine Authentifizierung.

---

## 1. Wikipedia REST API (`/api/rest_v1/`)

Die **REST API** ist eine moderne, schnelle Schnittstelle, die hauptsächlich für das Lesen von Wikipedia-Inhalten entwickelt wurde.

### Eigenschaften

| Merkmal             | Beschreibung                                              |
|---------------------|-----------------------------------------------------------|
| URL-Basis           | `https://<lang>.wikipedia.org/api/rest_v1/`              |
| Rückgabeformat      | HTML oder JSON                                            |
| Authentifizierung   | Nicht erforderlich                                       |
| Fokus               | Schnelle Anzeige von Artikeln, Vorschau & Inhalte        |
| Vorteile            | Leichtgewichtig, kein Ballast, strukturiert               |

### Wichtige Endpunkte

| Zweck                    | Pfad-Beispiel                                         |
|--------------------------|-------------------------------------------------------|
| Artikelinhalt (HTML)     | `/page/html/Berlin`                                   |
| Artikelzusammenfassung   | `/page/summary/Berlin`                                |

### Anwendung in Projekt

```csharp
var client = new WikiRestClient(WikiLanguage.De);
string html = await client.GetArticleHtmlAsync("Berlin");
```
---
## MediaWiki Action API

Die **MediaWiki Action API** ist eine klassische, aber leistungsstarke Schnittstelle zur Wikipedia. Sie bietet extrem flexible Möglichkeiten für **Artikelsuche**, **Metadatenabfragen**, **Bildinformationen** und sogar **Bearbeitungen durch angemeldete Nutzer (z. B. Bots)**.

Wikalyzer nutzt diese API insbesondere zur **Artikelsuche mit Vorschaubild und Kurztext**.

---

### Überblick

| Merkmal             | Beschreibung                                                    |
|---------------------|------------------------------------------------------------------|
| API-Typ             | HTTP GET/POST                                                   |
| URL-Basis           | `https://<lang>.wikipedia.org/w/api.php`                        |
| Formate             | JSON, XML, PHP, YAML (Standard: JSON)                           |
| Authentifizierung   | Optional – für Schreibaktionen notwendig                        |
| Fokus               | Suche, Inhaltsabfrage, Metadaten, Benutzer- und Dateiverwaltung |
| Nutzung in Wikalyzer| Für `SearchWithThumbnailsAsync()` in `WikiRestClient.cs`        |

---

### Artikelsuche im Projekt 

Wikalyzer nutzt die API, um passende Artikel zum Suchbegriff zu finden – inklusive:
- Artikel-Titel
- Einführungstext („Summary“)
- Vorschaubild (falls verfügbar)

Diese Daten werden direkt in der UI angezeigt.

---

### API-Aufruf (Beispiel: Suche nach „Berlin“)

```http
GET https://de.wikipedia.org/w/api.php?action=query
  &format=json
  &generator=search
  &gsrsearch=Berlin
  &gsrlimit=5
  &gsrnamespace=0
  &prop=extracts|pageimages|imageinfo
  &exintro=1
  &explaintext=1
  &piprop=thumbnail|original
  &pithumbsize=150
  &iiprop=url

