---
type: Modulspezifikation
title: Hero
description: Großer Einstieg am Anfang einer Seite mit Überschrift und einem Bild, optional einem Video oder mehreren Elementen als Slider. Markenneutrale BaseFramework-Baseline.
tags: [komponente, hero, buehne, bild, video, slider, barrierefreiheit, baseframework]
timestamp: 2026-12-23T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/hero.md` bzw. `design-wiki/komponenten/hero.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Der Hero verwendet andere Module und regelt nur, was dazukommt. Das Bild folgt dem [Bild](bild.md), ein Video dem [Video](video.md), das Blättern dem [Slider](slider.md), der Button dem [Button](button.md) bzw. [Link](link.md). Ein Bild ohne Überschrift ist kein Hero, sondern ein [Bild](bild.md); eine Karte, die auf ein Ziel verweist, ist ein [Teaser](teaser.md). Höhe, Zuschnitt und Lage des Texts sind Sache des Projekts. Suche oder Formular im Hero sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Ein Hero besteht aus einer **Überschrift** und einem **Medium**. Er steht am Anfang des Inhalts und höchstens einmal pro Seite, weil er in das Thema der ganzen Seite einführt.

Das Medium gibt es in drei Formen:
- **[verbindlich]** ein einzelnes **Bild**,
- **[optional]** ein einzelnes **Video**,
- **[optional]** ein **Slider** mit mehreren Elementen. Jedes Element hat ein eigenes Bild oder Video und eine eigene Überschrift.

