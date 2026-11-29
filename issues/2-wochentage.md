# Issue #2: Insights-Karte: stärkster und schwächster Wochentag

Quelle: <https://github.com/dinooo13/habit-tracker-demo/issues/2>

Die Insights-Seite bekommt eine neue Karte, die zeigt, an welchem Wochentag man seine Habits am zuverlässigsten erledigt und an welchem am seltensten. So erkennt man Muster, etwa dass der Montag regelmäßig wegbricht. Grundlage sind die vorhandenen Check-ins, ohne neue Datenfelder.

## Akzeptanzkriterien

- [ ] Die Karte zeigt den stärksten und den schwächsten Wochentag mit der jeweiligen Erfüllungsquote in Prozent.
- [ ] Gezählt werden nur Tage, an denen ein Habit laut Zeitplan fällig war; Pausen und übersprungene Tage verfälschen die Quote nicht.
- [ ] Die Karte folgt dem gewählten Zeitraum der Insights-Seite (7 Tage, 30 Tage, gesamt).
- [ ] Bei zu wenigen Daten zeigt die Karte einen verständlichen Hinweis statt irreführender Werte.
- [ ] Die Berechnung liegt als reine Funktion in `app/utils/domain/stats.ts` und ist mit Unit-Tests abgedeckt.
