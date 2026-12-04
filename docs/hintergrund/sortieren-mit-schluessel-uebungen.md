# Sortieren mit eigenem Schlüssel — Übungen

Zwei Teilaufgaben aus dem SOI-Archiv und vier Trockenübungen. Die Aufgabe ist
dieselbe in zwei Stufen. In ihrem Text steht nirgends das Wort „sortieren".

!!! note "Du musst nichts nachschlagen"
    Alles zum Lösen steht auf dieser Seite: Geschichte, Format, Schranken und
    Beispiel. Auf soi.ch gehst du erst, wenn deine Lösung am Beispiel läuft —
    dort holst du die Eingabedaten, und dann läuft die Uhr.

!!! tip "Gerüststufe 3"
    `vorlage-stufe3.py` aus dem Ordner `vorlagen/`, wie in
    [M5](../m05-sortieren-und-suchen/uebungen.md). Leser, Hauptteil und
    Ausgabezeilen schreibst du selbst.

---

## Die Aufgabe: Kartenspiel

Du spielst ein Kartenspiel gegen Maus Stofl. Beide haben zu Beginn N Karten. Auf
jeder Karte steht eine Zahl zwischen 0 und 2N − 1, und jede dieser Zahlen kommt
**genau einmal** vor, entweder bei dir oder bei Stofl. Es gibt also nie zwei
gleiche Karten.

Das Spiel hat N Runden. In jeder Runde spielt jeder von euch eine seiner
verbleibenden Karten aus. Wer die höhere Zahl gespielt hat, gewinnt die Runde.
Eine gespielte Karte ist weg. **Du kennst die Reihenfolge, in der Stofl seine
Karten spielen wird.**

| Teilaufgabe | Schranken | Punkte | |
|---|---|---|---|
| 1 | 1 ≤ N ≤ 10³ | 20 | **dieses Modul** |
| 2 | 1 ≤ N ≤ 5 · 10⁵, bei allen ausser höchstens 10 Testfällen N ≤ 10⁴ | 20 | **dieses Modul** |
| 3 | mit einer zusätzlichen Regel | 20 | danach, freiwillig |
| 4 | mit einer zusätzlichen Regel | 20 | danach, freiwillig |
| 5 | mit einer zusätzlichen Regel | 20 | danach, freiwillig |

T = 100 wie immer. Mit den Teilaufgaben 1 und 2 sind 40 von 100 Punkten erreicht.

**Eingabe (beide Teilaufgaben).** Die erste Zeile enthält T. Jeder Testfall
besteht aus drei Zeilen: zuerst N, dann Stofls N Karten **in der Reihenfolge, in
der er sie spielt**, dann deine N Karten in beliebiger Reihenfolge.

---

### Einstieg — Teilaufgabe 1 (20 Punkte)

Du willst **alle** Runden gewinnen. Gibt es dafür eine Reihenfolge, in der du
deine Karten spielst? Wenn ja, welche? Wenn du nicht alle Runden gewinnen kannst,
ist dir egal, wie viele es sind.

**Ausgabe.** Pro Testfall eine Zeile `Case #i: No`, falls es nicht geht. Sonst
`Case #i: Yes`, gefolgt von deinen N Karten **in der Reihenfolge, in der du sie
spielst**, alles auf derselben Zeile, durch Leerzeichen getrennt. `Case #i` ist
nullbasiert, der erste Testfall ist `Case #0`.

Schranken: 1 ≤ N ≤ 10³.

```
Eingabe:                        Ausgabe:

4                               Case #0: Yes 5 1 4
3                               Case #1: Yes 1
2 0 3                           Case #2: No
1 5 4                           Case #3: No
1
0
1
1
1
0
3
2 1 3
0 5 4
```

!!! warning "Das Beispiel hat mehrere richtige Antworten"
    In `Case #0` gewinnt auch die Reihenfolge `4 1 5`. Jede gewinnende Reihenfolge
    gilt als richtige Ausgabe. `pruefe.vergleiche` vergleicht aber Zeile für
    Zeile mit der Datei und meldet dann einen Unterschied, obwohl deine Antwort
    stimmt.

    Prüf in dem Fall von Hand: Schlägt in jeder Runde deine Karte die von Stofl,
    und hast du jede deiner Karten genau einmal gespielt? Antwortet dein Programm
    bei `Case #2` und `Case #3` mit `No`, und bei `Case #1` mit `Yes 1`?

Nimm dir **25 Minuten**. Rechne vorher aus, wie viele Schritte dein Weg braucht,
und vergiss den Faktor T nicht.

