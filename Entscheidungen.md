Alle vom Dezember 2026, soweit nichts anderes dabeisteht.

## Name

- **Rechenfaden.** Der Name sagt, was die App besonders macht: Fäden zwischen Zahlen ziehen. Bis zum 22. Dezember 2026 hieß sie Zahlenfeld.
- **Nicht Rechenkette.** So heißen in der Grundschule eine Perlenkette zum Zählen und eine Übungsform. Die App würde für Lernmaterial gehalten.

## Gestaltung

- **Native iOS-Optik.** Kein eigenes Designsystem. Die App soll sich anfühlen wie ein Teil des Systems, mit Glas, wo Bedienelemente schweben.
- **Catalyst statt eigener Mac-App.** Eine Codebasis für alle drei Geräte.
- **Keine Titelleiste auf breiten Bildschirmen.** Der Zettel schwebt über der Fläche, darüber steht der Name der Rechnung. Ohne ihn wusste man nicht, welches Blatt offen ist.
- **Zettel am Mac feiner, Ziffernblock unverändert.** Die Wertespalte wirkte zu wuchtig, der Ziffernblock nicht.
- **Knöpfe unter der Fläche in einer leicht deckenden Leiste.** Durch klares Glas schienen Karten und Fäden, die Beschriftung war schlecht zu lesen. Alle Knöpfe sind gleich hoch.
- **Feste Werte stehen nur einmal da.** Bei „Länge 5 m“ wäre das Ergebnis daneben doppelt.
- **Farbige Kapseln wie in Numbers, je Variable eine feste Farbe.** So ist in jeder Formel zu sehen, woher ein Wert kommt.
- **Formeln werden nie abgeschnitten.** Karten wachsen mit, lange Formeln brechen um.
- **Zwei Ansichten für Formeln.** „Einfach“ liest sich wie der Zettel, „Mathematisch“ wie im Schulbuch.

## Rechnen und Bedienen

- **Gruppen heißen, wie man will.** „Einkaufszettel“ passt nicht zu jeder Rechnung.
- **Sichtbarer Knopf „Neue Gruppe“.** Vorher ging es nur über ein Zeilenmenü, das niemand fand.
- **Hilfsrechnungen lassen sich abtrennen.** Zwischenschritte stehen dann in einer eigenen Gruppe, die Ergebnisse bleiben übersichtlich.
- **Gruppen nebeneinander.** Alles untereinander ergab bei langen Rechnungen einen schmalen Streifen, in dem nichts lesbar war.
- **Verknüpfen auch im Zettel.** Bis Version 0.2.0 ging das nur auf der Fläche mit Fäden. Aus TestFlight kam, dass sich „Zubehör“ in der Liste nicht in die Summe aufnehmen ließ. Jetzt geht es durch Ziehen, über das Zeilenmenü und durch Tippen des Namens.
- **Zeilenmenü auf iPhone und iPad hinter „•••“ statt auf Halten.** Halten und Ziehen gehört dem Verschieben. Das Menü öffnete sich genau dort, wohin man zog, und Loslassen wählte einen Punkt daraus. Am Mac bleibt der Rechtsklick.
- **Beispiele in der Übersicht.** Im Menü des Blatts waren sie schlecht zu erreichen.
- **Rückfrage bei gleich großen Werten.** Ein Faden von 4 m auf 4 m kann koppeln, addieren oder malnehmen heißen. Das kann die App nicht wissen.
- **Die letzte Zeile lässt sich fixieren.** Bei langen Rechnungen bleibt die Endsumme unten stehen, während der Rest scrollt.
- **Mac und iPad mit Tastatur wie ein Textfeld.** Ein Klick in eine Zahl setzt den Cursor zwischen die Ziffern, danach lässt sich sofort tippen. Ohne Tastatur landet der Cursor am Ende der Zahl, weil ein Finger zu ungenau trifft.
- **Nach jedem Maß zum nächsten Feld.** Beim Aufmaß hat man keine Hand frei.
- **Summen anderer Blätter behalten ihren letzten Wert.** Wird die Quelle gelöscht, soll keine Rechnung zusammenbrechen.
- **Runden in der sichtbaren Einheit.** Wer 14,6 cm rundet, erwartet 15 cm und nicht 0 m.
- **Beträge im PDF immer mit Cent und in Spalten.** Nur so stehen Tausenderpunkte und Kommas untereinander. Die Endsumme ist deshalb nicht größer gesetzt, sie hat eine Linie und einen Doppelstrich.
- **Die Übersicht im PDF listet Ergebnisse und zählt nichts zusammen.** Eine Gruppe kann Netto und Brutto enthalten, eine automatische Summe wäre dann falsch.
- **Deutsch.** Oberfläche, Zahlenschreibweise und Textleser sind deutsch.

## Technik

- **Rechenkern als eigenes Paket.** Alles, was falsch rechnen oder Daten verlieren kann, ist ohne Oberfläche testbar.
- **Xcode-Projekt wird erzeugt.** `project.yml` lässt sich lesen und vergleichen, eine Projektdatei kaum.
- **Sprachmodell nur auf dem Gerät und nur als Vorschlag.** In einem Versuch mit sechs Aufgaben lagen zwei richtig. Deshalb rechnet die App selbst, prüft den Vorschlag und übernimmt nichts ungefragt. An einer großen Aufgabe scheiterte es ganz, die großen Beispiele sind von Hand gebaut.
- **Messgeräte über offene Projekte.** Die Hersteller veröffentlichen ihre Protokolle nicht.
- **iCloud über `CKSyncEngine`, ein Datensatz je Blatt.** Kein eigener Server und kein Konto. Zwei Geräte stören sich nur, wenn sie dasselbe Blatt ändern.
- **Lieber eine Kopie zu viel.** Siehe [[iCloud-Abgleich]].

## Trinkgeld

Alle Funktionen bleiben kostenlos. In der App-Store-Version kann man freiwillig ein Trinkgeld geben (drei Verbrauchskäufe, gleicher Dialog wie in Blende). Es schaltet nichts frei, und die App fragt nie von selbst. Der Link zu Buy Me a Coffee steht nur im README, weil Apple für Trinkgelder in der App den In-App-Kauf verlangt.

## Lizenz

**MIT.** Die App soll kostenlos im App Store erscheinen, der Code allen offenstehen. Überlegt wurde auch, kommerzielle Nutzung zu verbieten. Damit wäre es kein Open Source im üblichen Sinn mehr, deshalb fiel die Wahl auf MIT.
