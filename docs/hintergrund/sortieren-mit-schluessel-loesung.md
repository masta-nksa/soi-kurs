# Sortieren mit eigenem Schlüssel — Musterlösungen

Diese Seite verrät die Lösung. Hast du es wirklich selbst versucht?

---

## Kartenspiel, Teilaufgabe 1

### Der Gedankengang

Jede Runde braucht eine eigene Karte von dir, und sie muss grösser sein als die
von Stofl in dieser Runde. Die Reihenfolge der Runden ist vorgegeben, die
Zuordnung der Karten ist deine Wahl.

Die Rundennummer ist für die Frage „geht es?" unwichtig. Wichtig ist nur, welche
Karten gegeneinander antreten. Du darfst die Runden deshalb nach Stofls
Kartenwert umordnen, solange du die Rundennummer mitnimmst. Dann gilt:

> Sortiere Stofls Karten aufsteigend und deine auch. Die i-kleinste von dir spielt
> gegen die i-kleinste von Stofl. Ist irgendwo deine Karte kleiner, gibt es
> **keine** Reihenfolge, mit der du alle Runden gewinnst.

Warum das nichts übersieht, steht weiter unten. Zuerst das Programm.

### Das Programm

```python
import pruefe

EINGABE = "bsp_ein.txt"
# EINGABE = "input.txt"
AUSGABE = "output.txt"

with open(EINGABE, encoding="utf-8") as datei:
    tokens = datei.read().split()

position = 0


def zahl():
    global position
    position = position + 1
    return int(tokens[position - 1])


def loese_teil1(n, stofl, meine):
    # Stofls Karten zusammen mit der Runde, in der er sie spielt.
    mit_runde = []
    for runde in range(n):
        mit_runde.append((stofl[runde], runde))

    mit_runde.sort()
    meine.sort()

    # Fuer jede Runde die Karte, die ich dort spiele.
    reihenfolge = []
    for runde in range(n):
        reihenfolge.append(0)

    for rang in range(n):
        stofls_karte = mit_runde[rang][0]
        runde = mit_runde[rang][1]
        if meine[rang] < stofls_karte:
            return None
        reihenfolge[runde] = meine[rang]

    return reihenfolge


zeilen = []

T = zahl()
for fall in range(T):
    N = zahl()
    stofl = []
    for i in range(N):
        stofl.append(zahl())
    meine = []
    for i in range(N):
        meine.append(zahl())

    reihenfolge = loese_teil1(N, stofl, meine)
    if reihenfolge is None:
        zeilen.append("Case #" + str(fall) + ": No")
    else:
        teile = []
        for karte in reihenfolge:
            teile.append(str(karte))
        zeilen.append("Case #" + str(fall) + ": Yes " + " ".join(teile))

pruefe.schreibe(AUSGABE, zeilen)
```

`" ".join(teile)` setzt die Zeichenketten in `teile` mit einem Leerzeichen
dazwischen zu einer einzigen zusammen. Es ist die Umkehrung von `split()`.

Der Funktionswert `None` heisst hier „keine Reihenfolge gefunden". Er steht für
das `No` in der Ausgabe.

Am Beispiel gibt das Programm für `Case #0` die Reihenfolge `4 1 5` aus. Die
Aufgabe zeigt `5 1 4`. Beides gewinnt alle drei Runden, und beides gilt als
richtig. Darum fehlt in diesem Programm der Aufruf von `pruefe.vergleiche`: Er
würde einen Unterschied melden, obwohl nichts falsch ist.

### Warum die sortierte Paarung nichts übersieht

