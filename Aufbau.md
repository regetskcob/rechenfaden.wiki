Das Repo hat zwei Teile. `RechenfadenKit` ist ein Swift-Paket ohne Oberfläche und enthält alles, was sich testen lässt. `App` enthält die Oberfläche und die Anbindung an das System.

```
project.yml            Quelle des Xcode-Projekts (XcodeGen)
App/                   Oberfläche in SwiftUI, wo nötig UIKit
Config/                Signatur, das eigene Team steht in Local.xcconfig
Entitlements/          Rechte mit und ohne iCloud
RechenfadenKit/         Rechnen, Bearbeiten, Layout, Speichern, Abgleich
tool/check.sh          Tests und Bau für iOS und Mac
tool/icon.swift        zeichnet das App-Symbol
```

## Weg einer Änderung

1. Eine Geste oder Taste ruft `AppModel.edit` auf.
2. `edit` ändert eine Kopie des `SheetEditor`. Er ist ein Werttyp, deshalb ist Widerrufen nur ein Stapel alter Kopien.
3. `Evaluator` rechnet das ganze Blatt neu.
4. Zettel und Fläche zeichnen aus demselben Modell.
5. Nach 0,6 Sekunden Ruhe wird gespeichert, beim Wechsel in den Hintergrund sofort.

Mehrere Änderungen mit demselben `merge`-Schlüssel, etwa beim Ziehen an einer Zahl, werden ein einziger Schritt zum Widerrufen.

## RechenfadenKit

| Datei | Aufgabe |
| --- | --- |
| `Model` | `Sheet`, `Line`, `Atom`, Gruppen, Abhängigkeiten, zwei Beispiele |
| `SheetEditor` | Cursor, Eingabe, Gruppen, Fäden, Messwerte |
| `Evaluator` | rechnet ein Blatt, erkennt Kreise |
| `Quantity` | Zahlen mit Einheiten, deutsche Zahlenschreibweise |
| `TextReader` | liest Zeilen wie „Rabatt: 5 % von Dielen“ |
| `SheetText` | ganze Blätter aus Text, die großen Beispiele |
| `Suggester`, `SheetDraft` | Vorschlag des Sprachmodells und seine Prüfung |
| `CanvasLayout` | Plätze der Karten und Gruppen |
| `FormulaPart`, `MathNode` | Formeln zerlegt für „Einfach“ und „Mathematisch“ |
| `CursorTarget` | nächste Cursorstelle zu einem Klick |
| `SourceTint` | feste Farbe je Variable |
| `Constant` | erkennt Zeilen, die nur einen Wert enthalten |
| `LaserDialect`, `LaserReading`, `KeyBurst` | Pakete der Messgeräte, Tastaturmodus |
| `SheetStore` | Laden und Speichern |
| `SyncBook` | Regeln für den Abgleich |
| `Tour` | Schritte der Einführung |

## App

| Datei | Aufgabe |
| --- | --- |
| `RechenfadenApp` | Start, Menüs |
| `AppModel` | Zustand der App |
| `RootView` | Blattliste und Blatt, breite und schmale Anordnung |
| `PaperView`, `ExpressionView` | Zettel und Formeln |
| `CanvasView`, `ZoomCanvas` | Fläche und Zoom |
| `MathView` | gesetzte Formeln |
| `Gestures` | Ziehen an Zahlen, Karten und Fäden |
| `InputPanel`, `Keypad`, `KeyCatcher` | Eingabe über Ziffernblock und Tastatur |
| `PaperSize` | Maße und Schriftgrößen |
| `LaserMeter`, `LaserView` | Bluetooth |
| `SuggestView` | „Rechnung beschreiben“ |
| `CloudSync` | iCloud |
| `TourView` | Karte der Einführung |
