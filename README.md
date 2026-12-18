# PowerShell-Suchmaschine

Desktop-Suche für lokale Dateien. Ein Crawler durchsucht Ordner, liest den
Text unterstützter Dateien aus und speichert ihn in einem SQLite-Index
(FTS5). Gesucht wird über eine Avalonia-Oberfläche oder über die Kommandozeile.

## Voraussetzungen

- PowerShell 7.4 oder neuer
- .NET SDK 10.0 oder neuer (für die Oberfläche)
- Internetzugang beim ersten Start: Die SQLite-Laufzeit wird einmalig von
  NuGet nach `lib/sqlite` geladen.

Optional, je nach Dateityp:

- `tar` oder 7-Zip für Archive außer ZIP
- Texterkennung in Bildern: unter Windows und macOS eingebaut, unter Linux
  `tesseract`
- `ffmpeg` für Text in Videobildern (unter macOS nicht nötig)

Läuft unter Windows, macOS und Linux.

## Start

Oberfläche:

```powershell
pwsh -File ./PowerShell-Suchmaschine.ps1
```

Kommandozeile (Scan und optional eine Suche):

```powershell
pwsh -File ./suchmaschine.ps1 -RootPath "$HOME/Documents" -Query "rechnung"
```

Der Index liegt standardmäßig unter `data/index.sqlite3`.

## Tests

```powershell
Invoke-Pester ./tests
```

## Aufbau

| Ordner | Inhalt |
|---|---|
| `src/Crawler` | Ordnerdurchlauf, Änderungs- und Löscherkennung |
| `src/DocScanner` | Auswahl der Reader und Textextraktion |
| `src/Persistence` | SQLite-Repository, Verbindungspool, Installation der Laufzeit |
| `src/Model`, `src/Common` | Datenmodelle und Pfadhilfen |
| `src/GUI` | Oberfläche (Avalonia) |
| `tests` | Pester-Tests |