**[optional]** Zusätzlich:
- ein kurzer **Text**,
- ein **Button** bzw. **Link** zu einem Ziel (z.B. „Jetzt entdecken").

**[verbindlich]** Falls der Text auf dem Medium liegt: Er bleibt überall lesbar, unabhängig vom Motiv, z.B. durch eine eigene Fläche oder eine Abdunklung hinter dem Text (Kontraste siehe Barrierefreiheit). Er ist auch lesbar, solange das Medium lädt oder wenn es fehlt, weil heller Text sonst auf hellem Grund verschwindet.

**[verbindlich]** Der Text verdeckt weder die Bedienelemente des Mediums (z.B. Anhalten, Vor/Zurück) noch Untertitel, ©- und KI-Zeichen, weil sie sonst nicht zu lesen oder zu treffen sind.

**[verbindlich]** Bilder und Videos behalten im Hero ihre **KI-Kennzeichnung** nach [Bild](bild.md) bzw. [Video](video.md), falls sie eine brauchen; sie lässt sich im Hero nicht abschalten (EU AI Act, Art. 50). Die **Urheberangabe** erscheint, wenn das Medium eine hat und der Hero sie zeigt.

**[offen]** Urheberangabe im Modul anzeigen — Empfehlung: anzeigen, weil Bildlizenzen oft die Nennung verlangen; die Entscheidung gilt für das ganze Modul (siehe [Bild](bild.md)).

Zweck: auf den ersten Blick zeigen, worum es auf der Seite geht, und zum wichtigsten Ziel führen.

### Hero-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Media` | VARIANT | `[verbindlich]` | `Image` — einzelnes Bild. |
| `Media` = `Video` | VARIANT-Wert | `[optional]` | Einzelnes Video. |
| `Media` = `Slider` | VARIANT-Wert | `[optional]` | Mehrere Elemente zum Blättern. |

### Element-Property (bei `Slider` pro Element)

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Title` | TEXT | `[verbindlich]` | Überschrift. |
| `Text` | BOOLEAN | `[optional]` | Text anzeigen. |
| `Hero text` | TEXT | `[optional]` | Inhalt des Texts. |
| `Button` | BOOLEAN | `[optional]` | Button bzw. Link anzeigen. |

Die Beschriftung des Buttons ist keine eigene Property: Die Button-Instanz im Hero ist freigegeben, der Designer ändert den Text direkt dort. Dasselbe gilt für Urheberangabe (`Copyright`) und KI-Kennzeichnung (`AI label`) am Medium (siehe [Bild](bild.md)).

Die Stufe der Überschrift in der Gliederung ist keine Figma-Property — sie hängt von der Seite ab (siehe Barrierefreiheit).

## Interaktionsmodell

- **[verbindlich]** Klickbar ist nur der Button bzw. Link, nicht der ganze Hero, weil auf derselben Fläche weitere Bedienelemente liegen können (z.B. Anhalten, Vor/Zurück, ©-Zeichen) und man sonst versehentlich die Seite wechselt.
- **[verbindlich]** Das Bild bzw. das Vorschaubild des Videos lädt sofort und mit Vorrang (siehe [Bild](bild.md)). Bei `Slider` gilt das nur für das erste Element; die anderen laden erst, wenn sie gebraucht werden, weil der Einstieg sonst langsamer erscheint.
- **[verbindlich]** Falls `Video` eingesetzt wird: Es folgt dem [Video](video.md), auch wenn es von selbst startet (kein Ton, Anhalten, „Bewegung reduzieren"). Überschrift, Text und Button bleiben sichtbar, während es läuft, weil sie den Einstieg in die Seite tragen.
- **[verbindlich]** Falls `Slider` eingesetzt wird: Er folgt dem [Slider](slider.md). Mit nur einem Element ist der Hero ein einzelnes Bild bzw. Video ohne Steuerung.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Die Überschrift ist für assistive Technologien als Überschrift erkennbar. Ihre Stufe richtet sich nach der Gliederung der Seite, unabhängig von ihrer Optik (WCAG 1.3.1; siehe [Typografie-Rollen](../standards/typografie.md)).
- **[verbindlich]** Falls `Slider` eingesetzt wird: Die Überschriften aller Elemente haben dieselbe Stufe, und die Hauptüberschrift der Seite steht außerhalb des Sliders, weil die Seite sonst mehrere Hauptüberschriften hätte.
- **[verbindlich]** Falls `Slider` eingesetzt wird: Er hat einen eigenen Namen (z.B. „Aktuelle Themen"), weil die Überschriften darin nur je ein Element benennen (WCAG 4.1.2).
- **[verbindlich]** Das Bild ist als Gestaltung gekennzeichnet, wenn es nur Stimmung vermittelt; zeigt es mehr, als im Text steht, hat es einen Alternativtext nach [Bild](bild.md) (WCAG 1.1.1). Für Videos gilt entsprechend das [Video](video.md).
- **[verbindlich]** Kontraste: Text mindestens 4,5:1 gegen das, was direkt dahinter liegt, großer Text (siehe Standard) mindestens 3:1 (WCAG 1.4.3) — bei Text auf einem Bild an jeder Stelle des Texts, bei Text auf einem Video in jeder Szene. Symbole von Bedienelementen mindestens 3:1 (WCAG 1.4.11).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen wächst der Hero in der Höhe mit; Text und Button werden nicht abgeschnitten oder überdeckt (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Hero** (bei `Slider` pro Element): Überschrift, Bild mit den Angaben nach [Bild](bild.md) oder Video mit den Angaben nach [Video](video.md); optional Text, Beschriftung und Ziel des Buttons. Bei `Slider` zusätzlich dessen Name.

**Übersetzbare Texte:** keine eigenen festen Texte — Überschrift, Text, Button und Name des Sliders sind Inhalte; Texte der Bedienelemente nach [Bild](bild.md), [Video](video.md) und [Slider](slider.md).

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Überschrift `title/h…`, Text `copy/default` oder `copy/lg`.

**Farbrollen** (aus `color/map` der Marke): Überschrift, Text, optional Fläche bzw. Abdunklung hinter dem Text, Fokus-Indikator.

**Abstands- und Größenrollen:** Mindesthöhe, Innenabstand, Abstand zwischen Überschrift, Text und Button, maximale Breite des Texts.
