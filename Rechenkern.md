## Blatt, Zeile, Atom

Ein `Sheet` ist eine Liste von `Line`. Eine Zeile hat einen Namen und eine Rechnung aus `Atom`: Ziffer, Rechenzeichen, Verweis, Einheit, Prozent, Quadrat, Wurzel, Klammern, ein Wert aus einem anderen Blatt und die Funktionen `aufrunden`, `abrunden`, `runden`, `min` und `max`. Ziffern bleiben einzeln, damit der Cursor zwischen ihnen stehen kann.

Ein Verweis nennt die Kennung der anderen Zeile, nicht ihren Namen. Umbenennen bricht deshalb nichts.

Eine Zeile mit Namen und ohne Rechnung ist eine **Überschrift** und beginnt eine Gruppe. Die Gruppe reicht bis zur nächsten Überschrift. Ihre **Ergebnisse** sind die Zeilen, auf denen in der Gruppe nichts mehr aufbaut. Nur sie bleiben sichtbar, wenn die Gruppe zugeklappt ist.

## Auswertung

`Evaluator` rechnet jede Zeile einmal und merkt sich das Ergebnis. Verweist eine Kette auf sich selbst, meldet er einen Kreis. Ein unfertiges Ende wie „24 ×“ zählt nicht, so bleibt das Ergebnis beim Tippen stehen.

- `Betrag + 10 %` schlägt zehn Prozent auf. Sonst zählen 10 % als 0,1.
- `aufrunden` rundet erst auf neun Nachkommastellen. Sonst würde aus 12,000000000001 eine 13.
- Ein zweiter Wert nennt die Nachkommastellen: `runden(10 € ÷ 3; 2)`. Gerundet wird in der Einheit, die man sieht: `runden(14,6 cm)` ergibt 15 cm.
- Ein Quadrat hinter einer Funktion gilt für ihr Ergebnis: `aufrunden(2,5)²` ist 9.
- Wird eine Zeile gelöscht, behalten die Zeilen, die sie benutzt haben, ihren letzten Wert. Die App sagt das dazu.

## Einheiten

`Quantity` ist eine Zahl mit Dimensionen, `52 €/m²` also 52 mit `€: 1, m: −2`. Malnehmen und Teilen verrechnen die Dimensionen, Addieren verlangt gleiche. Zentimeter und Kilometer werden zu Metern, Minuten zu Stunden. Ein getipptes Maß behält seine Schreibweise: 14,5 cm bleibt 14,5 cm.

Das Ergebnis lässt sich in einer anderen Einheit zeigen. Weitergerechnet wird mit dem unveränderten Wert.

## Werte aus anderen Blättern

Ein `Import` verweist auf die Summe oder eine einzelne Zeile eines anderen Blattes. Die Summe ist die fixierte Zeile, sonst der letzte Betrag, sonst das letzte Ergebnis. Steht darunter eine Zeile mit Fehler, die selbst mit Beträgen rechnet, gilt diese: Das andere Blatt meldet dann „prüfen“, statt still einen früheren Betrag zu nehmen. Eine unfertige Notiz ohne Beträge ändert die Summe nicht. Nach jeder Änderung bringt `Workbook.refreshed` alle Blätter auf den Stand, Quellen zuerst.

- **Quelle gelöscht:** Der letzte Wert bleibt und trägt ein Warnzeichen. Vor dem Löschen sagt die App, welche Blätter betroffen sind.
- **Kreis:** Die Auswahl bietet Blätter nicht an, die selbst vom offenen abhängen. Entsteht trotzdem ein Kreis, etwa über iCloud, zeigt die Zeile einen Fehler statt einer falschen Zahl.

## Text lesen

`TextReader` versteht Zeilen wie `Dielen: 24 m² mal 52 €/m²` oder `19 % auf Gesamt`. Bekannte Namen werden zu Verweisen, längere zuerst. Wörter ohne Bedeutung überspringt er. `Sheet(title:text:)` liest so ganze Blätter. Dort beginnt `# Name` eine Gruppe, und `[Stk]` am Zeilenende setzt die Einheit des Ergebnisses.

## Rechnung beschreiben

Apples Sprachmodell läuft auf dem Gerät und schreibt nur benannte Schritte. Rechnen darf es nicht. `SheetDraft` prüft den Vorschlag:

- Kommt jede Zahl der Aufgabe vor?
- Wird jeder Wert benutzt?
- Lässt sich jede Zeile rechnen?
- Entsteht eine unsinnige Einheit wie `l·€`?

Findet die Prüfung etwas, bekommt das Modell es gesagt und darf bis zu zweimal nachbessern. Der beste Versuch erscheint als Vorschau, mit den übrigen Auffälligkeiten.
