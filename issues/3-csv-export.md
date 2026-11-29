# Issue #3: CSV-Export der Check-ins in den Einstellungen

Quelle: <https://github.com/dinooo13/habit-tracker-demo/issues/3>

In den Einstellungen gibt es neben dem JSON-Backup einen Export der Check-ins als CSV-Datei. Damit lassen sich die eigenen Daten in einer Tabellenkalkulation auswerten. Der Export ist nur lesend und ändert keine Daten.

## Akzeptanzkriterien

- [ ] In den Einstellungen gibt es einen Button "Check-ins als CSV exportieren", der eine Datei `habit-checkins-<datum>.csv` herunterlädt.
- [ ] Jede Zeile enthält mindestens Datum, Habit-Name, Status (done, missed, skipped) und, falls vorhanden, den Grund und die Notiz.
- [ ] Werte mit Kommas, Anführungszeichen oder Zeilenumbrüchen werden korrekt escaped; die Datei öffnet sich in Excel und Numbers mit korrekten Umlauten.
- [ ] Ohne Check-ins ist der Button deaktiviert oder es erscheint ein Hinweis statt einer leeren Datei.
- [ ] Die CSV-Erzeugung ist mit Unit-Tests abgedeckt, der Download mit einem E2E-Test.
