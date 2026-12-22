> **Stand:** nur mit nachgebildeten Geräten im Simulator geprüft, mit keinem echten.

| Protokoll | Geräte | Quelle |
| --- | --- | --- |
| `leicaX` | Leica DISTO X-Reihe | [dsisnero/disto](https://github.com/dsisnero/disto) (MIT) |
| `leicaD` | Leica DISTO D-Reihe | ebenda |
| `boschGLM` | Bosch GLM | [emlama/glm-mcp](https://github.com/emlama/glm-mcp) (MIT) |
| `boschPLR` | Bosch PLR | [Kriechi/ble-bosch-plr-30-c](https://github.com/Kriechi/ble-bosch-plr-30-c) (MIT) |

Kein Hersteller hat diese Protokolle veröffentlicht. Welches gilt, entscheidet die App an den Diensten des Geräts und nicht an seinem Namen. So können auch STABILA-Geräte funktionieren, die das Leica-Protokoll unter eigenem Namen sprechen sollen. Belegt ist das nicht.

Spricht ein Gerät keines davon, steht im Protokoll der App, was es anbietet. Dann bleibt der **Tastaturmodus**: Das Gerät tippt den Wert wie eine Tastatur. `KeyBurst` erkennt das am Tempo.

## Was mit einem Messwert geschieht

1. Fehlt in der Rechnung eine Zahl, füllt er die Lücke.
2. Enthält die Zeile nur einen Wert derselben Art, ersetzt er ihn.
3. Sonst bekommt er eine eigene Zeile. Eine fertige Rechnung ändert er nie.

Danach springt die App zum nächsten Feld, das auf ein Maß wartet. Doppelt gesendete Werte erkennt sie am Zähler, falls das Gerät mitzählt.
