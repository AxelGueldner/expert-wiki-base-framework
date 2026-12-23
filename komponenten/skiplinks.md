---
type: Modulspezifikation
title: Skiplinks
description: Sprunglinks am Seitenanfang, mit denen Tastatur- und Screenreader-Nutzer wiederkehrende Bereiche überspringen (z.B. direkt zum Hauptinhalt). Markenneutrale BaseFramework-Baseline.
tags: [komponente, skiplinks, sprunglinks, navigation, tastatur, barrierefreiheit, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/skiplinks.md` bzw. `design-wiki/komponenten/skiplinks.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Skiplinks führen zu den **großen Bereichen der Seite**. Ein Inhaltsverzeichnis mit Sprüngen zu einzelnen Abschnitten, „Nach oben"-Links und die Hauptnavigation selbst sind nicht Teil dieser Baseline; weitere Ziele (z.B. Suche) ergänzt das Projekt. Anders als der [Link](link.md) hat ein Skiplink eine eigene Fläche, weil er über anderen Inhalten erscheint.

## Aufbau / Funktion

**[verbindlich]** Jede Seite mit wiederkehrenden Bereichen (z.B. Kopfbereich, Navigation) hat Skiplinks, mit denen man sie überspringen kann. WCAG 2.4.1 verlangt einen solchen Weg; Skiplinks sind es, weil sie auch Tastaturnutzer ohne Screenreader sehen und nutzen können. Es sind mindestens diese drei (Praxis: 3 von 3 Beispielprojekten) (weitere Ziele ergänzt das Projekt, siehe Abgrenzung), auf allen Seiten in dieser Reihenfolge (WCAG 3.2.3), weil die Bereiche so auf der Seite aufeinander folgen:
1. **Zur Hauptnavigation**
2. **Zum Hauptinhalt**
3. **Zum Fußbereich**

**[verbindlich]** Fehlt ein Ziel auf einer Seite, entfällt sein Skiplink, weil er sonst ins Leere führt.

**[verbindlich]** Der Text nennt das Ziel (z.B. „Zum Hauptinhalt springen") (WCAG 2.4.4).

**[verbindlich]** Hat ein Skiplink den Tastaturfokus, ist er sichtbar (WCAG 2.4.7) und vollständig zu sehen, auch nicht teilweise vom Kopfbereich verdeckt, weil man sonst nicht lesen kann, wohin er springt (geht über WCAG 2.4.11 hinaus).

**[offen]** Darstellung — Empfehlung: Die Skiplinks sind ausgeblendet und erscheinen einzeln bei Tastaturfokus, oben auf der Seite und über dem Inhalt, weil sie so niemanden stören, der sie nicht braucht.

**[verbindlich]** Falls sie ausgeblendet sind: Sie bleiben per Tastatur und für Screenreader erreichbar (WCAG 2.1.1).

Zweck: Wer mit der Tastatur oder einem Screenreader arbeitet, muss nicht auf jeder Seite erst durch die ganze Navigation.

### Skiplink-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Text` | TEXT | `[verbindlich]` | Sichtbarer Text, nennt das Ziel. |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` |

`Focus` zeigt den Skiplink mit Fokus-Indikator; nach der Empfehlung unter Darstellung ist er nur in diesem Zustand sichtbar.

## Interaktionsmodell

- **[verbindlich]** Die Skiplinks sind die ersten Halte in der Tab-Reihenfolge der Seite, jeder einzeln erreichbar, weil sie nur so die wiederkehrenden Bereiche überspringen helfen. Nur ein Fenster, das die Seite sperrt (z.B. Cookie-Einwilligung, [Dialog](dialog.md)), darf davor kommen.
- **[verbindlich]** Enter oder Klick/Tap löst den Skiplink aus, einen Skiplink, der etwas öffnet, zusätzlich die Leertaste wie beim [Button](button.md) (WCAG 2.1.1).
- **[verbindlich]** Nach dem Auslösen springen die Ansicht **und die Tastaturposition** zum Ziel: Der nächste Tab führt zum ersten Bedienelement im Ziel (WCAG 2.4.1, 2.4.3).
- **[verbindlich]** Falls der Kopfbereich über dem Inhalt stehen kann (er bleibt beim Scrollen stehen oder kommt beim Hochscrollen zurück, siehe [Kopfbereich](kopfbereich.md)): Das Ziel beginnt direkt **unter** dem Kopfbereich, nicht dahinter — auf jeder Bildschirmgröße, nach seiner tatsächlichen Höhe, weil Nutzer sonst nicht sehen, wo sie sind. Auch das Bedienelement, das danach den Fokus erhält, ist nicht vollständig verdeckt (WCAG 2.4.11).
- **[verbindlich]** Falls die Hauptnavigation geschlossen ist (z.B. hinter einem Menü-Symbol): Der Skiplink öffnet sie und setzt den Fokus hinein, oder er führt zu dem Bedienelement, das sie öffnet (WCAG 2.4.3).

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Für assistive Technologien ist ein Skiplink, der zu einem Ziel springt, ein Link; einer, der etwas öffnet, eine Schaltfläche (WCAG 4.1.2).
- **[verbindlich]** Die Skiplinks sind für assistive Technologien als Liste in einem benannten Navigationsbereich erkennbar (z.B. „Sprunglinks"), weil Nutzer so ihre Anzahl kennen und sie von der Hauptnavigation unterscheiden.
- **[verbindlich]** Kontrast: Text mindestens 4,5:1 gegen die Fläche des Skiplinks (WCAG 1.4.3).
- **[offen]** Lage des Fokus-Indikators — Empfehlung: innerhalb der Fläche des Skiplinks, weil er über wechselnden Inhalten erscheint (z.B. Logo, Bild) und der Kontrast außen nicht sicher ist.

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Skiplink:** Text, Ziel auf der Seite (bzw. der Bereich, den er öffnet).

**Übersetzbare Texte:** Text jedes Skiplinks („Zur Hauptnavigation springen", „Zum Hauptinhalt springen", „Zum Fußbereich springen"), Name des Navigationsbereichs („Sprunglinks").

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Text `copy/default`.

**Farbrollen** (aus `color/map` der Marke): Fläche, Text, Fokus-Indikator. Rollen gemeinsam mit dem [Button](button.md) bevorzugen.

**Abstands- und Größenrollen:** Innenabstand, Abstand zum oberen Rand der Seite, optional Eckenradius.
