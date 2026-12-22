## Anordnung

Ab 760 Punkten Breite schwebt der Zettel links über der Fläche. Darunter zeigt die App eines von beiden, umgeschaltet wird oben rechts. Die Maße des Zettels stehen in `PaperSize`, am Mac feiner als auf iPhone und iPad.

## Fläche

`CanvasLayout` ordnet Karten nach Tiefe: Eingaben oben, Ergebnisse unten. Karten sind so hoch wie ihre Formel. Die gemessenen Höhen fließen ins Layout ein.

Gruppen liegen nebeneinander, wenn Platz ist. Eine Gruppe steht dabei nie höher als das, worauf sie aufbaut, damit Fäden nach unten führen. „Alles zeigen“ probiert mehrere Aufteilungen durch und nimmt die, die am größten ins Bild passt.

Unter 50 % Zoom zeigen Karten nur Name und Ergebnis. Ihre Größe ändert sich nicht, damit beim Zoomen nichts springt.

Wer eine Karte von Hand verschiebt, legt damit alle fest. „Ordnen“ gibt sie wieder frei.

## Zoom

SwiftUIs `ScrollView` kann nicht zoomen, deshalb liegt die Fläche in einer `UIScrollView` (`ZoomCanvas`). Nach dem Zoomen werden die Karten in der neuen Auflösung gezeichnet. Fäden sind einfache `Path`: Ein großes `Canvas` wird in der verkleinerten Ansicht abgeschnitten.

## Gesten

- **An einer Zahl ziehen** ändert sie, dazu erscheint eine Kurve des Endergebnisses.
- **Am Kreis einer Karte ziehen** spannt einen Faden zu einer anderen Karte. Gleiche Einheiten werden addiert, alles andere malgenommen. Sind beide Werte gleich, fragt die App, was gemeint ist.
- **Eine Zeile im Zettel halten und ziehen:** zwischen zwei Zeilen sortiert, auf einer Zeile verknüpft, mit denselben Regeln wie ein Faden. Die gezogene Zeile wird zur Karte, ein Rahmen mit „Verknüpfen“ oder eine Linie zeigt, was beim Loslassen passiert. Am Rand scrollt der Zettel mit.
- **Mit dem Apple Pencil** beginnt ein Faden überall auf der Karte. Am echten Gerät ist das noch nicht geprüft.
- **Eine Karte bewegen:** am Mac sofort, auf iPhone und iPad nach kurzem Halten, damit Scrollen möglich bleibt.

Die Gesten sind UIKit-Erkenner, weil sie dem Scrollen den Vortritt lassen können. `DragGesture` kann das nicht. Oft bekommt die Karte die Berührung und nicht der Kreis. Deshalb erkennt die Karte selbst, ob ein Zug auf dem Kreis beginnt.

Eine `List` meldet das Ablegen auf einzelnen Zeilen nicht. Deshalb liegt eine unsichtbare Fläche darüber (`RowLanding`), die Berührungen durchlässt, nur auf Ziehvorgänge hört und die Zeile selbst bestimmt.

Die Zurück-Geste von iOS funktioniert in der App nur vom Bildschirmrand. Sonst finge sie das Ziehen nach rechts ab.

## Text eingeben

„Abc“ öffnet ein Textfeld für Namen und Rechnungen. Ein Name oder etwas wie „+ Zubehör“ landet am Cursor der gewählten Formel, eine ganze Rechnung wird eine neue Zeile. Beim Tippen erscheinen passende Namen. Die Eingabetaste ergänzt den ersten, wo die Rechnung auf einen Wert wartet („+ Zub“), sonst gilt das Wort als Erläuterung („200 € für die Wand“). Die Vorschau zeigt immer, was übernommen wird.

## Teilen

`SharedPaper` zeichnet Blätter für PDF und Bild, schwarz auf weiß. Das PDF hat A4-Seiten. Passt eine Rechnung nicht auf eine Seite, beginnt sie mit einer Übersicht der Gruppen und der fixierten Endsumme. Gruppen bleiben zusammen, wenn sie auf eine Seite passen, sonst steht auf der nächsten „(Fortsetzung)“. Ein Bild ist mindestens eine A4-Seite hoch und wächst bei langen Rechnungen.

## Formeln

- **Einfach:** Verweise sind farbige Kapseln, Klammern und Funktionen graue Blöcke. Lange Formeln brechen um und rücken ein.
- **Mathematisch:** Bruchstriche und ⌈ ⌉ für Aufrunden.

Jede Variable, die eine andere Zeile benutzt, bekommt einmal eine Farbe und behält sie im ganzen Blatt. Ein Klick in eine Formel setzt den Cursor an die nächste sinnvolle Stelle, auch in verschachtelten Klammern.
