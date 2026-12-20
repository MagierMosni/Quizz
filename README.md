# Quizz

Browserquiz mit bis zu zehn zufällig ausgewählten Fragen pro Runde. Zur Auswahl stehen Allgemeinwissen, Geografie, Sport, Geschichte und IP-Netze.

## Einstieg

`index.html` in einem Browser öffnen und eine Kategorie wählen. Die Dateien werden direkt geladen. Eine Paketinstallation entfällt.

## Aufbau

- `index.html` enthält die Auswahl und lädt die Fragensätze vor `script.js`.
- `script.js` steuert Auswahl, Antworten und Punktestand. `style.css` gestaltet die Seite.
- `quizzes/geo.js` zeigt das Format. `bvb.js` und `test.js` sind aktuell nicht eingebunden.

Beispiel für einen Eintrag in `questions` (der Index beginnt bei null)

```js
{ q: "Wie viel ist 2 + 3?", a: ["4", "5", "6", "7"], correct: 1 }
```

## Prüfung

Eine Runde mit richtigen und falschen Antworten durchspielen. Danach die Kategorie wechseln und prüfen, ob die neue Runde bei null Punkten beginnt. Bei neuen Fragen den Index mit der sichtbaren Antwort abgleichen.

## Mitarbeit

Die [Projekthinweise](AGENTS.md) beschreiben den Umgang mit Änderungen und Testdaten.