??? tip "Hinweis 1 — erst selbst versuchen"
    Frag nicht: „Welche Karte spiele ich in Runde 1?"

    Dreh die Frage um. Such dir Stofls Karte, die am **schwersten zu schlagen**
    ist. Wie viele deiner Karten können sie überhaupt schlagen?

??? tip "Hinweis 2 — erst selbst versuchen"
    Nimm `Case #0` (Stofl 2, 0, 3; du 1, 5, 4). Schreib zu jeder deiner Karten
    auf, welche von Stofls Karten sie schlägt.

    Eine deiner Karten kann nur eine einzige Runde gewinnen. Spiel sie dort aus.
    Mach mit den übrigen Karten weiter. In welcher Reihenfolge hast du die Karten
    vergeben, und was haben diese Reihenfolge und Stofls Kartenwerte
    miteinander zu tun?

??? tip "Hinweis 3 — erst selbst versuchen"
    Bring Stofls Karten und deine Karten je in aufsteigende Reihenfolge und leg sie
    Stelle für Stelle nebeneinander. Ist deine Karte irgendwo nicht grösser, gibt
    es keine gewinnende Reihenfolge. Sonst ist diese Paarung eine.

    Die Ausgabe will aber die Reihenfolge der **Runden**. Beim Sortieren verlierst
    du sie, wenn du nicht vorsorgst: Wer in welcher Runde welche Karte spielt, muss
    nach dem Sortieren noch bekannt sein.