Das ist das Austauschargument aus
[Sortieren mit eigenem Schlüssel](sortieren-mit-schluessel.md#eine-reihenfolge-begrunden),
hier an Karten.

Angenommen, es gibt irgendeine Zuordnung, mit der du alle Runden gewinnst. Wenn
sie nicht schon die sortierte Paarung ist, enthält sie zwei Runden mit Stofl-
Karten x < y, in denen die **kleinere** Karte x mit der **grösseren** eigenen
Karte q gespielt wird und y mit der kleineren p. Es gilt p < q.

Die Zuordnung gewinnt, also ist q > x und p > y. Daraus folgt q > p > y.

Tauscht du die beiden eigenen Karten, spielt x gegen p und y gegen q:

- p > y > x, also gewinnt p gegen x.
- q > p > y, also gewinnt q gegen y.

Beide Runden bleiben gewonnen. Jeder solche Tausch beseitigt ein „gekreuztes"
Paar und schafft keines dazu. Es gibt nur endlich viele, also endet das Verfahren
bei einer Zuordnung ohne gekreuzte Paare. Das ist genau die sortierte Paarung, und
sie gewinnt ebenfalls.

Folge: Gewinnt irgendeine Zuordnung, gewinnt auch die sortierte. Scheitert die
sortierte, gewinnt keine.

### Laufzeit

Pro Testfall zwei Mal Sortieren, dazu ein Durchgang: O(N log N). Bei N = 10³ sind
das rund 10⁴ Schritte, mal T = 100 rund 10⁶. Ein Sekundenbruchteil.

Der naheliegende Weg ohne Sortieren sucht für jede Runde die passende Karte unter
allen übrigen. Das ist O(N²) pro Testfall, also 10⁶, mal T = 100 rund 10⁸. In
Python nicht mehr zu retten.

---

## Kartenspiel, Teilaufgabe 2

### Der Gedankengang

Es gibt kein Unentschieden, jede Runde ist gewonnen oder verloren. Also gilt

```
Siege  =  N  −  Niederlagen
```

Wenige Siege heissen viele Niederlagen. Eine deiner Karten verliert gegen jede
Karte von Stofl, die grösser ist. Du suchst darum **möglichst viele Paare**
(deine Karte, eine grössere Karte von Stofl), in denen keine Karte zweimal
vorkommt. Alle anderen Runden gewinnst du zwangsläufig.

Die Paarung aus Teilaufgabe 1 hilft nicht. Am Beispiel `Case #0` (Stofl 0, 2, 3,
du 1, 4, 5) schlägt jede deiner Karten die von Stofl an derselben Stelle: drei
Siege, die richtige Antwort ist aber 2. Sortiert zu paaren zählt Siege. Hier
brauchst du Niederlagen, und das ist eine andere Frage.

> Sortiere beide Folgen aufsteigend. Geh deine Karten von der kleinsten an durch.
> Zu jeder suchst du die **kleinste noch freie Karte von Stofl, die grösser ist**.
> Gibt es sie, ist das eine Niederlage.

Weil beide Folgen sortiert sind, geht der Suchzeiger auf Stofls Karten nie
zurück. Stofls Karten, die kleiner sind als deine aktuelle, sind auch für alle
deine folgenden, grösseren Karten uninteressant.

### Das Programm

Die Eingabe hat bis zu 10⁷ Zahlen. Die Wortliste aus Gerüststufe 3 hält jede Zahl
als eigene Zeichenkette im Speicher, mit gut 50 Byte pro Wort. Das sind mehrere
hundert Megabyte, nur um die Datei zu lesen. Darum liest dieses Programm
**zeilenweise** und hält immer nur einen Testfall im Speicher.

```python
import pruefe

EINGABE = "bsp_ein.txt"
# EINGABE = "input.txt"
AUSGABE = "output.txt"
ERWARTET = "bsp_aus.txt"


def lies_zahlen(datei):
    zahlen = []
    for wort in datei.readline().split():
        zahlen.append(int(wort))
    return zahlen


def loese_teil2(n, stofl, meine):
    stofl.sort()
    meine.sort()

    verloren = 0
    zeiger = 0
    for karte in meine:
        # Karten von Stofl, die kleiner sind als meine, fallen weg.
        while zeiger < n and stofl[zeiger] < karte:
            zeiger = zeiger + 1
        if zeiger < n:
            verloren = verloren + 1
            zeiger = zeiger + 1

    return n - verloren


zeilen = []

with open(EINGABE, encoding="utf-8") as datei:
    T = int(datei.readline())
    for fall in range(T):
        N = int(datei.readline())
        stofl = lies_zahlen(datei)
        meine = lies_zahlen(datei)
        ergebnis = loese_teil2(N, stofl, meine)
        zeilen.append("Case #" + str(fall) + ": " + str(ergebnis))

pruefe.schreibe(AUSGABE, zeilen)

if EINGABE == "bsp_ein.txt":
    pruefe.vergleiche(ERWARTET, AUSGABE)
```

Das zeilenweise Lesen setzt voraus, dass jede Angabe auf einer eigenen Zeile
steht, wie im Aufgabentext beschrieben.

### Warum die Auswahl der kleinsten grösseren Karte reicht

Sei m deine kleinste Karte, die überhaupt verlieren kann, und x die kleinste
Karte von Stofl, die grösser ist als m. Gibt es eine beste Zuordnung, in der m
gegen eine **andere** Karte y > x verliert, dann tauschst du:

- Wird x in dieser Zuordnung nicht verwendet, setzt du statt y die Karte x ein.
  Die Anzahl Niederlagen bleibt gleich.
- Wird x von einer anderen eigenen Karte n gebraucht, gilt n < x < y. Du lässt
  m gegen x und n gegen y verlieren. Beide Paare sind erlaubt, die Anzahl
  bleibt gleich.

Es gibt also immer eine beste Zuordnung, in der m gegen x verliert. Mit den
übrigen Karten machst du dasselbe weiter. Wer gegen **keine** Karte von Stofl
verlieren kann, braucht keine Paarung, und alle grösseren Karten können es auch
nicht.

### Laufzeit

Sortieren, dann ein Durchgang mit zwei Zeigern: O(N log N). Bei N = 5 · 10⁵ sind
das rund 10⁷ Schritte. Es gibt höchstens 10 solche Testfälle, also rund 10⁸. Dazu
kommen 90 Testfälle mit N ≤ 10⁴, zusammen rund 10⁷. Grössenordnung: Sekunden,
weit unter den fünf Minuten.

---

## Die Gegenprobe

Die Lösung ist erst fertig, wenn du sie gegen eine Suche geprüft hast, die alle
Reihenfolgen durchprobiert. Das Programm unten steht **hinter** `loese_teil1` und
`loese_teil2` aus den beiden Programmen oben, in derselben Datei oder importiert.
Es prüft 1000 Zufallsfälle mit N von 1 bis 7.

```python
import itertools
import random


def alles_probieren_teil1(n, stofl, meine):
    for anordnung in itertools.permutations(meine):
        gewonnen = True
        for runde in range(n):
            if anordnung[runde] < stofl[runde]:
                gewonnen = False
        if gewonnen:
            return True
    return False


def alles_probieren_teil2(n, stofl, meine):
    wenigste = n
    for anordnung in itertools.permutations(meine):
        siege = 0
        for runde in range(n):
            if anordnung[runde] > stofl[runde]:
                siege = siege + 1
        if siege < wenigste:
            wenigste = siege
    return wenigste


def zufallsfall(n):
    karten = list(range(2 * n))
    random.shuffle(karten)
    return (karten[:n], karten[n:])


random.seed(1)
fehler = 0
for versuch in range(1000):
    n = random.randint(1, 7)
    fall = zufallsfall(n)
    stofl = fall[0]
    meine = fall[1]

    # Teilaufgabe 1: "geht es?" muss stimmen. Bei "ja" pruefen wir die
    # Reihenfolge selbst, nicht den Vergleich mit einer festen Ausgabe.
    antwort = loese_teil1(n, list(stofl), list(meine))
    if (antwort is not None) != alles_probieren_teil1(n, stofl, meine):
        print("Teil 1 falsche Antwort:", stofl, meine)
        fehler = fehler + 1
    if antwort is not None:
        if sorted(antwort) != sorted(meine):
            print("Teil 1 spielt nicht meine Karten:", stofl, meine)
            fehler = fehler + 1
        for runde in range(n):
            if antwort[runde] < stofl[runde]:
                print("Teil 1 verliert Runde", runde, ":", stofl, meine)
                fehler = fehler + 1

    # Teilaufgabe 2: Die Antwort ist eindeutig, wir vergleichen direkt.
    if loese_teil2(n, list(stofl), list(meine)) != alles_probieren_teil2(n, stofl, meine):
        print("Teil 2 falsche Antwort:", stofl, meine)
        fehler = fehler + 1

print("Fehler:", fehler)
```

Zwei Dinge fallen auf. Erstens bekommen die beiden Funktionen **Kopien** der
Listen (`list(stofl)`), weil sie ihre Eingabe sortieren und die Suche danach die
ursprüngliche Reihenfolge braucht. Zweitens prüft der Test bei Teilaufgabe 1 die
Reihenfolge selbst. Ein Vergleich mit der Ausgabe der Suche wäre falsch, weil es
mehrere richtige Reihenfolgen gibt.

Mit sieben Karten gibt es 5040 Reihenfolgen, und das mal 1000 Fälle ist ein
Sekundenbruchteil bis eine Sekunde. Ein Test mit N = 12 wäre schon in Minuten.

---

## Trockenübungen

### Trockenübung 1 — Schlüssel schreiben

1. `(prioritaet, dauer, name)`. Priorität 1 ist die höchste und steht
   aufsteigend sortiert vorn, ein Minus ist nicht nötig.
2. `(-siege, niederlagen, name)`. Siege absteigend durch das Minus, Niederlagen
   aufsteigend, der Name nur bei Gleichstand.
3. `(-len(wort), wort)`.
4. `(x * x + y * y, x)`.

Eine Wurzel ist nicht nötig: Wenn der Abstand zum Quadrat grösser ist, ist auch
der Abstand selbst grösser. Die Reihenfolge ändert sich nicht. Ohne Wurzel
rechnest du ausserdem mit ganzen Zahlen und vermeidest Kommazahlen.

Von Hand: die Abstände zum Quadrat sind 25, 5, 25, 8, 25. Der Reihe nach:

```
(-1, 2)    5
(2, 2)     8
(-4, -3)   25   x = -4
(0, -5)    25   x =  0
(3, 4)     25   x =  3
```

### Trockenübung 2 — die Falle bei `reverse=True`

1. Die Tupel `(punkte, name)` rückwärts sortiert: `(9, "Dina")`, `(9, "Beat")`,
   `(9, "Ali")`, `(7, "Cem")`. Die Namen laufen bei gleichen Punkten **absteigend**:
   Dina, Beat, Ali, Cem.
2. Verlangt ist Ali, Beat, Dina, Cem.
3. Entweder der Schlüssel `(-punkte, name)`. Oder zwei Mal sortieren, weil `sort()`
   stabil ist: zuerst nach dem Namen, dann nach den Punkten mit `reverse=True`.

### Trockenübung 3 — warum ist das „No" sicher?

1. 1000! ist eine Zahl mit rund 2500 Stellen, etwa 4 · 10²⁵⁶⁷. Nicht einmal
   annähernd durchführbar.
2. Ja. Die Zuordnung gewinnt, also ist q > x und p > y. Mit p < q folgt
   q > p > y.
3. Ja. Nach dem Tausch gilt p > y > x, also schlägt p die Karte x, und
   q > p > y, also schlägt q die Karte y. Beide Runden bleiben gewonnen.
4. Jeder Tausch beseitigt ein gekreuztes Paar und schafft keines dazu. Es gibt
   nur endlich viele, also endet das Verfahren bei einer Zuordnung ohne gekreuzte
   Paare, und das ist die sortierte Paarung. Gewinnt irgendeine Zuordnung, gewinnt
   also auch die sortierte.
5. Scheitert die sortierte Paarung, gewinnt keine andere. Das `No` ist sicher.

### Trockenübung 4 — die Gegenprobe planen

1. Für N = 7: 5040 · 7 · 100 ≈ 3,5 · 10⁶, ein Sekundenbruchteil. Für N = 8:
   40 320 · 8 · 100 ≈ 3 · 10⁷, Sekunden. Für N = 9: 362 880 · 9 · 100 ≈ 3 · 10⁸,
   schon deutlich über zehn Sekunden. Zum Testen reichen N bis 7 oder 8, dafür
   viele Zufallsfälle.
2. Die Suche gibt die erste Reihenfolge aus, die gewinnt. Dein Programm gibt
   vielleicht eine andere aus, die ebenso gewinnt. Ein Zeilenvergleich meldet dann
   einen Fehler, ohne dass einer vorliegt. Du prüfst stattdessen: Stimmt
   „Ja oder Nein" mit der Suche überein? Und bei „Ja": Besteht die Ausgabe aus
   genau deinen Karten, und gewinnt jede Runde?
3. Schreib die Zahlen 0 bis 2N − 1 in eine Liste und mische sie. Die ersten N
   Zahlen sind Stofls Karten, die übrigen N deine. So kommt jede Zahl genau einmal
   vor, wie die Aufgabe es verlangt.

---

Zurück zu den [Übungen](sortieren-mit-schluessel-uebungen.md) und zur
[Theorieseite](sortieren-mit-schluessel.md).
