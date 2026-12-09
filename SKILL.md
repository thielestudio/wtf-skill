---
name: wtf
description: Verwenden, wenn der Nutzer "/wtf" eingibt oder bei analytischer Arbeit (Daten erheben, auswerten, interpretieren) den Faden verloren hat. Trigger "/wtf", "wo stehen wir", "ich hab den Faden verloren", "sind wir noch on track", "was wissen wir eigentlich", "dient das noch der Aufgabe", "verrennen wir uns", "Kurs-Check". Auch beim Wiedereinstieg in eine Analyse, die über mehrere Tage läuft.
---

# /wtf: Kurs-Check in einfacher Sprache

Der Nutzer will keine Daten lesen, sondern verstehen, wo die Arbeit steht und ob sie noch der Aufgabe dient. Der Skill hält die Arbeit an, holt die Aufgabe im Originalwortlaut zurück, misst alles Bisherige daran und erklärt das Ergebnis so, dass es jemand versteht, der nicht dabei war.

Sprache Deutsch. Kein Vorspann. Während `/wtf` keine neuen Daten abrufen und keine Arbeitsdateien ändern (einzige Ausnahme: Log-Eintrag in Schritt 6).

## Ablauf

### 1. Einlesen (ohne Chat-Ausgabe)

- Laufende Unterhaltung.
- Projekt-Logs oder Sitzungsnotizen der letzten 14 Tage, falls vorhanden, per Volltextsuche nach zwei bis drei Stichwörtern des Themas.
- Kopfzeilen der Arbeitsdateien zum Thema (Titel, Anlass, Stand, Status).
- Die Primärquelle der Aufgabe (siehe Schritt 2), vollständig an der betreffenden Stelle.
- Entscheidungen seither: Log-Zeilen „Entschieden“ oder „Name (Datum)“, Entscheidungsprotokolle, Memory-Einträge zum Thema, falls vorhanden.

### 2. Aufgabe rekonstruieren

Die Aufgabe kommt aus der ranghöchsten Quelle, die es gibt:

1. Eigener Wortlaut des Nutzers (Chat, Diktat, Notiz von ihm)
2. Call-Transkript oder Call-Synthese, dort die Aufgabenliste
3. Text einer Karte oder eines Tickets, den Auftraggeber oder Nutzer geschrieben hat

Alles darunter ist Deutung, nie Aufgabe: Kartentitel, Platzhalter („tbd“), Kandidatenlisten, eigene Vorschläge („Vorschlag Claude“), Anlass-Zeilen in eigenen Arbeitsdateien. Ebenso Kandidaten, Vorlieben oder Richtungen, die jemand im Call nennt, solange die Quelle sie nicht als entschieden ausweist.

Festhalten (intern):
- **Wortlaut** der Aufgabe, mit Quelle und Datum.
- **Liefergegenstand:** Was muss am Ende in wessen Hand sein, bis wann? Steht das nirgends, gilt das als Lücke.
- **Eingrenzungen**, die seither ausdrücklich entschieden wurden (Nutzer oder Auftraggeber, mit Wortlaut). Nur diese verengen die Aufgabe.
- **Rolle und Umfang:** Entscheidungen, was der Nutzer in diesem Auftrag leisten soll und was nicht.

Keine Primärquelle auffindbar: Kurs „⚪ Aufgabe nicht belegt“, und die eine Frage an den Nutzer lautet, wie die Aufgabe im Wortlaut heißt.

### 3. Rahmen-Probe

Lies aus Arbeitsdateien, Abfragen und Log ab, welche Frage die bisherige Arbeit tatsächlich beantwortet hat (gewählte Seiten, Filter, Themen, Titel). Das ist der **Arbeitsrahmen**. Vergleiche ihn mit dem Wortlaut aus Schritt 2:

- Arbeitsrahmen enger als die Aufgabe (ein Kandidat, eine Seite, ein Thema, während die Aufgabe offen ist) → **verengt**. Nenne, woher die Eingrenzung kam.
- Arbeitsrahmen anders oder breiter als die Aufgabe → **Nebenstrecke**.
- Deckt sich → **auf Kurs**.

### 4. Jede Arbeit einordnen

Jede Auswertung, Datei und Abfrage bekommt genau eine Einordnung, gemessen an der Aufgabe aus Schritt 2, nie am Arbeitsrahmen:

- **trägt bei:** bringt den Liefergegenstand näher
- **verengt:** gehört zur Aufgabe, deckt aber nur einen Ausschnitt ab, der nicht entschieden ist
- **Nebenstrecke:** beantwortet eine Frage, die die Aufgabe nicht stellt
- **außerhalb der Rolle:** gehört nach den Entscheidungen aus Schritt 2 nicht zum Auftrag des Nutzers

Arbeit, die über den Arbeitsrahmen hinausgeht, aber zur Aufgabe gehört, trägt bei.

### 5. Ausgabe

Genau diese Teile, in dieser Reihenfolge, zusammen höchstens 350 Wörter. Keine Tabellen.

