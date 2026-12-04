# Sortieren mit eigenem Schlüssel

[M5](../m05-sortieren-und-suchen/index.md) zeigt, dass Sortieren Entscheidungen
lokal macht. Dort bleibt eine Frage offen: Was machst du, wenn **mehrere
Eigenschaften** zählen? Und woher weisst du, dass die Reihenfolge, die du
gewählt hast, wirklich die beste ist?

Diese Seite beantwortet beides, ohne eine bestimmte Aufgabe zu lösen. Sie ist
optional und baut nur auf M5 auf.

**Auf dieser Seite:** [Sortieren nach eigenem Schlüssel](#sortieren-nach-eigenem-schlussel)
· [Eine Reihenfolge begründen](#eine-reihenfolge-begrunden)

---

## Sortieren nach eigenem Schlüssel

### Worum es geht

Du hast ein Regal und fünf Bücher. Jedes hat einen Titel und eine Höhe in
Zentimetern:

```
Mathe 24    Atlas 31    Krimi 20    Lexikon 31    Gedichte 20
```

Die Bücher sollen **von hoch nach tief** stehen. Bei gleicher Höhe gilt das
Alphabet. Eine Zahl allein sortierst du mit `sort()`. Hier hängen zwei Werte an
jedem Element, und sie laufen in verschiedene Richtungen: die Höhe absteigend,
der Titel aufsteigend.

### Die Idee

> **Kernsatz:** `sort()` vergleicht nie die Elemente selbst, sondern nur ihre
> **Schlüssel**. Der Schlüssel ist die Antwort auf die Frage, die du an jedes
> Element stellst. Du bestimmst die Frage, Python übernimmt den Rest.

Der Schlüssel darf ein einzelner Wert sein oder ein Tupel aus mehreren. Bei einem
Tupel zählt zuerst der erste Wert, und nur bei Gleichstand der zweite, dann der
dritte und so weiter.

> **Analogie:** Eine Bibliothek kann dieselben Bücher nach Autorin, Thema oder
> Grösse aufstellen. Die Bücher bleiben gleich, nur die Frage ändert sich, und
> damit die Reihenfolge.
>
> **Bruchstelle:** Im Regal entscheidest du bei zwei gleich grossen Büchern aus dem
> Bauch. `sort()` hat keinen Bauch. Für jeden Gleichstand braucht es eine
> ausdrückliche Regel. Fehlt sie, gilt die Reihenfolge aus der Eingabe, und das ist
> selten das, was du wolltest.

### An einem Beispiel

Die Frage an jedes Buch lautet: „Wie hoch bist du, und wie heisst du?" Weil die
Höhe **absteigend** laufen soll, schreibst du sie mit Minus. Aus 31 wird −31, und
aufsteigend sortiert steht −31 vor −24.

```
Buch        Schlüssel
Mathe       (-24, Mathe)
Atlas       (-31, Atlas)
Krimi       (-20, Krimi)
Lexikon     (-31, Lexikon)
Gedichte    (-20, Gedichte)
```

Aufsteigend nach diesen Schlüsseln:

```
(-31, Atlas)    (-31, Lexikon)    (-24, Mathe)    (-20, Gedichte)    (-20, Krimi)
```

Bei −31 gibt es Gleichstand. Dann entscheidet der Titel: Atlas vor Lexikon. Dasselbe
bei −20: Gedichte vor Krimi. Das Regal von links nach rechts:

```
Atlas 31   Lexikon 31   Mathe 24   Gedichte 20   Krimi 20
```

### Im Code

```python
buecher = [("Mathe", 24), ("Atlas", 31), ("Krimi", 20),
           ("Lexikon", 31), ("Gedichte", 20)]


def schluessel(buch):
    titel = buch[0]
    hoehe = buch[1]
    return (-hoehe, titel)


buecher.sort(key=schluessel)
print(buecher)
```

`schluessel` ist eine gewöhnliche Funktion. Du übergibst sie `sort()` **ohne
Klammern**. Python ruft sie dann selbst auf, einmal pro Element, und sortiert nach
dem, was zurückkommt. Die Elemente in der Liste bleiben unverändert.

Das Minus geht nur bei Zahlen. Bei Text hilft eine Eigenschaft, die du aus M5
kennst: `sort()` ist **stabil**. Elemente mit gleichem Schlüssel behalten ihre
Reihenfolge. Du sortierst darum zweimal, zuerst nach dem unwichtigeren Kriterium:

```python
buecher = [("Mathe", 24), ("Atlas", 31), ("Krimi", 20),
           ("Lexikon", 31), ("Gedichte", 20)]


def nach_titel(buch):
    return buch[0]


def nach_hoehe(buch):
    return buch[1]


buecher.sort(key=nach_titel)
buecher.sort(key=nach_hoehe, reverse=True)
print(buecher)
```

Der zweite Durchgang ordnet nur nach der Höhe. Bei gleicher Höhe lässt er die
Titelreihenfolge aus dem ersten Durchgang stehen. Es kommt dasselbe heraus wie mit
dem Tupel-Schlüssel.

### Laufzeit

Sortieren kostet O(N log N). Die Schlüsselfunktion läuft einmal pro Element und
kommt mit O(N) dazu. Das fällt nicht ins Gewicht.

Mit T = 100 Testfällen:

| N pro Testfall | Schritte pro Testfall | mal T | Grössenordnung |
|---|---|---|---|
| 10⁴ | rund 10⁴ · 13 ≈ 1,3 · 10⁵ | rund 10⁷ | Sekundenbruchteil |
| 10⁵ | rund 10⁵ · 17 ≈ 1,7 · 10⁶ | rund 10⁸ | Sekunden |

Teuer wird es erst, wenn die Schlüsselfunktion selbst eine Schleife über alle
Daten macht. Dann steckt in jedem der N Aufrufe ein O(N), und aus O(N log N)
wird O(N²). Das ist eine [versteckte Schleife](../m03-laufzeitdenken/index.md#versteckte-schleifen).

### Woran du es erkennst

- In der Aufgabe stehen zwei oder mehr Eigenschaften, und die Antwort hängt von
  einer **Reihenfolge** ab, nicht nur von einem Wert.
- Der Text enthält Wendungen wie „bei Gleichstand", „zuerst die ..., dann die ...".
  Jede davon ist ein Eintrag im Schlüssel.
- Eine Eigenschaft ist nicht gegeben, sondern lässt sich **ausrechnen**, etwa ein
  Quotient oder eine Differenz aus zwei Eingabewerten. Der Schlüssel ist dann diese
  Rechnung.

### Typische Fallen

- **`x = liste.sort()` macht aus `x` nichts.** `sort()` ändert die Liste und gibt
  `None` zurück. Wer das Ergebnis speichern will, nimmt `sorted()`.
- **`reverse=True` dreht auch die Gleichstandsregel.** Für `(hoehe, titel)` mit
  `reverse=True` steht Lexikon vor Atlas, nicht Atlas vor Lexikon. Bei gemischten
  Richtungen darum Minus oder zwei Durchgänge.
- **Gleichstand nicht geregelt.** Dann gilt die Eingabereihenfolge. Verlangt die
  Aufgabe eine eindeutige Ausgabe, etwa „bei Gleichstand der kleinere Index", muss
  der Index in den Schlüssel.
- **Klammern an der falschen Stelle.** `key=schluessel()` ruft die Funktion sofort
  auf und gibt `sort()` ihr Ergebnis statt der Funktion. `key=schluessel` ist richtig.
- **Quotienten als Kommazahl.** Python rechnet `a / b` mit Kommazahlen, und die sind
  bei sehr grossen Werten ungenau. Zwei verschiedene Brüche können dann gleich
  aussehen. Exakt geht `Fraction` aus dem Modul `fractions` der Standardbibliothek.

---

## Eine Reihenfolge begründen

### Worum es geht

Der Schlüssel ist schnell geschrieben. Die schwere Frage ist, **welcher**. Meistens
liegt eine Vermutung nahe, etwa „das Grosse zum Grossen". Ob sie stimmt, sagt dir
das Programm nicht. Es sortiert auch nach einem falschen Schlüssel fehlerlos.

Ein Marktstand hat vier Plätze, an denen unterschiedlich viele Leute vorbeigehen:

```
Platz:   A    B    C    D
Leute:   10   3    8    5
```

Vier Waren, jede bringt pro Kunde einen anderen Gewinn in Franken:

```
Ware:    Honig   Käse   Brot   Eier
Gewinn:  4       9      2      7
```

Jede Ware kommt auf genau einen Platz. Der Tagesgewinn ist die Summe aus
**Gewinn mal Leute**. Welche Ware gehört wohin?

### Die Idee

> **Kernsatz:** Wenn zwei Elemente in der falschen Reihenfolge stehen, tauschst du
> sie. Wird dadurch nie etwas schlechter, dann ist die sortierte Reihenfolge
> mindestens so gut wie jede andere. Das ist ein **Austauschargument**.

Du beweist nicht für alle 24 Anordnungen einzeln, dass sie schlechter sind. Du
zeigst nur, dass ein einziger Tausch zweier Elemente nie schadet. Aus dieser einen
Aussage folgt der Rest.

> **Analogie:** Du räumst eine Schublade auf. Jedes Mal, wenn du zwei Dinge findest,
> die falsch herum liegen, drehst du sie um. Irgendwann liegt nichts mehr falsch,
> und du hast nie eine Unordnung hinzugefügt.
>
> **Bruchstelle:** In der Schublade zählt die Ordnung selbst. Beim Austauschargument
> zählt nur, ob der **Tausch den Wert verbessert oder gleich lässt**. Dass sortiert
> schön aussieht, beweist nichts. Und das Argument muss für jede Aufgabe neu
> geprüft werden: Was für die Summe der Produkte gilt, gilt nicht automatisch für
> eine andere Rechnung.

### An einem Beispiel

Zuerst der Tausch im Kleinen. Zwei Waren mit Gewinn x und y, wobei x kleiner ist
als y. Zwei Plätze mit p und q Leuten, wobei p kleiner ist als q.

```
gerade:    x bei p,  y bei q      Gewinn  x*p + y*q
gekreuzt:  x bei q,  y bei p      Gewinn  x*q + y*p

Unterschied  (x*p + y*q) - (x*q + y*p)  =  (y - x) * (q - p)
```

Beide Klammern sind nicht negativ. Der Unterschied ist also null oder positiv. Die
gerade Zuordnung, die grosse Ware am grossen Platz, ist **nie schlechter**.

Jetzt von Hand an den vier Waren. Wir starten mit einer beliebigen Zuordnung:

```
Platz:    A(10)  B(3)  C(8)  D(5)
Ware:      4      9     2     7        4*10 + 9*3 + 2*8 + 7*5 = 118
```

Honig (4) steht am vollen Platz A, Käse (9) am leeren Platz B. Das ist gekreuzt.
Tausch: Gewinn plus (9 − 4) · (10 − 3) = 35.

```
Ware:      9      4     2     7        = 153
```

Eier (7) stehen am Platz D mit 5 Leuten, Brot (2) am Platz C mit 8. Auch gekreuzt.
Tausch: plus (7 − 2) · (8 − 5) = 15.

```
Ware:      9      4     7     2        = 168
```

Honig (4) bei 3 Leuten und Brot (2) bei 5 Leuten. Tausch: plus (4 − 2) · (5 − 3) = 4.

```
Ware:      9      2     7     4        = 172
```

Jetzt steht keine Ware mehr gekreuzt. Jeder Tausch hat die Zahl der gekreuzten
Paare verkleinert, deshalb endet das Verfahren. Das Ergebnis: Gewinne aufsteigend
2, 4, 7, 9 gegen Leute aufsteigend 3, 5, 8, 10. **Beide Listen sortieren und
Stelle für Stelle zusammenlegen**, das war alles.

### Im Code

```python
gewinne = [4, 9, 2, 7]
leute = [10, 3, 8, 5]

gewinne.sort()
leute.sort()

summe = 0
for i in range(len(gewinne)):
    summe += gewinne[i] * leute[i]

print(summe)
```

Eine Vermutung hat damit ein Argument. **Prüfen solltest du sie trotzdem**,
bevor du ihr einen ganzen Wettbewerb anvertraust, und zwar gegen eine
Lösung, die alles ausprobiert (Brute Force, siehe [M2](../m02-vollstaendige-suche/index.md)).
Dafür gibt es in der Standardbibliothek `itertools.permutations`, das alle
Anordnungen einer Liste erzeugt. Jede Anordnung ist ein Tupel.

```python
import itertools
import random


def schnell(gewinne, leute):
    a = sorted(gewinne)
    b = sorted(leute)
    summe = 0
    for i in range(len(a)):
        summe += a[i] * b[i]
    return summe


def alles_probieren(gewinne, leute):
    beste = 0
    for anordnung in itertools.permutations(leute):
        summe = 0
        for i in range(len(gewinne)):
            summe += gewinne[i] * anordnung[i]
        if summe > beste:
            beste = summe
    return beste


random.seed(1)
gegenbeispiel_gefunden = False
for versuch in range(500):
    n = random.randint(1, 6)
    gewinne = []
    leute = []
    for i in range(n):
        gewinne.append(random.randint(1, 20))
        leute.append(random.randint(1, 20))
    if schnell(gewinne, leute) != alles_probieren(gewinne, leute):
        print("Gegenbeispiel:", gewinne, leute)
        gegenbeispiel_gefunden = True
        break

if not gegenbeispiel_gefunden:
    print("500 Zufallsfaelle: beide Wege stimmen ueberein")
```

Gibt es ein Gegenbeispiel, stimmt die Vermutung nicht, und ein einziges genügt.
Gibt es keines, ist das **kein Beweis**, aber zusammen mit dem Austauschargument
bist du auf sicherem Boden.

### Laufzeit

Der schnelle Weg sortiert zweimal: O(N log N). Der Weg, der alles ausprobiert,
prüft N! Anordnungen und rechnet bei jeder N Produkte aus, also O(N! · N)
Schritte:

| N | N! · N | Grössenordnung |
|---|---|---|
| 8 | rund 3 · 10⁵ | Sekundenbruchteil |
| 10 | rund 4 · 10⁷ | Sekunden |
| 12 | rund 6 · 10⁹ | Minuten |
| 15 | rund 2 · 10¹³ | Wochen |

Beim Testen heisst das: nur kleine Fälle, N bis 6 oder 7, dafür viele. Ein
Brute-Force-Test mit N = 15 läuft nicht mehr fertig. Mit sechs Elementen
fällt ein falscher Schlüssel trotzdem fast immer auf.

### Wann du es brauchst

Das ist keine Technik, die man an Signalen im Aufgabentext erkennt, sondern eine
Gewohnheit. Sie gilt **jedes Mal, wenn du eine Sortierreihenfolge vermutest**,
und zwar an einer festen Stelle im Ablauf: nach dem Einfall, vor der ersten
Zeile Code.

Du hast sie übersprungen, wenn du dich dabei ertappst:

- Du hast die Vermutung an zwei Beispielen von Hand geprüft und hältst sie damit
  für sicher. Zwei Beispiele können zufällig passen.
- Du sagst „das ist doch logisch" und kannst nicht erklären, **was passiert, wenn
  zwei Elemente vertauscht sind**.
- Dein Programm läuft durch, aber du hast keine zweite Lösung, mit der du es
  vergleichen könntest.

### Typische Fallen

- **Plausibel ist nicht richtig.** Ein Beispiel, das passt, beweist nichts. Ein
  Gegenbeispiel widerlegt alles.
- **Ein Beispiel, bei dem die Vermutung scheitert.** Du willst den Betrag 6 mit
  möglichst wenigen Münzen zahlen. Es gibt Münzen zu 1, 3 und 4. Wer immer die
  grösste passende Münze nimmt, zahlt 4 + 1 + 1, also drei Münzen. Zwei Münzen
  zu je 3 genügen. „Das Grösste zuerst" ist hier falsch. Ein Brute-Force-Test
  hätte es sofort gezeigt.
- **Das falsche Kriterium.** Sortieren nach Gewinn, nach Leuten oder nach dem
  Produkt beider sind drei verschiedene Fragen. Zuerst kommt die Frage, was ein
  Tausch bewirkt, und erst daraus das Kriterium.
- **Gleichstand vergessen.** Das Argument zeigt „nicht schlechter", nicht „besser".
  Bei gleichen Werten gibt es mehrere beste Anordnungen. Fragt die Aufgabe nach
  der Anordnung selbst, nicht nach dem Wert, braucht sie eine Regel dafür.

---

## Prüfe dich selbst

??? success "Vergleiche deine Antwort — Frage 1"
    **Du sortierst eine Liste von Tupeln `(name, punkte)` so, dass die meisten
    Punkte zuerst stehen und bei gleichen Punkten der Name alphabetisch kommt.
    Schreibe den Schlüssel.**

    `(-punkte, name)`. Das Minus dreht die Punkte um, der Name steht an zweiter
    Stelle und entscheidet nur bei Gleichstand.

    Mit `reverse=True` und dem Schlüssel `(punkte, name)` käme bei Gleichstand der
    Name in der **falschen** Richtung, Z vor A.

??? success "Vergleiche deine Antwort — Frage 2"
    **Eine Kollegin schreibt `sortiert = zahlen.sort()` und bekommt beim Ausgeben
    `None`. Was ist passiert, und was ist mit `zahlen`?**

    `sort()` ändert die Liste an Ort und Stelle und gibt `None` zurück. `zahlen`
    ist also sortiert, nur das Ergebnis steht nicht in `sortiert`.

    Entweder `zahlen.sort()` und danach mit `zahlen` weiterarbeiten, oder
    `sortiert = sorted(zahlen)`, wenn das Original bleiben soll.

??? success "Vergleiche deine Antwort — Frage 3"
    **Beim Marktstand stehen die Leute 2, 5 und die Gewinne 3, 4. Wie viel
    Gewinn bringt die beste, wie viel die schlechteste Zuordnung? Was folgt
    daraus für den Unterschied zwischen beiden?**

    Beste: 3 · 2 + 4 · 5 = 26. Schlechteste: 3 · 5 + 4 · 2 = 23. Der Unterschied
    ist 3. Mit dem Austauschargument gerechnet: (4 − 3) · (5 − 2) = 3.

    Der Tausch ändert den Gewinn also genau um das Produkt der beiden
    Abstände. Sind die Waren oder die Plätze gleich, ist der Unterschied null,
    und es ist egal, wie du sie legst.

??? success "Vergleiche deine Antwort — Frage 4"
    **Du vermutest, dass für ein Problem „nach X sortieren" die beste Reihenfolge
    liefert. Du hast drei Beispiele von Hand geprüft, alle stimmen. Reicht das?
    Was tust du als Nächstes?**

    Nein. Drei Beispiele von Hand können zufällig passen, vor allem, wenn sie klein
    und schön gewählt sind.

    Als Nächstes zwei Dinge: Frag, was ein Tausch zweier Nachbarn bewirkt. Wenn du
    das nicht beantworten kannst, hast du noch kein Argument. Und schreib eine
    Lösung, die **alle** Anordnungen für kleine N durchprobiert, und vergleiche
    beide an vielen Zufallsfällen. Ein Gegenbeispiel genügt, um deine Vermutung
    zu verwerfen.

---

## Übungen

Dazu gibt es [Übungen](sortieren-mit-schluessel-uebungen.md): zwei
Teilaufgaben der Aufgabe „Kartenspiel" aus der Runde 2022/2023 und vier
Trockenübungen. In der Aufgabe steht nirgends, dass man sortieren soll.

---

Zurück zu [M5 — Sortieren und Suchen](../m05-sortieren-und-suchen/index.md).
