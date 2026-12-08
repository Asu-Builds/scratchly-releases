# Scratchly (Notizblatt)

Der Notizzettel neben der Tastatur, als Windows-App: Strg+Alt+Leertaste öffnet aus jeder App eine Eingabezeile, Enter speichert, fertig. Dazu ein Notizblatt mit frei definierbaren Bereichen, eine Canvas-Ansicht und Brainstorm-Blätter.

Keine Konten, kein Internetzugriff, alle Notizen bleiben auf dem PC.

## Installation

1. Die aktuelle `Notizblatt-Setup-<Version>.zip` unter [Releases](../../releases/latest) herunterladen.
2. Entpacken (nicht direkt aus dem ZIP starten).
3. Doppelklick auf `Installieren.cmd`.

Die App wird ohne Adminrechte nach `%LOCALAPPDATA%\Programs\Notizblatt` installiert, startet mit Windows und läuft im Hintergrund (Symbol im Infobereich). Zeigt Windows „Der Computer wurde durch Windows geschützt“: „Weitere Informationen“ › „Trotzdem ausführen“.

Voraussetzung: Windows 10 oder 11, 64 Bit.

## Update

Neue Version herunterladen, entpacken und `Installieren.cmd` ausführen. Bei der Frage nach vorhandenen Notizen „B“ (behalten) wählen.

## Notizen und Sicherungen

- Notizen: `%APPDATA%\Notizblatt\Notizblatt\notizblatt.json`
- Tägliche Sicherungen im Unterordner `sicherungen` (die letzten 7)
- Zahnrad › „Sicherung jetzt erstellen“ legt eine Kopie in `Dokumente\Notizblatt-Sicherungen` ab, Zahnrad › „Sicherung einlesen …“ stellt eine Sicherung wieder her.

## Deinstallation

Doppelklick auf `Deinstallieren.cmd` im entpackten Ordner. Die Notizen bleiben erhalten, ausser man bestätigt das Löschen ausdrücklich.
