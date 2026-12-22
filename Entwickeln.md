## Bauen

Nötig sind Xcode 27 und [XcodeGen](https://github.com/yonaskolb/XcodeGen). Die App läuft ab iOS 26.

```sh
xcodegen generate
open Rechenfaden.xcodeproj
```

Für echte Geräte `Config/Local.xcconfig` anlegen, die Datei bleibt außerhalb von Git:

```
DEVELOPMENT_TEAM = ABCDE12345
```

Dazu in `project.yml` eine eigene Bundle-ID eintragen.

## Prüfen

```sh
tool/check.sh
```

Das Skript führt die Tests des Kits aus und baut die App für iOS und Mac, alles gleichzeitig. Für schnelle Runden genügt `swift test --package-path RechenfadenKit`.

## Regeln

- Was sich ohne Oberfläche prüfen lässt, gehört ins Kit und bekommt einen Test.
- Oberfläche deutsch, Code und Kommentare englisch. Commits deutsch, Issues und Pull Requests englisch.
- Vor Änderungen am Speicherformat [[Dateiformat]] lesen.
- Neue Entscheidungen kommen mit ihrem Grund auf die Seite [[Entscheidungen]].

## Stolpersteine

- `defaultSize` setzt unter Catalyst das Fenster nach jedem Ziehen auf die Startgröße zurück.
- Ein iPad im Hochformat wirkt mit offener Tastatur wie im Querformat. Die Ausrichtung wird deshalb nur neu bestimmt, wenn sich die Breite ändert.
- Der Simulator hat kein Bluetooth. Dafür gibt es Übungsgeräte.