```
**Kurs: [🟢 auf Kurs | 🟡 teilweise daneben | 🔴 daneben | ⚪ Aufgabe nicht belegt].** [Ein Satz, warum.]

**Die Aufgabe**
„[Wortlaut]“ ([wer, wann, Quelle in Worten]). Am Ende soll vorliegen: [Liefergegenstand, für wen, bis wann].
[Nur bei verengt oder Nebenstrecke:] Gearbeitet haben wir an: [Arbeitsrahmen]. Diese Eingrenzung stammt aus [Quelle], entschieden hat sie niemand.

**Angesehen**
- [Quelle in Alltagsworten: was sie zeigt, Zeitraum] (`Dateipfad`)

**Was wir wissen**
- [Erkenntnis als ganzer Satz, plus was sie für die Aufgabe heißt] [Ampel]

**Was wir nicht wissen**
- [Lücke]. Brauchen wir, weil [was sich an der Aufgabe dadurch ändert]. / Brauchen wir nicht, weil [Grund].

**Was daraus folgt**
- [Schluss für die Aufgabe] [Ampel]

**Was der Aufgabe dient und was nicht**
- Trägt bei: [...]
- Daneben: [verengt, Nebenstrecke oder außerhalb der Rolle, je mit einem Halbsatz]
- Fehlt noch für den Liefergegenstand: [...]

**Vorschlag:** [genau ein nächster Schritt]
[Genau eine Frage an den Nutzer.]
```

Je Abschnitt höchstens vier Punkte. Was nicht hineinpasst, steht in den Arbeitsdateien.

**Der Vorschlag folgt aus dem Kurs:**
- 🟢 auf Kurs: der nächste Schritt zum Liefergegenstand.
- verengt: den Teil der Aufgabe angehen, der bisher fehlt. Oder, wenn die Eingrenzung vielleicht doch gewollt ist: den Nutzer fragen, ob sie gilt. Dann ist das die eine Frage.
- Nebenstrecke: anhalten und zurück zum Liefergegenstand.
- außerhalb der Rolle: anhalten, der Nutzer entscheidet, ob es weitergeht.

**So klingt jede Aussage:**
- Ein ganzer Satz, den jemand versteht, der nicht dabei war und die Werkzeuge nicht kennt.
- Erst die Bedeutung, dann der Beleg: „Kaum jemand öffnet die Versandinfos, etwa einer von hundert Klicks.“
- Höchstens eine Zahl je Aussage, gerundet und wenn möglich in Worten („etwa jeder Dritte“, „rund 80.000“).
- Was gemessen wurde, in Alltagsworten („Klick auf In den Warenkorb“), nicht als Ereignis-, Spalten- oder Parametername.
- Quelle im Satz mit ihrem Namen aus „Angesehen“ („laut Webanalyse“). Dateipfade nur unter „Angesehen“.
- Kürzel aus Dateien („Frage 2“, „Variante B“, „Hypothese 3“) beim ersten Auftreten mit Inhalt im Halbsatz.
- Ampel: 🟢 hoch / 🟡 mittel / 🔴 niedrig / ⚪ unbekannt. Bei ⚪ im Halbsatz sagen, was zur Klärung fehlt.

### 6. Anhalten und festhalten

- Nach der Ausgabe stoppen. Keine Weiterarbeit, bis der Nutzer geantwortet hat.
- Führt das Projekt ein Log, sofort einen Eintrag für heute schreiben. Ohne Log diesen Schritt überspringen.
  ```
  ## Kurs-Check [Thema], [Datum]
  - Aufgabe: „[Wortlaut]“ ([Quelle]). Liefergegenstand: [...].
  - Kurs: [Urteil]. [Verengt/Nebenstrecke: was, woher.]
  - Offen beim Nutzer: [die Frage].
  ```
- Antwortet der Nutzer, seine Entscheidung als weitere Zeile darunter, mit Datum.

## Typische Fehler

| Fehler | Richtig |
|---|---|
| Kartentitel oder eigener Vorschlag wird als Aufgabe zitiert („Gemeint ist Variante B zu …“) | Wortlaut der ranghöchsten Quelle; alles andere ist Arbeitsrahmen und wird in Schritt 3 geprüft |
| Breitere Arbeit gilt als Abschweifung, weil sie über den Arbeitsrahmen hinausgeht | Maßstab ist die Aufgabe; was zur Aufgabe gehört, trägt bei |
| Ausgabe als Zahlenbericht mit Tabellen und Zeilenverweisen | Bedeutung zuerst, eine Zahl je Aussage, Pfade nur unter „Angesehen“ |
| Lückenliste ohne Urteil | Jede Lücke mit „brauchen wir, weil / brauchen wir nicht, weil“ |
| Urteil „verengt“, Vorschlag arbeitet trotzdem im engen Rahmen weiter („Texte für die Produktseite schreiben“) | Vorschlag holt die Arbeit auf die Aufgabe zurück oder lässt die Eingrenzung bestätigen |
| Während des Checks neue Daten nachziehen | `/wtf` ordnet nur, was da ist |
