---
type: Modulspezifikation
title: Eingabefeld
description: Einzeiliges Formularfeld zur freien Texteingabe — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, eingabefeld, input, textfeld, formular, interaktion, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/eingabefeld.md` bzw. `design-wiki/komponenten/eingabefeld.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Eingabefeld nimmt **eine Zeile** freien Text auf (z.B. Name, E-Mail, Telefon). Mehrzeiliger Text ist das [Textfeld mehrzeilig](textarea.md), Auswahl aus festen Optionen [Select](select.md), [Radiobutton](radiobutton.md) oder [Checkbox](checkbox.md), ein Datum das [Datumsfeld](datumsfeld.md). Felder mit eigener Bedienlogik (Suche mit Vorschlägen, Passwort-Schalter, Zahl mit Plus/Minus) sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Ein Eingabefeld besteht aus einem **Label** und einem **Feld**, in das getippt wird. Das Label bleibt sichtbar, auch während und nach der Eingabe.

**[optional]** Ein **Platzhalter** (z.B. Beispiel-Format „max@beispiel.de"), ein **Hilfetext** und ein **Fehlerzustand** mit Fehlermeldung als Text bei Pflichtfeldern bzw. Prüfregeln.

**[offen]** Position des Hilfetexts — Empfehlung: zwischen Label und Feld, weil Vorschläge der Autovervollständigung und die Bildschirmtastatur den Bereich unter dem Feld verdecken.

Zweck: Erfassung einer kurzen, frei formulierten Angabe.

### Eingabefeld-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Value` | VARIANT | `[verbindlich]` | `Empty` / `Filled` |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` |
| `Invalid` | VARIANT | `[optional]` | `true` / `false` — Fehlerzustand. |
| `Required` | BOOLEAN | `[optional]` | Pflichtfeld, sichtbar und nicht nur farblich gekennzeichnet (siehe Barrierefreiheit). |
| `Label` | TEXT | `[verbindlich]` | Sichtbare Bezeichnung. |
| `Placeholder` | TEXT | `[optional]` | Text im leeren Feld. |
| `Help text` | TEXT | `[optional]` | Hilfetext zum Feld (Position siehe Aufbau). |

## Interaktionsmodell

- **[verbindlich]** Klick/Tap auf Feld oder Label setzt den Fokus ins Feld. Das Feld ist per Tab erreichbar; Tippen, Löschen, Markieren und Einfügen funktionieren wie im System üblich.
- **[verbindlich]** Die Eingabe löst keinen Kontextwechsel aus (kein Absenden, kein Seitenwechsel, kein Sprung ins nächste Feld) (WCAG 3.2.2).
- **[verbindlich]** Längerer Text bleibt vollständig erreichbar und wird nicht abgeschnitten gespeichert.
- **[verbindlich]** Das Feld erwartet die passende Eingabeart (z.B. E-Mail, Telefon), weil Mobilgeräte so die passende Tastatur zeigen. Bei Angaben wie E-Mail, Benutzernamen, Codes oder Suchbegriffen korrigiert das Gerät nicht automatisch und schreibt nicht groß, weil Korrekturen solche Angaben unbemerkt verfälschen.
- **[verbindlich]** Falls ein Fehlerzustand eingesetzt wird: Er verschwindet, sobald die Ursache behoben ist, nicht erst beim erneuten Absenden, weil Nutzer so sofort sehen, dass die Angabe jetzt stimmt.
- **[verbindlich]** Falls ein Fehlerzustand eingesetzt wird: Die Eingabe bleibt erhalten, weil Nutzer sie sonst neu eingeben müssen.
- **[verbindlich]** Falls ein Fehlerzustand eingesetzt wird: Geprüft wird beim Verlassen des Felds (nur wenn es bearbeitet wurde) und erneut beim Absenden, nicht bei jedem Tastendruck, weil Fehler so früh auffallen, ohne während des Tippens zu stören. Während des Tippens wird nur geprüft, ob ein angezeigter Fehler behoben ist; neue Fehler erscheinen erst beim Verlassen, weil sie sonst mitten im Tippen auftauchen.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Das Label ist programmatisch mit dem Feld verknüpft und bildet seinen zugänglichen Namen (WCAG 1.3.1, 2.5.3). Der Platzhalter ersetzt das Label nicht; wichtige Angaben zum Format stehen im Label oder Hilfetext, nie allein im Platzhalter (er verschwindet bei der Eingabe).
- **[verbindlich]** Das Label beschreibt, was einzugeben ist (WCAG 2.4.6).
- **[verbindlich]** Fragt das Feld eine Angabe zur Person ab (z.B. Name, E-Mail, Adresse), ist der Zweck programmatisch bestimmbar, damit automatisch ausgefüllt werden kann (WCAG 1.3.5).
- **[verbindlich]** Falls eingesetzt: Fehler und Pflicht werden in Text benannt, sind für assistive Technologien erkennbar und mit dem Feld verknüpft; die Meldung sagt, was zu tun ist, bei Formatfehlern mit Beispiel (WCAG 1.4.1, 3.3.1, 3.3.2, 3.3.3, 4.1.3).
- **[verbindlich]** Falls eingesetzt: Der Hilfetext ist programmatisch mit dem Feld verknüpft und wird beim Fokus vorgelesen (WCAG 1.3.1).
- **[verbindlich]** Kontraste: Feldrahmen mindestens 3:1 (WCAG 1.4.11); Label, Eingabe, Platzhalter, Hilfetext und Fehlermeldung mindestens 4,5:1 (WCAG 1.4.3).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Eingabefeld:** Label, Eingabeart bzw. Zweck, optional Platzhalter, Hilfetext, Fehlermeldung.

**Farbrollen** (aus `color/map` der Marke): Fläche und Rahmen Feld, Text Eingabe und Platzhalter, Label, Hilfetext, Fokus-Indikator, Fehlerzustand (`color/map/state/…`) (falls eingesetzt).

**Übersetzbare Texte:** Pflicht-Kennzeichnung (z.B. „Pflichtfeld"), Fehlermeldungen, Platzhalter.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Label, Eingabe und Platzhalter, Hilfetext und Fehlermeldung.

**Abstands- und Größenrollen:** Innenabstand Feld, Abstand Label–Feld–Hilfetext, Rahmenstärke.

Gemeinsame Feld-, Label- und Fehlerrollen mit [Select](select.md) und [Textfeld mehrzeilig](textarea.md) bevorzugen.
