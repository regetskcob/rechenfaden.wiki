> **Stand:** gebaut und in den Regeln getestet, aber abgeschaltet (`ICLOUD_SYNC: "NO"` in `project.yml`). Mit echten Geräten und iCloud ist er noch nicht erprobt.

## Regel

**Keine Rechnung geht verloren.** Im Zweifel gibt es eine Kopie zu viel.

| Lage | Was passiert |
| --- | --- |
| Nur ein Gerät hat geändert | Diese Fassung gilt überall. |
| Beide haben geändert | Die neuere behält ihren Platz, die andere bleibt als „… (andere Fassung)“. |
| Hier geändert, dort gelöscht | Das Blatt bleibt. |
| Nur Farben, Kartenplätze oder Klappzustand unterscheiden sich | Keine Kopie. |
| Dieselben Beispiele auf mehreren Geräten | Sie werden zu einem Blatt. |
| Leeres neues Blatt | Es wartet, bis etwas darin steht. |
| iCloud-Daten in den Einstellungen gelöscht | Die Blätter bleiben auf dem Gerät und gehen erst wieder hoch, wenn sie bearbeitet werden. |

## Aufteilung

`SyncBook` im Kit entscheidet und weiß nichts von iCloud. Es merkt sich zu jedem Blatt die letzte gemeinsame Fassung und erkennt daran, wer etwas geändert hat. `CloudSync` in der App führt aus, mit Apples `CKSyncEngine`.

Je Blatt gibt es einen Datensatz in der privaten Datenbank. Der Inhalt liegt in einem verschlüsselten Feld. Vor dem ersten Kontakt mit iCloud legt die App eine Sicherung an (`blaetter.vor-icloud.json`).

Jeder Datensatz trägt eine Formatnummer. Ist sie höher, als die App sie kennt, lässt sie ihn in Ruhe und holt ihn nach dem nächsten Update neu.

## Einschalten

1. Container im eigenen Entwicklerkonto anlegen und in `CloudSync.swift` und `Entitlements/*-YES.entitlements` eintragen. Ein Container lässt sich nicht wieder löschen.
2. `ICLOUD_SYNC` auf `"YES"` setzen und das Projekt neu erzeugen.
3. Vor TestFlight und App Store das Schema in die Produktionsumgebung übernehmen.
