# Issue #1: Kategorien für Habits mit Filter

Quelle: <https://github.com/dinooo13/habit-tracker-demo/issues/1>

Habits sollen sich einer Kategorie zuordnen lassen (z. B. Gesundheit, Lernen, Arbeit), damit man bei vielen Habits den Überblick behält. Auf der Today-Ansicht und in der Habit-Liste kann man nach einer Kategorie filtern. Die Daten bleiben wie bisher lokal im Browser.

## Akzeptanzkriterien

- [ ] Beim Anlegen und Bearbeiten eines Habits lässt sich eine Kategorie auswählen oder leer lassen; die Zuordnung überlebt Neuladen der Seite.
- [ ] Auf der Today-Ansicht und in der Habit-Liste kann man nach Kategorie filtern. Der aktive Filter steht in der URL (z. B. `?category=…`) und bleibt nach Neuladen und beim Teilen des Links erhalten.
- [ ] Sinnvolle Leerzustände bei aktivem Filter: Wenn keine Habits der Kategorie heute fällig oder offen sind, erklärt die Ansicht genau das und bietet an, den Filter zurückzusetzen. Sie behauptet nicht, alles sei erledigt, wenn noch Habits offen sind.
- [ ] Alte Backups ohne Kategorien lassen sich weiterhin importieren; bestehende Daten im Browser bleiben nach dem Update erhalten.
- [ ] Unit- und E2E-Tests decken Zuordnung, Filter in der URL und Neuladen ab; Lint, Typecheck und Tests sind grün.
