---
type: Modulspezifikation
title: Textfeld mehrzeilig
description: Mehrzeiliges Formularfeld zur freien Texteingabe (Textarea) — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, textarea, textfeld, mehrzeilig, formular, interaktion, baseframework]
timestamp: 2026-12-09T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/textarea.md` bzw. `design-wiki/komponenten/textarea.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Textfeld mehrzeilig nimmt **längeren Text über mehrere Zeilen** auf (z.B. Nachricht). Einzeilige Angaben sind das [Eingabefeld](eingabefeld.md). Formatierter Text (Editor) ist nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Ein Textfeld mehrzeilig besteht aus einem **Label** und einem **Feld** mit mehreren sichtbaren Zeilen. Das Label bleibt sichtbar, auch während und nach der Eingabe.

**[optional]** Ein **Platzhalter**, ein **Hilfetext** über dem Feld, ein **Zeichenzähler** bei begrenzter Länge und ein **Fehlerzustand** mit Fehlermeldung als Text.

Zweck: Erfassung eines längeren, frei formulierten Texts.

### Textfeld-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Value` | VARIANT | `[verbindlich]` | `Empty` / `Filled` |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` |
| `Invalid` | BOOLEAN | `[optional]` | Fehlerzustand. |
| `Required` | BOOLEAN | `[optional]` | Pflichtfeld, sichtbar und nicht nur farblich gekennzeichnet (siehe Barrierefreiheit). |
| `Read-only` | BOOLEAN | `[optional]` | Text sichtbar, aber nicht änderbar; bleibt fokussierbar. |
| `Label` | TEXT | `[verbindlich]` | Sichtbare Bezeichnung. |
| `Placeholder` | TEXT | `[optional]` | Text im leeren Feld. |
| `Help text` | TEXT | `[optional]` | Hilfetext zwischen Label und Feld — über dem Feld, damit Vorschläge der Autovervollständigung und die Bildschirmtastatur ihn nicht verdecken. |
| `Counter` | BOOLEAN | `[optional]` | Zeichenzähler. |

## Interaktionsmodell

- **[verbindlich]** Klick/Tap auf Feld oder Label setzt den Fokus ins Feld. Tab erreicht und verlässt das Feld; Tippen, Löschen, Markieren und Einfügen funktionieren wie im System üblich (WCAG 2.1.1, 2.1.2).
- **[verbindlich]** Enter erzeugt einen Zeilenumbruch und sendet nicht ab; die Eingabe löst keinen Kontextwechsel aus (WCAG 3.2.2).
- **[verbindlich]** Der Text bricht innerhalb der Feldbreite um. Langer Text bleibt vollständig erreichbar (Scrollen im Feld oder Mitwachsen) und wird nicht abgeschnitten.
- **[verbindlich]** Falls eine maximale Länge gilt: Sie ist vorher erkennbar (z.B. Zeichenzähler oder Hilfetext).
- **[verbindlich]** Die Höhe ist durch Ziehen veränderbar oder wächst mit dem Inhalt; eine feste Höhe ohne eine dieser Möglichkeiten gibt es nicht. Die Starthöhe zeigt mehrere Zeilen.
- **[offen]** Ob ziehbar oder mitwachsend — Projekt-Entscheid.

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Das Label ist programmatisch mit dem Feld verknüpft und bildet seinen zugänglichen Namen (WCAG 1.3.1, 2.5.3). Der Platzhalter ersetzt das Label nicht.
- **[verbindlich]** Falls eingesetzt: Fehler und Pflicht werden in Text benannt, sind für assistive Technologien erkennbar und mit dem Feld verknüpft; die Meldung sagt, was zu tun ist (WCAG 1.4.1, 3.3.1, 3.3.2, 3.3.3, 4.1.3).
- **[verbindlich]** Falls eingesetzt: Der Hilfetext ist programmatisch mit dem Feld verknüpft und wird beim Fokus vorgelesen (WCAG 1.3.1).
- **[verbindlich]** Falls ein Zeichenzähler eingesetzt wird: Der Stand ist für assistive Technologien erreichbar, ohne dass jedes Zeichen eine Ansage auslöst (WCAG 4.1.3).
- **[verbindlich]** Kontraste: Feldrahmen mindestens 3:1 (WCAG 1.4.11); Texte mindestens 4,5:1 (WCAG 1.4.3).
- **[offen]** AAA: Texte mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7).
- **[verbindlich]** Der Fokus-Indikator hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA: Fokus-Indikator mindestens 2 CSS-Pixel, umschließend, mindestens 3:1 (WCAG 2.4.13).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleibt alles vollständig lesbar (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Textfeld:** Label, optional Platzhalter, Hilfetext, maximale Länge, Fehlermeldung.

**Farbrollen** (aus `color/map` der Marke): Fläche und Rahmen Feld, Text Eingabe und Platzhalter, Label, Hilfetext und Zähler, Fokus-Indikator, Fehlerzustand (`color/map/state/…`), Read-only (falls eingesetzt).

**Typografie-Rollen:** Label, Eingabe und Platzhalter, Hilfetext, Zähler und Fehlermeldung.

**Abstands- und Größenrollen:** Starthöhe und Innenabstand Feld, Abstand Label–Feld–Hilfetext, Rahmenstärke.

Gemeinsame Feld-, Label- und Fehlerrollen mit [Eingabefeld](eingabefeld.md) und [Select](select.md) bevorzugen.
