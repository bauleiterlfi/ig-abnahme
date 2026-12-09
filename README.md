# I&G Abnahme

Web-App für Bauwerksabnahmen und Mängellisten der Bauleitung (Igual&Guggenheim Architekten).

**Dieses Repository enthält nur Programmcode – keine Projektdaten, keine Pläne, keine Unternehmerangaben.**

- Projekte und Unternehmerangaben werden auf dem Gerät aus einer Datei `NNNN_Abnahme_Unternehmer.json` geladen.
- Pläne werden auf dem Gerät aus den Plan-PDFs geladen, in Bilder umgewandelt und lokal gespeichert (IndexedDB).
- Mängel, Fotos und Unterschriften bleiben auf dem Gerät. Das Protokoll wird als PDF erzeugt und über «Teilen» bzw. «Herunterladen» abgelegt.
- Nach dem ersten Öffnen funktioniert die App offline (Service Worker).

Verwendete Bibliotheken (im Ordner `lib`, mit Lizenz): jsPDF (MIT), PDF.js (Apache 2.0). Schrift: Questrial (SIL OFL).
