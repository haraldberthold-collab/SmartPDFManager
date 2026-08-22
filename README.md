# SmartPDF Manager

Ein Windows-Programm für die tägliche Arbeit mit PDFs: zusammenführen, trennen,
verkleinern, umwandeln, schwärzen, unterschreiben, Text erkennen, archivieren.
Alles läuft **lokal auf dem Gerät** — es wird kein Dokument irgendwohin
hochgeladen.

> ## Diese Software ist in der Beta
>
> Es gibt noch keine 1.0.0. Die Fassungen hier gehen an einen kleinen Testkreis,
> nicht an die Allgemeinheit. Es fehlen Funktionen, manches ist erst teilweise
> umgesetzt, und Fehler sind zu erwarten. Was aus dem geplanten Umfang noch
> nicht da ist, steht im Programm **abgeschaltet und grau** an seinem Platz —
> mit einem Hinweis, was fehlt. Wer eine fertige Software sucht, wartet besser
> auf 1.0.0.
>
> **Vor dem Einsatz an wichtigen Dateien: Sicherungskopie anlegen.**

## Zwei Betriebsarten

**Lite** ist der schlanke Weg: Dateien in die Liste ziehen, anhaken, Werkzeug
wählen, fertig. Die Anzeige übernimmt der in Windows eingebaute
Edge-PDF-Betrachter.

**Pro** öffnet Dokumente in einer eigenen Anzeige mit Reitern, Seitenspalte,
Seitenauswahl und einer rechten Spalte mit Befund und Schnellaktionen.

Umgeschaltet wird oben rechts; das Erscheinungsbild (Wie Windows / Hell /
Dunkel) steht davon getrennt in den Einstellungen.

## Was es kann

**Dateien & Export** — Bilder, Word, Excel, PowerPoint und Textdateien in PDF
umwandeln; umgekehrt als Word, als Tabelle oder als Bilder ausgeben.

**Seiten & Zusammenstellen** — mehrere Dokumente zusammenführen, nach Bereichen
trennen, Seiten drehen, verschieben, löschen oder herauslösen.

**Verkleinern & Versenden** — Bilder neu kodieren und Inhaltsströme packen; auf
Wunsch so weit, dass eine Anlagengrenze eingehalten wird.

**Text & Daten** — Volltextsuche über alle geladenen Dokumente; Texterkennung
für Scans (über die in Windows eingebaute Erkennung, ohne Zusatzprogramm);
beschriftete Angaben wie Name, Anschrift, Rechnungsnummer und Betrag auslesen.

**Bearbeiten & Signieren** — Textfelder, Hervorhebungen und Stempel setzen,
Stellen unwiderruflich schwärzen, Wasserzeichen frei platzieren, handschriftlich
oder digital unterschreiben, Formulare ausfüllen und festschreiben.

**Schützen & Archiv** — Passwort und Berechtigungen setzen oder entfernen,
Metadaten bereinigen, als Archiv-PDF (PDF/A-1b) speichern und eine vorhandene
Datei darauf prüfen.

Dazu: Stapelverarbeitung für mehrere Dateien in einem Durchgang, eine
Warteschlange mit Fortschritt und Abbruch, ein Verlauf und ein Fehlerprotokoll.

## Was noch nicht da ist

- **PDF-Vergleich** — der rechnende Teil ist fertig, die Oberfläche fehlt noch.
- **Lokale KI-Assistenz** — im Programm sichtbar, aber abgeschaltet.
- Einzelne Punkte aus dem Oberflächen-Entwurf; sie stehen grau da, wo sie
  hingehören.

## Voraussetzungen

- Windows 10 oder 11 (64 Bit)
- Für die Anzeige im Lite-Modus die Microsoft-Edge-WebView2-Laufzeit; sie ist
  auf aktuellen Windows-Systemen bereits vorhanden.
- **Kein .NET nötig** — es ist im Programm enthalten.

## Installation

Unter [Releases](../../releases) gibt es zwei Dateien:

| Datei | wofür |
| --- | --- |
| `SmartPDFManager-<version>-Setup.exe` | Installation mit Startmenü-Eintrag, Kontextmenü („Mit SmartPDF öffnen") und eingebauter Update-Suche. Der übliche Weg. |
| `SmartPDFManager-<version>-portable.exe` | Eine einzelne Datei zum Direktstart, ohne Installation. |

Beide sind nicht signiert. Windows SmartScreen meldet sich deshalb beim ersten
Start; unter „Weitere Informationen" lässt sich der Start bestätigen.

## Datenschutz

Die Verarbeitung findet ausschließlich auf dem Gerät statt. Die einzige
Netzverbindung ist die Update-Suche beim Start, die `api.github.com` abfragt;
sie lässt sich in den Einstellungen abschalten. Danach arbeitet das Programm
vollständig ohne Internet. Eingegebene PDF-Passwörter werden nur für die Dauer
der Sitzung behalten und nirgends gespeichert.

## Lizenz

Freeware — kostenlos für private und geschäftliche Nutzung, Weitergabe nur
unverändert und unentgeltlich. Die vollständigen Bedingungen stehen in
`LICENSE.txt` neben dem Programm, die Hinweise zu den mitgelieferten
Fremdkomponenten in `THIRD-PARTY-NOTICES.txt`.

## Fehler melden

Bitte mit der Fassung, dem Schritt, der dazu geführt hat, und dem Eintrag aus
dem Fehlerprotokoll (Einstellungen → Fehlerprotokoll öffnen). Dessen erste Zeile
nennt die Ausstattung des Rechners — bei allem, was mit Geschwindigkeit zu tun
hat, ist sie die wichtigste Angabe.