!!! success "Erst wenn deine Lösung am Beispiel läuft"
    [Kartenspiel Teilaufgabe 1 einreichen](https://soi.ch/contests/2023/round1/cardgame/#teilaufgabe-1-20-punkte)

    Ab dem Klick auf „Eingabedaten herunterladen" hast du fünf Minuten.
    Hochgeladen wird nur die Ausgabedatei, nie dein Programm.

---

### Kern — Teilaufgabe 2 (20 Punkte)

Jetzt willst du so **schlecht wie möglich** spielen. Wie viele Runden musst du
mindestens gewinnen, wenn du deine Karten in der ungünstigsten Reihenfolge
ausspielst? Die Reihenfolge selbst musst du nicht ausgeben.

**Ausgabe.** Pro Testfall eine Zeile `Case #i: M` mit der kleinstmöglichen Anzahl
Siege.

Schranken: 1 ≤ N ≤ 5 · 10⁵. Bei allen ausser höchstens 10 Testfällen gilt sogar
N ≤ 10⁴.

```
Eingabe:                        Ausgabe:

3                               Case #0: 2
3                               Case #1: 1
2 0 3                           Case #2: 0
1 5 4
1
0
1
1
1
0
```

Nimm dir **30 Minuten**. Rechne die Schrittzahl für die grossen Testfälle durch,
bevor du programmierst. Die Paarung aus Teilaufgabe 1 beantwortet diese Frage
nicht: Probier sie am Beispiel aus und vergleich mit der Ausgabe.

Die Eingabedatei ist gross: Mit bis zu 10 Testfällen zu je 10⁶ Zahlen hat sie
rund 10⁷ Zahlen. Überleg dir vorher, was das für das Einlesen heisst.

??? tip "Hinweis 1 — erst selbst versuchen"
    Zähl nicht deine Siege, sondern deine **Niederlagen**.

    Es gibt kein Unentschieden, jede Runde ist gewonnen oder verloren. Wie hängen
    Siege und Niederlagen zusammen? Und was heisst dann „möglichst wenige Siege"
    für die Niederlagen?

??? tip "Hinweis 2 — erst selbst versuchen"
    Nimm `Case #0` (Stofl 2, 0, 3; du 1, 5, 4). Welche deiner Karten können
    überhaupt verlieren, und gegen welche von Stofls Karten? Jede von Stofls
    Karten darfst du nur einmal verwenden.

    Eine deiner Karten kann gegen mehrere von Stofls Karten verlieren. Mit
    welcher paarst du sie, damit für deine übrigen Karten noch möglichst viele
    Möglichkeiten bleiben?

??? tip "Hinweis 3 — erst selbst versuchen"
    Sortier beide Kartenfolgen aufsteigend. Geh deine Karten von der kleinsten an
    durch. Such zu jeder die **kleinste noch freie Karte von Stofl, die grösser ist
    als deine**, und zähl diese Paare.

    Dein Suchzeiger auf Stofls Karten geht dabei nie zurück. Das ist der Grund,
    warum ein Durchgang bei N = 5 · 10⁵ genügt. Anders als in Teilaufgabe 1 musst
    du die Runden hier nicht mitführen, weil die Reihenfolge nicht ausgegeben
    wird.

!!! success "Erst wenn deine Lösung am Beispiel läuft"
    [Kartenspiel Teilaufgabe 2 einreichen](https://soi.ch/contests/2023/round1/cardgame/#teilaufgabe-2-20-punkte)

    Prüf vorher an einem Fall mit N = 3, den du von Hand durchrechnest, ob dein
    Ergebnis stimmt, und rechne die Schrittzahl der grossen Testfälle nach.

    Teilaufgaben 3 bis 5 gehören nicht mehr zu dieser Seite. Wer sie lösen will,
    sollte vorher die [Lösung zu Teilaufgabe 1 und 2](sortieren-mit-schluessel-loesung.md)
    kennen und sich fragen, was sich durch die zusätzliche Regel an den Schlüsseln
    ändert.

---

## Trockenübung 1 — Schlüssel schreiben

Papier. Kein Programm. Schreib zu jeder Beschreibung den Schlüssel als Tupel auf.

1. Aufgaben `(name, dauer, prioritaet)`. Priorität 1 ist die höchste und kommt
   zuerst. Bei gleicher Priorität kommt die kürzere Dauer zuerst, dann der Name.
2. Teams `(name, siege, niederlagen)`. Die meisten Siege zuerst. Bei Gleichstand die
   wenigsten Niederlagen, dann der Name.
3. Wörter. Das längste zuerst, bei gleicher Länge alphabetisch.
4. Punkte `(x, y)`. Der Punkt mit dem kleinsten Abstand zum Ursprung zuerst. Bei
   gleichem Abstand der mit dem kleineren x.

Zu Aufgabe 4:

- Warum musst du für den Vergleich der Abstände keine Wurzel ziehen?
- Sortier von Hand: `(3, 4)`, `(-1, 2)`, `(0, -5)`, `(2, 2)`, `(-4, -3)`.

## Trockenübung 2 — die Falle bei `reverse=True`

Papier. Kein Programm.

Eine Rangliste hat die Einträge `(name, punkte)`:

```
("Dina", 9)    ("Ali", 9)    ("Cem", 7)    ("Beat", 9)
```

Die meisten Punkte sollen zuerst stehen, bei gleichen Punkten der Name
alphabetisch.

1. Du sortierst die Tupel `(punkte, name)` mit `sort(reverse=True)`. Welche
   Reihenfolge der Namen kommt heraus?
2. Welche Reihenfolge ist die verlangte?
3. Nenn zwei Wege, die zum richtigen Ergebnis führen.

## Trockenübung 3 — warum ist das „No" sicher?

Papier. Kein Programm. **Erst nach Teilaufgabe 1.**

Dein Programm antwortet für einen Testfall mit `No`. Du willst sicher sein, dass
es wirklich keine gewinnende Reihenfolge gibt.

1. Alle Reihenfolgen deiner Karten durchzuprobieren, würde gehen, solange N klein
   ist. Wie viele wären es bei N = 1000, in Grössenordnungen?
2. Darum musst du stattdessen **begründen**. Angenommen, es gibt irgendeine
   gewinnende Zuordnung. Stofls Karten x und y mit x < y sind den eigenen Karten
   p und q zugeordnet, und zwar so, dass die kleinere Karte x die **grössere**
   eigene Karte bekommt, also `x ↔ q` und `y ↔ p` mit p < q. Das ist eine
   „gekreuzte" Zuordnung. Schlägt q dann y?
3. Was passiert mit beiden Runden, wenn du die Karten tauschst, also `x ↔ p` und
   `y ↔ q`? Gewinnst du sie noch?
4. Was folgt daraus für eine gewinnende Zuordnung, die gekreuzte Paare enthält,
   und warum endet das Verfahren?
5. Warum ist damit dein „No" sicher?

## Trockenübung 4 — die Gegenprobe planen

Papier. Kein Programm.

Du willst deine Lösung für Teilaufgabe 1 gegen eine Suche prüfen, die alle
Reihenfolgen durchprobiert.

1. Bis zu welchem N lohnt sich das? Rechne die Schritte für N = 7, 8 und 9
   mit je N Schritten pro Reihenfolge und T = 100 aus, und ordne sie in
   „Sekundenbruchteil", „Sekunden" oder „Minuten" ein.
2. Du vergleichst die Ausgabe der Suche mit der Ausgabe deines Programms, Zeile
   für Zeile. Warum geht das bei dieser Aufgabe schief, obwohl beide richtig
   sein können? Was prüfst du stattdessen?
3. Wie erzeugst du Zufallsfälle, die den Regeln der Aufgabe entsprechen? Beschreib
   es in zwei Sätzen, ohne Code.

---

Wenn du die Aufgaben wirklich versucht hast, findest du hier die
[Musterlösungen](sortieren-mit-schluessel-loesung.md).
