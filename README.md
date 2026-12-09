# /wtf

Kurs-Check für analytische Arbeit, als [Skill für Claude Code](https://code.claude.com/docs/en/skills).

Bei Sessions, in denen man zum Teil über mehrere Tage arbeitet und vielleicht irgendwann den Faden verliert, weiß man manchmal einfach gar nicht mehr, worum es im Kern eigentlich ging. Oder wie man zum letzten Ergebnis gelangt ist. Mit diesem Skill bekommt man einfach nochmal eine Übersicht, mit der man checken kann, ob man hier noch on track ist oder was eigentlich überhaupt das Thema war.

## Wofür

Für Datenarbeit über mehrere Schritte oder Tage: erheben, auswerten, interpretieren. Der Skill ordnet jede bisherige Auswertung ein:

- **trägt bei:** bringt das Ergebnis näher, das am Ende vorliegen soll
- **verengt:** deckt nur einen Ausschnitt der Aufgabe ab, und diese Eingrenzung hat niemand entschieden
- **Nebenstrecke:** beantwortet eine Frage, die die Aufgabe nicht stellt
- **außerhalb der Rolle:** ist laut einer getroffenen Absprache nicht deine Aufgabe in diesem Auftrag

Als Aufgabe gilt nur, was im Wortlaut belegt ist: deine eigene Formulierung, die Aufgabenliste aus einem Call oder der Text eines Tickets. Kartentitel, Platzhalter und Vorschläge von Claude zählen nicht. Findet der Skill keine solche Quelle, sagt er das und fragt dich nach dem Wortlaut.

## Was du bekommst

Eine Antwort mit höchstens 350 Wörtern, ohne Tabellen:

- **Kurs** als Ampel: 🟢 auf Kurs, 🟡 teilweise daneben, 🔴 daneben, ⚪ Aufgabe nicht belegt
- **Die Aufgabe** im Wortlaut, mit Quelle und dem Ergebnis, das am Ende vorliegen soll
- **Angesehen:** welche Quellen geprüft wurden
- **Was wir wissen, was wir nicht wissen, was daraus folgt:** jede Aussage als ganzer Satz mit höchstens einer Zahl, Erkenntnisse und Schlüsse zusätzlich mit einer Ampel, wie sicher sie sind
- **Was der Aufgabe dient und was nicht**
- **Ein Vorschlag** für den nächsten Schritt und **eine Frage** an dich

Danach hält Claude an und wartet auf deine Antwort.

## Installation

Für alle Projekte:

```bash
git clone https://github.com/thielestudio/wtf-skill ~/.claude/skills/wtf
```

Für ein einzelnes Projekt kopierst du `SKILL.md` in den Ordner `.claude/skills/wtf/` des Projekts.

## Benutzung

In Claude Code `/wtf` eingeben. Claude kann den Skill auch von selbst laden, wenn du etwa schreibst „wo stehen wir“, „ich hab den Faden verloren“ oder „verrennen wir uns“. Die Antwort kommt auf Deutsch.

## Was der Skill liest und schreibt

Er liest die laufende Unterhaltung, die Arbeitsdateien zum Thema und, falls vorhanden, Projekt-Logs und Memory-Einträge. Während des Checks ruft er keine neuen Daten ab und ändert keine Arbeitsdateien. Geschrieben wird nur ein Eintrag ins Projekt-Log, und das nur, wenn dein Projekt eins führt.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
