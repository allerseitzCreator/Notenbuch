# Notenbuch – Arbeitsregeln für Änderungen

Die App ist eine einzelne Datei (`index.html`) und läuft über GitHub Pages als Web-App (Mac-Dock, iPad, Windows über Edge/Chrome).

## Bei jeder Änderung an der App (verbindlich)

1. **Anleitung mitpflegen:** Jede neue oder geänderte Funktion wird in der eingebauten Anleitung beschrieben
   (`<div id="hilfe">` in `index.html`). Allgemeines in `<section data-hl="allg">`, alles zum Fach Sport in
   `<section data-hl="sport">`. Entfallene oder geänderte Bedienwege dort korrigieren bzw. entfernen.
   Abschnitte sind `<details><summary>N. Titel</summary>…</details>` – bei neuen Abschnitten die Nummerierung anpassen.
2. **Version erhöhen:** `const APP_VERSION = '…'` in `index.html` **und** `CACHE` (`notenbuch-app-vNN`) in `sw.js`
   auf dieselbe Nummer setzen. Die Anleitung zeigt „Stand: Version …“ automatisch an.
3. **Neue Dateien** (z. B. Icons) zusätzlich in `ASSETS` in `sw.js` eintragen.
4. Vor dem Veröffentlichen im Browser testen (inkl. Anleitung öffnen).

## Datenschutz

- Keine Schülerdaten, Sicherungsdateien oder schulinternen Wertungstabellen ins Repository legen.
  Wertungstabellen werden von der Lehrkraft in der App importiert (CSV/Excel) und liegen nur in deren Daten.
- Alle Daten bleiben lokal im Browser (localStorage/IndexedDB, optional verschlüsselt).
