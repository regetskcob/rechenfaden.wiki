Alle Blätter liegen in einer JSON-Datei, `Application Support/Rechenfaden/blaetter.json`. Sie wird in einem Zug ersetzt und nie halb geschrieben.

## Alte Blätter müssen sich immer öffnen lassen

Früh in der Entwicklung ließen sich ältere Blätter nach einer Änderung nicht mehr lesen. Seitdem gilt:

- Neue Felder in `Line` und `Sheet` werden mit `decodeIfPresent` und einem Standardwert gelesen.
- Fälle von `Atom` und `Operation` werden nie umbenannt oder entfernt, ihr Name steht in den Dateien.
- Zu jeder Änderung am Format kommt eine Datei der bisherigen Fassung nach `Tests/RechenfadenKitTests/Fixtures`. Vorhandene Dateien dort bleiben, wie sie sind.

## Fixierte Zeile

`Sheet.pinned` nennt die Zeile, die unten stehen bleibt. Fehlt das Feld, ist nichts fixiert.

## Einheit, Vorlage, Werte aus anderen Blättern

Seit 0.2.0:

- `Line.unit` ist die gewählte Einheit des Ergebnisses. Fehlt sie, entscheidet die App.
- `Sheet.isTemplate` kennzeichnet eine Vorlage.
- `Sheet.imports` nennt Werte aus anderen Blättern: Blatt, Zeile (ohne Zeile gilt die Summe) und den letzten bekannten Wert. In der Rechnung steht `Atom.external` mit der Kennung des Eintrags.

Version 0.1.0 kann Blätter mit den neuen Rechenzeichen nicht lesen.

## Wenn etwas schiefgeht

- **Datei lässt sich nicht öffnen:** Sie bleibt unberührt. Die App zeigt Beispiele und speichert nichts, bis sie neu gestartet wird.
- **Inhalt ist nicht zu verstehen:** Die Datei wird als `blaetter.defekt-….json` beiseitegelegt, die App beginnt mit einer neuen.
