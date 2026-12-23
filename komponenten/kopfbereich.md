---
type: Modulspezifikation
title: Kopfbereich
description: Bereich am Anfang jeder Seite mit Logo und Zugang zur Hauptnavigation, optional Suche, Sprachwahl und schnelle Wege (z.B. Buchen, Merkliste). Markenneutrale BaseFramework-Baseline.
tags: [komponente, kopfbereich, header, logo, navigation, suche, sprachwahl, barrierefreiheit, baseframework]
timestamp: 2026-12-23T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/kopfbereich.md` bzw. `design-wiki/komponenten/kopfbereich.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Der Kopfbereich ordnet Elemente an und öffnet Bereiche. Was sich öffnet, ist nicht Teil dieser Baseline: die [Hauptnavigation](hauptnavigation.md) mit ihren Einträgen und Ebenen (eigenes Modul), die [Suche](suche.md) mit Vorschlägen und Ergebnissen, die [Sprachwahl](sprachwahl.md) selbst, Anmeldung und Warenkorb. [Skiplinks](skiplinks.md) und [Laufband](laufband.md) sind eigene Module, auch wenn sie im oder direkt am Kopfbereich stehen.

## Aufbau / Funktion

**[verbindlich]** Der Kopfbereich steht **am Anfang jeder Seite** und enthält mindestens:
- das **Logo** als Link zur Startseite,
- den **Zugang zur Hauptnavigation**: ihre Einträge direkt sichtbar oder ein **Menü-Knopf**, der sie öffnet.

**[optional]** Zusätzlich:
- **Suche**: ein Knopf, der sie öffnet, oder ein Link zur Suchseite,
- **Sprachwahl**,
- **schnelle Wege** zu wichtigen Zielen (z.B. Buchen, Tickets, Merkliste, Warenkorb), als Symbol, Text oder beides.

**[offen]** Einträge sichtbar oder Menü-Knopf — Empfehlung: Auf breiten Bildschirmen sind die Einträge sichtbar, solange sie in eine Zeile passen, sonst steht dort der Menü-Knopf, weil man sichtbare Einträge ohne Klick findet.

**[offen]** Beschriftung des Menü-Knopfs — Empfehlung: Symbol mit dem Wort „Menü", wo der Platz reicht, weil nicht alle das Symbol allein verstehen.

**[offen]** Menü-Knopf bei offenem Menü — Empfehlung: Das Menü-Symbol wechselt zum Schließen-Symbol (X), weil man so sieht, wo man das Menü wieder schließt.

**[offen]** Anordnung — Empfehlung: Logo links, Suche, Sprachwahl, schnelle Wege und Menü-Knopf rechts, alles in einer Zeile, weil viele Websites so aufgebaut sind und der Inhalt mehr Platz behält.

**[offen]** Schmale Bildschirme — Empfehlung: Logo, Suche und Menü-Knopf bleiben sichtbar, was nicht mehr passt, steht im geöffneten Menü, weil die Knöpfe sonst zu klein oder zu eng werden.

**[verbindlich]** Was auf schmalen Bildschirmen im Kopfbereich entfällt, ist an anderer Stelle erreichbar (z.B. im Menü) (WCAG 1.4.10).

**[offen]** Verhalten beim Scrollen — Empfehlung: Der Kopfbereich bleibt oben stehen, fährt beim Herunterscrollen weg und kommt beim Hochscrollen sofort zurück, weil so beim Lesen Platz ist und das Menü trotzdem nah bleibt. Auf sehr niedrigen Bildschirmen (z.B. Handy quer, starker Zoom) scrollt er mit der Seite mit, weil er sonst zu viel vom Inhalt verdeckt.

**[verbindlich]** Die Reihenfolge, in der assistive Technologien den Kopfbereich lesen und die Tabulatortaste ihn durchläuft, passt zur sichtbaren Reihenfolge (WCAG 1.3.2, 2.4.3).

Zweck: Besucher sehen auf jeder Seite, wo sie sind, und kommen von überall zur Startseite und in die Navigation.

### Kopfbereich-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Navigation` | VARIANT | `[verbindlich]` | `Menu button` (Menü-Knopf) / `Links` (Einträge der Hauptnavigation sichtbar). |
| `Menu text` | BOOLEAN | `[offen]` | Wort „Menü" am Menü-Knopf anzeigen — Empfehlung: an, wo der Platz reicht (siehe Aufbau). |
| `State` | VARIANT | `[verbindlich]` | Nur bei `Menu button`: `Closed` / `Open` (Menü geöffnet); wie sich der Knopf dabei ändert, ist `[offen]` — Empfehlung siehe Aufbau. |
| `Interaction` | VARIANT | `[verbindlich]` | Menü-Knopf: `Default` / `Focus` |
| `Search` | BOOLEAN | `[optional]` | Suche anzeigen. |
| `Language` | BOOLEAN | `[optional]` | Sprachwahl anzeigen. |
| `Quick links` | BOOLEAN | `[optional]` | Schnelle Wege anzeigen. |

Logo und Zugang zur Hauptnavigation haben keine Property zum Ausblenden, weil sie Pflicht sind.

## Interaktionsmodell

