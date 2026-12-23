---
type: Modulspezifikation
title: Suche
description: Volltextsuche der Website mit Suchfeld, optionalen Vorschlägen und Trefferseite. Markenneutrale BaseFramework-Baseline.
tags: [komponente, suche, suchfeld, vorschlaege, treffer, formular, barrierefreiheit, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/suche.md` bzw. `design-wiki/komponenten/suche.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Diese Baseline beschreibt das Suchfeld, die Vorschläge und die Trefferseite. Der Knopf im [Kopfbereich](kopfbereich.md), der die Suche öffnet, gehört zum Kopfbereich. Filter (z.B. nach Kategorie oder Datum), die Darstellung einzelner Treffer (siehe [Teaser](teaser.md)) und die Reihenfolge der Treffer sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Die Suche besteht aus einem **Suchfeld** mit Knopf zum Absenden und einer **Trefferseite**. Das Suchfeld verhält sich nach [Eingabefeld](eingabefeld.md), der Knopf nach [Button](button.md).

**[verbindlich]** Abweichend vom [Eingabefeld](eingabefeld.md) darf die sichtbare Beschriftung fehlen, wenn direkt daneben ein Knopf mit dem Wort bzw. Symbol „Suchen" steht, weil Besucher ein Suchfeld an diesem Knopf erkennen (WCAG 3.3.2). Ein Platzhaltertext allein reicht nicht, weil er beim Tippen verschwindet.

**[offen]** Ort des Suchfelds — Empfehlung: Der Knopf im Kopfbereich öffnet es über der Seite, weil es so auf jeder Seite ohne Seitenwechsel erreichbar ist (Praxis: 2 von 3 Beispielprojekten). Alternativ führt er zu einer eigenen Suchseite (Praxis: 1 von 3 Beispielprojekten).

**[verbindlich]** Die Trefferseite zeigt oben den Suchbegriff, die Anzahl der Treffer und darunter ein Suchfeld mit dem Suchbegriff, weil Besucher so sehen, wonach sie gesucht haben, und die Suche anpassen können.

**[verbindlich]** Gibt es keine Treffer, sagt die Trefferseite das ausdrücklich und hilft weiter (z.B. Hinweis auf die Schreibweise, Link zur Startseite), weil eine leere Seite wie ein Fehler wirkt.

**[verbindlich]** Wird ohne Suchbegriff abgesendet, bittet die Seite um einen Suchbegriff, statt alle oder keine Treffer zu zeigen, weil beides nicht weiterhilft.

**[verbindlich]** Viele Treffer: zuerst eine feste Zahl, darunter ein Knopf „Mehr anzeigen" oder, falls das Projekt sie einsetzt, Seitenzahlen, weil Besucher so im Fluss bleiben und nicht alle Treffer auf einmal laden.

**[optional]** Vorschläge beim Tippen (Praxis: 2 von 3 Beispielprojekten).

Zweck: Besucher finden Inhalte, deren Ort in der Navigation sie nicht kennen.

### Suche-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Suggestions` | BOOLEAN | `[optional]` | Vorschläge unter dem Suchfeld anzeigen. |
| `State` | VARIANT | `[verbindlich]` | Trefferseite: `Results` (Treffer) / `No results` (keine Treffer) / `Empty query` (kein Suchbegriff). |

## Interaktionsmodell

- **[verbindlich]** Enter im Suchfeld oder Klick/Tap auf den Knopf sendet die Suche ab (WCAG 2.1.1).
- **[verbindlich]** Öffnet sich das Suchfeld über der Seite, hat es einen sichtbaren Schließen-Knopf, weil Escape und Klick daneben nicht für alle erkennbar sind. Beim Öffnen springt der Fokus hinein; Escape schließt es, und der Fokus kehrt zum Knopf zurück, der es geöffnet hat, weil man mit der Tastatur sonst die Stelle verliert; ein Klick/Tap neben den Bereich schließt es ebenfalls. Ein eingegebener Suchtext bleibt dabei erhalten, weil beim Schließen sonst Eingaben verloren gehen.
- **[verbindlich]** Falls Vorschläge: Sie erscheinen erst ab einer Mindestzahl an Zeichen und nach einer kurzen Tipp-Pause, weil die Liste sonst bei jedem Zeichen springt.
- **[verbindlich]** Falls Vorschläge: Die Mindestzahl beträgt 2 Zeichen, weil ein einzelnes Zeichen zu viele unpassende Vorschläge liefert.
- **[verbindlich]** Falls Vorschläge: Pfeil runter/hoch bewegt durch die Vorschläge, der Text im Suchfeld bleibt dabei bearbeitbar; Enter wählt den markierten Vorschlag, Escape schließt die Liste, ohne den Text zu löschen (WCAG 2.1.1); ist die Liste offen, schließt Escape zuerst nur sie und erst beim nächsten Mal das Suchfeld, weil sonst beides auf einmal zugeht. Grund für die Pfeiltasten: Nutzer von Screenreadern erwarten dieses Verhalten bei Vorschlagslisten.
- **[verbindlich]** Falls Vorschläge: Das Erscheinen der Liste ändert weder den Fokus noch die Seite (WCAG 3.2.2); erst die Auswahl eines Vorschlags sendet die Suche ab bzw. führt zum Ziel.
- **[offen]** Hervorhebung in Vorschlägen — Empfehlung: Der getippte Teil ist im Vorschlag fett, weil man so schnell sieht, warum er passt (Praxis: 1 von 3 Beispielprojekten).
- **[verbindlich]** Falls „Mehr anzeigen": Nach dem Laden steht der Fokus auf dem ersten neuen Treffer, weil Tastaturnutzer sonst wieder oben anfangen müssen.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Die Suche ist für assistive Technologien als Suchbereich erkennbar, weil Nutzer sie so direkt anspringen können.
- **[verbindlich]** Suchfeld und Knopf haben einen zugänglichen Namen (z.B. „Suchbegriff", „Suchen") (WCAG 1.1.1, 4.1.2).
- **[verbindlich]** Falls Vorschläge: Ob die Liste offen ist, welcher Vorschlag markiert ist und wie viele es gibt, ist für assistive Technologien erkennbar (WCAG 4.1.2, 4.1.3).
- **[verbindlich]** Ändert sich die Trefferanzahl, ohne dass die Seite neu lädt (z.B. wenn Treffer nachgeladen werden), wird die neue Anzahl assistiven Technologien als Statusmeldung mitgeteilt (WCAG 4.1.3).
- **[verbindlich]** Der Titel der Trefferseite enthält den Suchbegriff, weil Besucher in Tabs und Verlauf so sehen, wonach sie gesucht haben (geht über WCAG 2.4.2 hinaus).
- **[verbindlich]** Kontraste: Text mindestens 4,5:1, großer Text (siehe Standard, z.B. die Überschrift der Trefferseite) mindestens 3:1 (WCAG 1.4.3); Rahmen des Suchfelds, Symbole und — bei markenspezifisch gestalteter Vorschlagsliste — die Markierung eines Vorschlags mindestens 3:1 (WCAG 1.4.11).
- **[verbindlich]** Der Knopf und, bei markenspezifisch gestalteter Vorschlagsliste, jeder Vorschlag messen als bedienbare Fläche mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8; die Liste des Browsers ist davon ausgenommen).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Website:** Adresse der Trefferseite; falls Vorschläge: Quelle der Vorschläge.

**Pro Treffer:** Titel, Ziel; optional Kurztext, Bild, Kategorie (Darstellung nach [Teaser](teaser.md)).

**Übersetzbare Texte:** Beschriftung bzw. Name des Suchfelds („Suchbegriff"), „Suchen", Platzhaltertext, Überschrift der Trefferseite („{Anzahl} Ergebnisse für „{Suchbegriff}""), Text bei keinen Treffern und Hilfe dazu, Bitte um einen Suchbegriff, „Mehr anzeigen", Ansage der Vorschlagsanzahl, Statusmeldung zur neuen Trefferanzahl.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Suchfeld und Vorschläge `copy/default`, Überschrift der Trefferseite nach Gliederung der Seite.

**Farbrollen** (aus `color/map` der Marke): Rollen des [Eingabefelds](eingabefeld.md) und des [Buttons](button.md); Fläche der Vorschlagsliste, Markierung eines Vorschlags, Fokus-Indikator.

**Abstands- und Größenrollen:** Abstand zwischen Suchfeld und Vorschlägen, Innenabstand der Vorschläge, Abstand zwischen den Treffern.

**Icons:** Suche, Schließen — als Icon-Dateien der Marke.
