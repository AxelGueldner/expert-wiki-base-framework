---
type: Modulspezifikation
title: Datumsfeld
description: Formularfeld für ein Datum oder einen Zeitraum (von/bis), zum Eintippen und optional mit Kalender. Markenneutrale BaseFramework-Baseline.
tags: [komponente, datumsfeld, datum, zeitraum, kalender, datepicker, formular, barrierefreiheit, baseframework]
timestamp: 2026-12-23T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/datumsfeld.md` bzw. `design-wiki/komponenten/datumsfeld.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Datumsfeld fragt ein Datum ab. Für das Feld selbst (Label, Hilfetext, Pflicht, Fehlerzustand) gilt das [Eingabefeld](eingabefeld.md); hier steht nur, was beim Datum dazukommt. Eine Liste von Veranstaltungen besteht aus [Teasern](teaser.md) und einem [Filter](filter.md). Uhrzeit, Preise je Tag und die Buchung selbst sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Ein Datumsfeld besteht aus einem **Label** und einem **Feld**, in das man das Datum eintippen kann, weil das oft schneller geht und nicht jeder einen Kalender bedienen kann.

**[verbindlich]** Das erwartete Format steht sichtbar im Label oder Hilfetext (z.B. „TT.MM.JJJJ"), falls das Feld es nicht selbst vorgibt (WCAG 3.3.2).

**[optional]** Ein **Zeitraum** aus zwei Feldern mit eigenem Label (z.B. „Von" und „Bis") und einer gemeinsamen Bezeichnung (z.B. „Reisezeitraum").

**[offen]** **Kalender** zum Auswählen, über einen Knopf am Feld — Empfehlung: anbieten, wenn Wochentag oder Verfügbarkeit wichtig sind (z.B. Anreise, Veranstaltung); weglassen bei Daten, die man auswendig weiß (z.B. Geburtsdatum), weil Blättern dort länger dauert als Tippen.

**[offen]** Kalender markenspezifisch gestaltet oder Kalender des Browsers — Empfehlung: Kalender des Browsers für ein einzelnes Datum, weil er zum Gerät passt; markenspezifisch, wenn man den Zeitraum im Kalender sehen soll, weil der Kalender des Browsers das nicht zeigt.

**[verbindlich]** Falls es einen markenspezifisch gestalteten Kalender gibt, zeigt er:
- **Monat und Jahr**, mit Knöpfen zum vorigen und nächsten Monat,
- die **Tage** des Monats nach Wochentagen geordnet,
- den **gewählten Tag** bzw. Zeitraum und den **heutigen Tag**,
- Tage, die sich **nicht wählen** lassen, falls es welche gibt.

**[optional]** Schnellauswahl (z.B. „Heute", „Dieses Wochenende").

Zweck: ein Datum oder einen Zeitraum schnell und ohne Fehler angeben.

### Datumsfeld-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Type` | VARIANT | `[optional]` | `Single` (ein Datum) / `Range` (Zeitraum mit zwei Feldern). |
| `Group label` | TEXT | `[verbindlich]` | Nur bei `Range`: gemeinsame Bezeichnung. |
| `Calendar` | BOOLEAN | `[offen]` | Knopf für den Kalender anzeigen — Empfehlung siehe Aufbau. |
| `State` | VARIANT | `[verbindlich]` | Nur mit markenspezifisch gestaltetem Kalender: `Closed` / `Open`. |

Pro Feld gelten die Properties des [Eingabefelds](eingabefeld.md) (`Value`, `Interaction`, `Invalid`, `Required`, `Label`, `Placeholder`, `Help text`).

### Tag-Property (nur bei markenspezifisch gestaltetem Kalender)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `State` | VARIANT | `[verbindlich]` | `Default` / `Selected` / `In range` (zwischen Beginn und Ende, nur bei `Range`) |
| `Today` | VARIANT | `[verbindlich]` | `true` / `false` |
| `Disabled` | VARIANT | `[verbindlich]` | `true` / `false` — Tag lässt sich nicht wählen. |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` |

## Interaktionsmodell

- **[verbindlich]** Übliche Schreibweisen werden angenommen (z.B. „1.7.2027" und „01.07.2027"), weil eine gültige Angabe sonst als Fehler gilt.
- **[verbindlich]** Feld und Kalender zeigen immer dasselbe Datum, weil Nutzer sonst nicht wissen, was gilt.
- **[verbindlich]** Ein vorbelegtes Datum ist als Wert im Feld zu sehen und lässt sich ändern. Bei Pflichtfeldern ist nichts vorbelegt, weil sonst eine Angabe unbemerkt übernommen wird.
- **[verbindlich]** Falls nur bestimmte Tage erlaubt sind: Die Grenzen stehen im Hilfetext (z.B. „ab heute, höchstens ein Jahr im Voraus"), und die Fehlermeldung nennt sie, weil Nutzer sie beim Tippen sonst nicht kennen.
- **[verbindlich]** Falls es einen Zeitraum gibt: Liegt das Ende vor dem Beginn, sagt eine Fehlermeldung das. Die Felder werden nicht von selbst vertauscht oder geleert, weil Nutzer das nicht bemerken.

Falls es einen markenspezifisch gestalteten Kalender gibt:

- **[verbindlich]** Er öffnet sich nur über seinen Knopf, per Klick/Tap, Enter oder Leertaste (WCAG 2.1.1), nicht schon beim Fokus im Feld, weil er sonst beim Tippen stört.
- **[verbindlich]** Beim Öffnen steht der Fokus auf dem gewählten Tag, sonst auf dem heutigen, und wenn der nicht wählbar ist, auf dem nächsten wählbaren.
- **[verbindlich]** Die Tage sind zusammen **ein** Halt in der Tab-Reihenfolge, weil man sonst durch bis zu 31 Tage tabben muss. Pfeiltasten links/rechts gehen einen Tag, hoch/runter eine Woche weiter, Bild auf/ab einen Monat; am Rand wechselt der Monat. Enter oder Leertaste wählt den Tag (WCAG 2.1.1).
- **[verbindlich]** Die Knöpfe zum Blättern lassen den Fokus, wo er ist, weil man oft mehrere Monate weitergeht. Auch im neuen Monat ist genau ein Tag mit der Tabulatortaste erreichbar (z.B. derselbe Tag), weil man sonst nicht zu den Tagen kommt (WCAG 2.1.1).
- **[verbindlich]** Bei einem einzelnen Datum schließt die Wahl den Kalender. Bei einem Zeitraum bleibt er offen, bis Beginn und Ende gewählt sind; vorher ist erkennbar, welches von beiden gerade gewählt wird. Danach steht der Fokus auf dem Knopf des Kalenders (WCAG 2.4.3).
- **[verbindlich]** Escape oder Klick/Tap daneben schließt ihn ohne Änderung.
- **[verbindlich]** Steht das Datumsfeld in einem [Dialog](dialog.md) (z.B. im [Filter](filter.md)), schließt Escape nur den Kalender, nicht den Dialog, weil sonst die übrigen Eingaben verloren gehen. Der Kalender sperrt dort nicht noch einmal.
- **[verbindlich]** Falls der Kalender die Seite sperrt (z.B. auf schmalen Bildschirmen): Es gelten die Regeln des [Dialogs](dialog.md). Fokus beim Öffnen, Escape und Klick/Tap daneben bleiben wie hier beschrieben, weil der Kalender noch nichts übernommen hat, das verloren gehen kann.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Falls es einen Zeitraum gibt: Beide Felder sind für assistive Technologien als Gruppe mit der gemeinsamen Bezeichnung erkennbar (WCAG 1.3.1).
- **[verbindlich]** Fehlermeldungen sagen, was falsch ist und wie es richtig aussieht (z.B. „Den 31. Juni gibt es nicht. Beispiel: 30.06.2027") (WCAG 3.3.1, 3.3.3).
- **[verbindlich]** Fragt das Feld das eigene Geburtsdatum ab, ist der Zweck programmatisch bestimmbar, damit automatisch ausgefüllt werden kann (WCAG 1.3.5).

Falls es einen markenspezifisch gestalteten Kalender gibt:

- **[verbindlich]** Der Knopf des Kalenders nennt seinen Zweck und bei einem Zeitraum das Feld (z.B. „Kalender öffnen, Von") (WCAG 2.4.6, 4.1.2). Für assistive Technologien ist erkennbar, ob der Kalender offen ist (WCAG 4.1.2).
- **[verbindlich]** Jeder Tag wird mit Wochentag, Tag, Monat und Jahr vorgelesen (z.B. „Donnerstag, 1. Juli 2027"), weil die Zahl allein nicht reicht, um sich zurechtzufinden.
- **[verbindlich]** Für assistive Technologien sind erkennbar: gewählter Tag, Beginn und Ende des Zeitraums, heutiger Tag und nicht wählbare Tage (WCAG 1.3.1, 4.1.2).
- **[verbindlich]** Nicht wählbare Tage sind mit den Pfeiltasten erreichbar, aber nicht auswählbar, weil Nutzer von Screenreadern sonst nicht erfahren, warum Tage fehlen.
- **[verbindlich]** Wechselt der Monat über die Knöpfe, werden Monat und Jahr mitgeteilt, ohne den Fokus zu verschieben (WCAG 4.1.3).
- **[verbindlich]** Gewählte, heutige und nicht wählbare Tage sowie der Zeitraum sind nicht allein an der Farbe erkennbar (WCAG 1.4.1).
- **[verbindlich]** Kontraste: Zahlen der wählbaren Tage mindestens 4,5:1 (WCAG 1.4.3); Symbole und Kennzeichnung des gewählten Tags mindestens 3:1 (WCAG 1.4.11).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Datumsfeld:** Label, Format; bei einem Zeitraum gemeinsame Bezeichnung und zwei Labels; optional vorbelegtes Datum, frühester und spätester Tag, nicht wählbare Tage, Hilfetext, Fehlermeldungen.

**Übersetzbare Texte:** Labels, Format, Fehlermeldungen, „Kalender öffnen", „Voriger Monat", „Nächster Monat", „Heute", „Beginn", „Ende", „nicht wählbar"; Namen der Monate und Wochentage. Schreibweise des Datums und erster Tag der Woche folgen der Sprache der Seite.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Feld wie beim [Eingabefeld](eingabefeld.md); Monat und Jahr, Wochentage, Tage.

**Farbrollen** (aus `color/map` der Marke): Feld wie beim [Eingabefeld](eingabefeld.md); Fläche des Kalenders, Tag (normal, gewählt, im Zeitraum, heute, nicht wählbar), Fokus-Indikator.

**Abstands- und Größenrollen:** Größe eines Tags, Abstand zwischen den Tagen, Innenabstand des Kalenders, Abstand zwischen den Feldern „Von" und „Bis".

**Icons:** Kalender, voriger Monat, nächster Monat — als Icon-Dateien der Marke.