- **[verbindlich]** Links verhalten sich nach [Link](link.md), Knöpfe nach [Button](button.md). Abweichend von deren Textpflicht dürfen Logo, Suche, Menü-Knopf, Sprachwahl und schnelle Wege nur aus einem Symbol bzw. Bild bestehen; der zugängliche Name ist dann Pflicht (siehe Barrierefreiheit).
- **[verbindlich]** Elemente, die sich auf mehreren Seiten wiederholen, stehen überall in derselben Reihenfolge (WCAG 3.2.3) und sind einheitlich benannt (WCAG 3.2.4).
- **[verbindlich]** Knöpfe, die einen Bereich öffnen (Menü, Suche, Sprachwahl), reagieren auf Klick/Tap, Enter und Leertaste und schließen ihn auf demselben Weg wieder (WCAG 2.1.1). Der Fokus allein öffnet nichts, weil sich sonst beim Durchgehen mit der Tastatur ungewollt etwas öffnet.
- **[verbindlich]** Öffnet sich das Menü, bleibt der Fokus auf dem Menü-Knopf, weil man es so mit derselben Taste wieder schließen kann. Falls das Menü den Knopf verdeckt, springt der Fokus auf den Schließen-Knopf (WCAG 2.4.11).
- **[verbindlich]** Escape schließt den offenen Bereich, und der Fokus kehrt zum Knopf zurück, weil man mit der Tastatur sonst die Stelle verliert. Im Menü schließt Escape zuerst nur die aktuelle Ebene (siehe [Hauptnavigation](hauptnavigation.md)); erst in der ersten Ebene schließt es das Menü.
- **[verbindlich]** Ein Klick/Tap neben den offenen Bereich schließt ihn, weil Nutzer das erwarten. Er zählt nur, wenn er neben dem Bereich beginnt und endet, weil z.B. das Markieren von Text ihn sonst schließt. Ein eingegebener Suchtext bleibt dabei erhalten, weil beim Schließen sonst Eingaben verloren gehen.
- **[verbindlich]** Es ist immer nur ein Bereich offen, weil sich mehrere gegenseitig verdecken. Eine Sprachwahl im geöffneten Menü gehört zum Menü und schließt es nicht.
- **[verbindlich]** Falls der offene Bereich höher ist als der Bildschirm (z.B. Handy quer, starker Zoom): Er lässt sich scrollen, bis jeder Eintrag erreichbar ist (WCAG 1.4.10).
- **[verbindlich]** Falls der Kopfbereich beim Scrollen wegfährt: Er bleibt sichtbar, solange ein Bereich offen ist, und kommt zurück, sobald ein Element darin den Tastaturfokus erhält (WCAG 2.4.7, 2.4.11).
- **[verbindlich]** Solange er über dem Inhalt steht (er bleibt beim Scrollen stehen oder ist beim Hochscrollen zurückgekommen): Er verdeckt weder den Anfang des Inhalts noch Sprungziele, weil Nutzer sonst nicht sehen, wo sie sind, und das fokussierte Element darunter ist nicht vollständig verdeckt (WCAG 2.4.11).
- **[verbindlich]** Falls es eine Sprachwahl gibt: Sie verhält sich nach [Sprachwahl](sprachwahl.md).

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Der Kopfbereich ist für assistive Technologien als Kopfbereich der Seite erkennbar, genau einmal pro Seite, und die Hauptnavigation darin als Navigation (WCAG 1.3.1).
- **[verbindlich]** Das Logo hat einen zugänglichen Namen, der den Absender und das Ziel nennt (z.B. „Musterstadt – zur Startseite") (WCAG 1.1.1, 2.4.4).
- **[verbindlich]** Elemente, die nur aus einem Symbol bestehen, haben einen zugänglichen Namen (z.B. „Suche") (WCAG 1.1.1, 4.1.2).
- **[verbindlich]** Bei Knöpfen, die einen Bereich öffnen, ist für assistive Technologien erkennbar, ob er offen oder geschlossen ist (WCAG 4.1.2). Geschlossene Bereiche sind weder mit der Tastatur noch mit dem Screenreader erreichbar (WCAG 2.4.3).
- **[verbindlich]** Falls ein Symbol eine Anzahl zeigt (z.B. Merkliste, Warenkorb): Sie wird auch vorgelesen (WCAG 1.3.1), und eine Änderung wird gemeldet, ohne den Fokus zu verschieben (WCAG 4.1.3).
- **[verbindlich]** Kontraste: Text mindestens 4,5:1, großer Text (siehe Standard) mindestens 3:1 (WCAG 1.4.3); Symbole mindestens 3:1 (WCAG 1.4.11). Das gilt auch, wenn der Kopfbereich durchsichtig über einem Bild liegt. Logos sind ausgenommen.
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen wird nichts abgeschnitten oder überdeckt, und die Seite scrollt nicht seitlich; der Kopfbereich wächst dafür in der Höhe (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Website (einmal gepflegt, auf allen Seiten gleich):** Logo (Bild, Name, Ziel), Hauptnavigation; optional Suche (Ziel), Sprachen (Name, Kürzel, Ziel je Seite), schnelle Wege (Beschriftung, Ziel, optional Symbol und Anzahl).

**Übersetzbare Texte:** Name des Logos, „Menü", „Suche", „Sprache wählen", Beschriftungen der schnellen Wege, Name der Hauptnavigation, Text zur Anzahl (z.B. „3 Einträge").

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Beschriftungen `copy/default` oder `copy/sm`.

**Farbrollen** (aus `color/map` der Marke): Fläche, Text, Symbol, Fläche und Text der Anzahl, Fokus-Indikator; bei Lage über einem Bild eigene Rollen für Text und Symbol.

**Abstands- und Größenrollen:** Höhe des Kopfbereichs, Höhe des Logos, Innenabstand, Abstand zwischen den Elementen.

**Icons:** Menü, Schließen, Suche, Sprache, Symbole der schnellen Wege — als Icon-Dateien der Marke.
