# DestiAlert-Web · 3.0

Statische Vorschau für GitHub Pages. Deutsch liegt im Stammverzeichnis, die Übersetzungen in fr/, it/ und en/. Alle fünf Seiten sind je Sprache vorhanden. Sprachwechsel führen zur entsprechenden Seite. Keine Laufzeitübersetzung, keine Cookies und kein automatischer Abruf von Spendenprojekten. Änderungen in allen Sprachen nachführen.

Vor Veröffentlichung Anbieteranschrift, Datenschutz und Nutzungsbedingungen prüfen, TestFlight- und Versionshinweise abgleichen, Store-Link und echte Screenshots ergänzen. noindex bis zur Freigabe beibehalten.

## Optionaler Spendenaufruf

Nur freigegebene Texte und Links veröffentlichen. Die Datei aufruf.json ist öffentlich. Pro Zeitraum ist ein Aufruf möglich. Zum Beenden wieder {"appeal":null} setzen. Die App prüft beim Anzeigen, stündlich während der Nutzung und an Zeitgrenzen. Die Aktualisierung kann sich durch Zwischenspeicher verzögern.

Beispiel für das Format, keine laufende Aktion

```json
{"appeal":{"title":"Titel des Aufrufs","summary":"Kurze Beschreibung","url":"https://www.kmsk.ch/unterstuetzen/spenden-kinder-mit-seltenen-krankheiten","image":0,"start":"2026-01-01T00:00:00Z","end":"2026-02-01T00:00:00Z"}}
```

UTC, Start inklusive und Ende exklusiv. Titel 1–85 Zeichen, Beschreibung maximal 140 Zeichen. Nur HTTPS mit www.kmsk.ch, www.allani.ch oder www.kinderdemenz-schweiz.ch. Bildnummern 0–9 stehen für Ballon, Fuchs, Segelboot, Sonnenblume, Gondel, Schmetterling, Regenbogen, Zug, Murmeltier und Mond.
