# Smart Document Manager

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
wählen, fertig. Ein Doppelklick öffnet das Dokument in der eigenen Anzeige;
über „Bearbeiten" kommen die Werkzeuge dazu. Für alles, was keine PDF ist,
übernimmt der in Windows eingebaute Betrachter.

**Pro** zeigt dasselbe Dokument mit mehr Oberfläche drumherum: Reitern,
Seitenspalte, Seitenauswahl und einer rechten Spalte mit Befund und
Schnellaktionen.

**Jeder Bereich lässt sich ausblenden** — im Zahnrad unter „Bereiche", und mit
**F11** verschwindet für einen Moment alles außer dem Dokument. Beides gilt für
die Sitzung; beim nächsten Start steht wieder alles da.

Umgeschaltet wird oben rechts; das Erscheinungsbild (Wie Windows / Hell /
Dunkel) steht davon getrennt in den Einstellungen.

## Was es kann

**Dateien & Export** — Bilder, Word, Excel, PowerPoint und Textdateien in PDF
umwandeln; umgekehrt als Word, als Tabelle oder als Bilder ausgeben. Dazu
**Bild in Bild** (JPEG, PNG, WEBP, BMP, GIF, TIFF) und **Text in Tabelle**
(CSV, Excel) — ohne Umweg über PDF.

**Tabellen** — eine `.xlsx` wird als echtes Raster gezeigt, mit Spaltenköpfen,
Zeilennummern und ziehbaren Breiten, und lässt sich darin auch ändern. Was das
Programm nicht anzeigt — Formeln anderer Zellen, Formate, weitere Blätter —
bleibt beim Speichern erhalten.

**Seiten & Zusammenstellen** — mehrere Dokumente zusammenführen, Seiten drehen,
verschieben, löschen oder herauslösen. **Trennen geht auf zwei Wegen:** nach
getippten Bereichen („1-3, 4, 7-9") oder **sichtbar** — die Seiten liegen
nebeneinander wie Blätter auf dem Tisch, und ein Klick zwischen zwei Blätter
setzt den Schnitt.

**Verkleinern & Versenden** — Bilder neu kodieren und Inhaltsströme packen; auf
Wunsch so weit, dass eine Anlagengrenze eingehalten wird.

**Text & Daten** — Volltextsuche über alle geladenen Dokumente; Texterkennung
für Scans (über die in Windows eingebaute Erkennung, ohne Zusatzprogramm);
beschriftete Angaben wie Name, Anschrift, Rechnungsnummer und Betrag auslesen.

**Bearbeiten & Signieren** — Textfelder, Hervorhebungen und Stempel setzen,
Stellen unwiderruflich schwärzen, Wasserzeichen frei platzieren, handschriftlich,
als Bild oder getippt unterschreiben — dafür liegen **achtzehn Schreibschriften**
bei, von edel bis verspielt —, auf Wunsch mit digitalem Zertifikat. Formulare
ausfüllen und festschreiben; auch **gedruckte** Formulare ohne elektronische
Felder, deren Ausfüllstellen im Seitenbild erkannt werden.

**Schützen & Archiv** — Passwort und Berechtigungen setzen oder entfernen,
Metadaten bereinigen, als Archiv-PDF (PDF/A-1b) speichern und eine vorhandene
Datei darauf prüfen.

Dazu: Stapelverarbeitung für mehrere Dateien in einem Durchgang, eine
Warteschlange mit Fortschritt und Abbruch, ein Verlauf und ein Fehlerprotokoll.

## Was noch nicht da ist

- **Der PDF-Vergleich nebeneinander.** Was es **gibt**: das Werkzeug
  „Vergleichen" nennt je Seite den Befund (unverändert, geändert, ergänzt,
  entfernt, ohne Textebene), zeigt entfernten Text rot und neuen grün und
  schreibt einen Bericht. Was **fehlt**: die beiden Seitenbilder nebeneinander
  mit den hervorgehobenen Stellen darin.
- **Lokale KI-Assistenz** — im Programm sichtbar, aber abgeschaltet.
- **TIFF lässt sich schreiben, aber nicht öffnen.** `.xls` und `.ods` gehen über
  Office oder LibreOffice.
- Einzelne Punkte aus dem Oberflächen-Entwurf; sie stehen grau da, wo sie
  hingehören.

## Voraussetzungen

- Windows 10 oder 11 (64 Bit)
- Für die Vorschau von Nicht-PDF-Dateien die Microsoft-Edge-WebView2-Laufzeit;
  sie ist auf aktuellen Windows-Systemen bereits vorhanden. PDFs zeigt das
  Programm selbst an und braucht sie dafür nicht.
- **Optional:** Microsoft Office oder LibreOffice für Word-, Excel- und
  PowerPoint-Dateien. Alles andere läuft ohne Zusatzprogramm.
- **Kein .NET nötig** — es ist im Programm enthalten.

## Installation

Unter [Releases](../../releases) gibt es zwei Dateien:

| Datei | wofür |
| --- | --- |
| `SmartPDFManager-<version>-Setup.exe` | Installation mit Startmenü-Eintrag, Kontextmenü („Mit Smart Document Manager öffnen") und eingebauter Update-Suche. Der übliche Weg. |
| `SmartPDFManager-<version>-portable.exe` | Eine einzelne Datei zum Direktstart, ohne Installation. |

Die Dateien heißen weiterhin `SmartPDFManager-…`, obwohl das Programm inzwischen
**Smart Document Manager** heißt. Das ist Absicht: Die bereits installierten Fassungen
suchen bei der Update-Suche genau diesen Dateinamen. Er wird mit 1.0.0 angeglichen.

**Beide sind nicht signiert, und deshalb meldet sich Windows SmartScreen beim
ersten Start** („Der Computer wurde durch Windows geschützt"). Unter „Weitere
Informationen → Trotzdem ausführen" lässt sich der Start bestätigen. Das ist
kein Hinweis auf Schadsoftware, sondern darauf, dass kein bezahltes
Signaturzertifikat dahintersteht — ein solches kostet jährlich, und das Vorhaben
hat kein Budget. Mit der Veröffentlichung im Microsoft Store entfällt die
Warnung, weil Microsoft das Paket dort selbst signiert.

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
