# Experimentelle Funktionen

Experimentelle Funktionen sind **nicht geprüft**, aber seit 1.1.1 **immer aktiv und sichtbar**. Es gibt keinen Hauptschalter und keine Karten-Option `show_experimental` mehr; alte gespeicherte Werte werden ignoriert. Jede Funktion trägt in der Karte das Badge „Experimentell“ (grüner Haken: funktioniert, rotes Kreuz: Problem); nach einer Rückmeldung verschwindet es für diese Version. Die Liste aller experimentellen Funktionen steht in der Karte unter Einstellungen. Ob eine Funktion geprüft ist, entscheidet allein Thorsten.

## Aktuell experimentell

| Funktion | Schlüssel | Seit | Warum experimentell | Testschritte |
|---|---|---|---|---|
| Notification Center | `notification_center` | 1.1.0 | Nur gegen simulierte Daten geprüft, nicht mit einem echten Notification Center. | 1. In der Integration (Konfigurieren, Schritt „Experimentelle Funktionen“) oder in der Karte das Notification Center einschalten (seit 1.1.1 Standard an). 2. In der Karte (Zahnrad → Notification Center) "Verbindung verloren" einschalten und prüfen, ob die Meldung erscheint. 3. Einen Eintrag der Art "System" auslösen und prüfen, ob genau eine Meldung ankommt. 4. Verbindung wiederherstellen und prüfen, ob die Verbindungsmeldung geschlossen wird. 5. Rückmeldung mit FRITZ!OS-Version geben. |

**Vor dem Abschalten:** Schalte zuerst die Meldungsarten im Notification Center aus. Beim Abschalten werden offene Meldungen nicht geschlossen.

## Geprüft (ehemals experimentell)

Noch keine.
