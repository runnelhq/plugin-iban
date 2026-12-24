# Änderungen

## v0.5.0 (unveröffentlicht)

### Neu

- Alle Bausteine (`iban.validate` als Action und Transform, `iban.validate-bic`, `iban.create`) melden, dass sie nur
  rechnen und nichts außerhalb des Laufs lesen oder ändern (SDK `v0.5.0`, `Inside`). `runnel test` (ADR 0033 von
  Runnel) führt sie deshalb ohne Mock aus; bisher galten sie als „nach außen“ und mussten im Test ersetzt werden.

## v0.4.0 (2026-12-08)

### Bruch

- Dateien nach ADR 0032 von Runnel: Die Datei des Plugins heißt `iban.plugin.yaml` statt `plugin.yaml` und hat kein
  Feld `name` mehr (der Name ist der Dateiname). Das Archiv enthält `iban/iban.plugin.yaml`; der Ordner `iban/` kann an
  beliebiger Stelle im Projekt liegen (Vorschlag `plugins/`). Das Plugin braucht damit Runnel 1.0 oder neuer
  (`requires: ">=1.0"`); ältere Versionen finden es nicht. Beim Update den alten Ordner ganz ersetzen und neu
  freigeben.

### Neu

- SDK `v0.4.0`.

## v0.3.0 (2026-11-26)

- Referenz für alle Bausteine (SDK `v0.3.0`, Runnel ab E15b): Ergebnis von `iban.validate`, `iban.validate-bic` und
  `iban.create` mit Pfad und Typ, neue Felder des Transforms, weitergegebene Datensätze und wann sie scheitern; zu sehen
  im Katalog des Projekts (`runnel serve`, `/api/v1/catalog`) und in der Hilfe des Editors. Ein Test hält die Angaben mit den Ergebnis-Structs
  gleich.

## v0.2.1 (2026-11-26)

- SDK `v0.2.1`: Anfragen mit ungültiger ID (weder ganze Zahl noch Text) beantwortet das Plugin mit `-32600` und
  `"id": null`; leere Listen gehen als `[]` an Runnel (ADR 0019, Nachtrag 2026-11-26).
- Release-Archive nur noch für Windows und Linux (x64), wie Runnel selbst; die Archive für ARM und macOS entfallen.

## v0.2.0 (2026-11-25)

- SDK `v0.2.0`: Die Bausteine stehen in Runnel (ab runnel#236) in der eigenen Gruppe „Plugin: iban“ der Palette.
- Installationsanleitung im README; das README liegt jetzt in jedem Archiv (`plugins/iban/README.md`) und ist im
  Editor lesbar.

## v0.1.0 (2026-11-25)

- Erste Version: `iban.validate` (89 Länder nach dem IBAN-Register von SWIFT), `iban.validate-bic`, `iban.create`.
- Transform `iban.validate` für Pipelines: Fehler-Link mit `_error`/`_errorField` oder Ziel `invalid`, neue Felder für
  Land, Bankleitzahl und Filiale, Schreibweise, `transform.init` für die Prüfung.
- Release-Archive mit erzeugten Lizenzhinweisen und SBOM (CycloneDX) je System; SDK `v0.1.0`.
