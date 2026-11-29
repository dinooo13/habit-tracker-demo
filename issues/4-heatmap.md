# Issue #4: Heatmap im GitHub-Stil pro Habit

Quelle: <https://github.com/dinooo13/habit-tracker-demo/issues/4>

Auf der Seite eines Habits (`/app/habits/[id]`) soll oberhalb des Bearbeitungsformulars eine Heatmap im Stil der GitHub-Contributions zeigen, an welchen Tagen das Habit erledigt wurde. So sieht man Serien und Lücken über mehrere Monate auf einen Blick. Die Darstellung kommt ohne neue Abhängigkeiten aus.

## Akzeptanzkriterien

- [ ] Die Habit-Seite zeigt eine Heatmap der letzten 12 Monate mit einer Zelle pro Tag, gruppiert nach Wochen.
- [ ] Die Farbe unterscheidet mindestens erledigt, verpasst, übersprungen und nicht fällig; Pausen sind erkennbar.
- [ ] Der Wochenbeginn folgt der Einstellung in den Settings.
- [ ] Ein Tooltip oder Label nennt Datum und Status, und die Heatmap ist per Tastatur und Screenreader nutzbar.
- [ ] Die Heatmap funktioniert im Hell- und Dunkelmodus und auf dem Handy, ohne die Seite horizontal scrollen zu lassen.
