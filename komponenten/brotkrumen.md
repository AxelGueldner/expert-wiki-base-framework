---
type: Modulspezifikation
title: Brotkrumen
description: Weg von der Startseite bis zur aktuellen Seite als Folge von Links — markenneutrale BaseFramework-Baseline.
tags: [komponente, brotkrumen, breadcrumb, navigation, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/brotkrumen.md` bzw. `design-wiki/komponenten/brotkrumen.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Brotkrumen zeigen nur den Weg zur aktuellen Seite. Hauptnavigation, Menüs mit Nachbarseiten und das Einklappen der mittleren Einträge sind nicht Teil dieser Baseline. Strukturierte Daten für Suchmaschinen gehören zur Umsetzungsebene, nicht zum Modul.

## Aufbau / Funktion

**[verbindlich]** Die Brotkrumen zeigen den Weg von der **Startseite** bis zur **aktuellen Seite** in dieser Reihenfolge. Zwischen zwei Einträgen steht ein **Trennzeichen**. Jeder übergeordnete Eintrag ist ein Link.

**[verbindlich]** Die **aktuelle Seite** steht am Ende und ist als aktuelle Seite erkennbar — nicht allein über die Farbe (z.B. zusätzlich ohne Unterstreichung oder in anderer Schriftstärke) (WCAG 1.4.1).

**[offen]** Aktuelle Seite als Link (auf sich selbst) oder als Text — Empfehlung: als Link, weil so alle Einträge gleich aufgebaut sind. Sie ist in jedem Fall für assistive Technologien als aktuelle Seite erkennbar (siehe Barrierefreiheit).

Zweck: zeigen, wo die Seite in der Struktur der Website liegt, und den schnellen Weg zurück zu übergeordneten Seiten bieten.

### Brotkrumen-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Separator` | VARIANT | `[offen]` | Trennzeichen zwischen den Einträgen, als Icon (z.B. Pfeil, Chevron) oder Zeichen (z.B. „/") — Art und Namen legt das Projekt fest; Empfehlung: Chevron als Icon, weil er die Richtung zeigt. |

### Eintrag-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Text` | TEXT | `[verbindlich]` | Name der Seite. |
| `Current` | BOOLEAN | `[verbindlich]` | Eintrag ist die aktuelle Seite (immer der letzte). |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` — für jeden Link, auch die aktuelle Seite, falls sie ein Link ist. |

## Interaktionsmodell

- **[verbindlich]** Bei Platzmangel brechen die Brotkrumen in mehrere Zeilen um. Weder die Seite noch die Brotkrumen scrollen seitlich; alle Einträge bleiben ohne Scrollen sichtbar (WCAG 1.4.10).
- **[verbindlich]** Jeder Link ist per Tab erreichbar, in der Reihenfolge des Wegs; Klick/Tap oder Enter führt zum Ziel (WCAG 2.1.1, 2.4.3).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Die Brotkrumen sind für assistive Technologien als benannter Navigationsbereich erkennbar; die Reihenfolge der Einträge bleibt erhalten (WCAG 1.3.1).
- **[verbindlich]** Die aktuelle Seite ist für assistive Technologien als aktuelle Seite erkennbar (WCAG 1.3.1).
- **[verbindlich]** Trennzeichen — auch als Icon — sind reine Gestaltung und werden von assistiven Technologien nicht vorgelesen (WCAG 1.1.1).
- **[verbindlich]** Jeder Link hat einen verständlichen Namen — den Namen der Zielseite (WCAG 2.4.4).
- **[verbindlich]** Der Fokus-Indikator auf einem Link ist sichtbar (WCAG 2.4.7).
- **[verbindlich]** Der Fokus-Indikator hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt den Link und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Erhält ein Link den Fokus, ist er nicht vollständig von anderen Inhalten verdeckt (z.B. fixierter Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[verbindlich]** Kontraste: Text der Links und der aktuellen Seite mindestens 4,5:1 gegen seine Fläche (WCAG 1.4.3).
- **[offen]** AAA: Text mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Links und aktuelle Seite unterscheiden sich nicht allein über die Farbe (WCAG 1.4.1).
- **[verbindlich]** Zielgröße: Jeder Link ist mindestens 24 × 24 CSS-Pixel groß oder hat so viel Abstand, dass ein Kreis mit 24 CSS-Pixel Durchmesser auf seiner Mitte weder einen anderen Link noch den Kreis eines anderen kleinen Links überschneidet (WCAG 2.5.8).
- **[offen]** AAA: Zielgröße mindestens 44 × 44 CSS-Pixel (WCAG 2.5.5).
- **[verbindlich]** Bei 200 % Textvergrößerung bleiben alle Einträge vollständig lesbar; Text wird nicht abgeschnitten (WCAG 1.4.4).
- **[verbindlich]** Bei vergrößerten Text-Abständen (Zeilen-, Absatz-, Buchstaben- und Wortabstand) bleibt alles vollständig lesbar (WCAG 1.4.12).

Die Brotkrumen erfüllen selbst die AAA-Anforderung, dass die Position innerhalb der Website erkennbar ist (WCAG 2.4.8).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Eintrag:** Name der Seite, Ziel (Link) — bei der aktuellen Seite nur, falls sie als Link erscheint.

**Farbrollen** (aus `color/map` der Marke): Text der Links, Text der aktuellen Seite, Trennzeichen bzw. Trenn-Icon, Fokus-Indikator.

**Übersetzbare Texte:** Name des Navigationsbereichs (z.B. „Sie sind hier"), Hinweis auf die aktuelle Seite für Screenreader.

**Typografie-Rollen:** Einträge (Links und aktuelle Seite).

**Abstands- und Größenrollen:** Abstand zwischen Eintrag und Trennzeichen, Zeilenabstand beim Umbruch, Größe des Trennzeichens.
