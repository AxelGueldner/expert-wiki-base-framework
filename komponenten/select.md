---
type: Modulspezifikation
title: Select
description: Formularelement zur Auswahl einer Option aus einer aufklappbaren Liste — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, select, dropdown, formular, interaktion, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/select.md` bzw. `design-wiki/komponenten/select.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Select dient der Auswahl **einer** Option. Für wenige Optionen (Richtwert: bis fünf) ist der [Radiobutton](radiobutton.md) vorzuziehen; Mehrfachauswahl ist immer eine [Checkbox](checkbox.md)-Gruppe. Das Select eignet sich für viele Optionen oder bekannte Listen (z.B. Land, Anrede). Ein Feld mit Texteingabe und Vorschlagsliste ist nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Ein Select besteht aus einem **Label**, einem **Feld** (zeigt die gewählte Option und ein Symbol zum Aufklappen) und einer **Optionsliste**, die sich beim Aktivieren öffnet. Das Label bleibt sichtbar.

**[optional]** Ein **Platzhalter** (z.B. „Bitte wählen"), ein **Hilfetext** und ein **Fehlerzustand** mit Fehlermeldung als Text bei Pflicht-Selects.

**[offen]** Position des Hilfetexts — Empfehlung: zwischen Label und Feld, weil die geöffnete Optionsliste den Bereich unter dem Feld verdeckt.

Zweck: Auswahl einer Option platzsparend in einem Feld.

### Select-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `State` | VARIANT | `[verbindlich]` | `Closed` / `Open` |
| `Value` | VARIANT | `[verbindlich]` | `Empty` / `Filled` |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` |
| `Invalid` | VARIANT | `[optional]` | `true` / `false` — Fehlerzustand. |
| `Required` | BOOLEAN | `[optional]` | Pflichtauswahl, sichtbar und nicht nur farblich gekennzeichnet (siehe Barrierefreiheit). |
| `Label` | TEXT | `[verbindlich]` | Sichtbare Bezeichnung. |
| `Placeholder` | TEXT | `[optional]` | Text, solange nichts gewählt ist. |
| `Help text` | TEXT | `[optional]` | Hilfetext zum Feld (Position siehe Aufbau). |

**Pro Option** (nur bei markenspezifisch gestalteter Optionsliste): `State` = `Unselected` / `Selected` (VARIANT, `[verbindlich]`), `Highlighted` = `true` / `false` (VARIANT, `[verbindlich]`, per Tastatur markiert), `Label` (TEXT, `[verbindlich]`).

## Interaktionsmodell

- **[verbindlich]** Klick/Tap auf das Feld öffnet und schließt die Liste; Klick auf das Label setzt den Fokus auf das Feld.
- **[verbindlich]** Die Wahl übernimmt die Option, schließt die Liste und lässt den Fokus auf dem Feld. Escape bzw. Klick außerhalb schließt ohne Änderung.
- **[verbindlich]** Alles ist per Tastatur bedienbar, ohne Tastaturfalle, in logischer Reihenfolge (WCAG 2.1.1, 2.1.2, 2.4.3): Öffnen, Bewegen durch die Optionen und Wählen folgen der Konvention des jeweiligen Systems.
- **[verbindlich]** Die Änderung des Werts löst keinen Kontextwechsel aus (kein Absenden, kein Seitenwechsel) (WCAG 3.2.2).
- **[verbindlich]** Bei Pflicht-Selects ist beim Laden keine Option vorausgewählt; das Feld bleibt leer bzw. zeigt den Platzhalter (falls eingesetzt), bis gewählt wird — so wird keine Angabe unbemerkt übernommen.
- **[verbindlich]** Falls ein Fehlerzustand eingesetzt wird: Geprüft wird beim Verlassen des Felds (nur wenn es bearbeitet wurde) und erneut beim Absenden, nicht bei jedem Tastendruck, weil Fehler so früh auffallen, ohne schon beim Durchgehen der Optionen zu stören.
- **[verbindlich]** Falls ein Fehlerzustand eingesetzt wird: Er verschwindet, sobald die Ursache behoben ist, nicht erst beim erneuten Absenden, weil Nutzer so sofort sehen, dass die Angabe jetzt stimmt.
- **[offen]** Vorauswahl bei optionalen Selects (Platzhalter vs. vorbelegte Option) — Empfehlung: Platzhalter, weil sonst unbemerkt eine Angabe übernommen wird.
- **[offen]** Optionsliste markenspezifisch gestaltet oder Systemliste des Browsers — Empfehlung: Systemliste, höchstens im Aussehen an die Marke angepasst, weil ein nachgebautes Listenfeld Tastatur, Screenreader und Mobilgeräte schlechter unterstützt.

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Das Label ist programmatisch mit dem Feld verknüpft und bildet seinen zugänglichen Namen (WCAG 1.3.1, 2.5.3). Der Platzhalter ersetzt das Label nicht.
- **[verbindlich]** Das Label beschreibt, was zu wählen ist (WCAG 2.4.6).
- **[verbindlich]** Fragt das Select eine Angabe zur Person ab (z.B. Land, Anrede), ist der Zweck programmatisch bestimmbar, damit automatisch ausgefüllt werden kann (WCAG 1.3.5).
- **[verbindlich]** Für assistive Technologien sind erkennbar: Auswahl-Element, Liste offen/geschlossen, gewählte und hervorgehobene Option (WCAG 4.1.2).
- **[verbindlich]** Gewählte und hervorgehobene Option sind nicht allein an Farbe erkennbar (WCAG 1.4.1).
- **[verbindlich]** Falls eingesetzt: Fehler und Pflicht werden in Text benannt, sind für assistive Technologien erkennbar und mit dem Feld verknüpft; die Meldung sagt, was zu tun ist (WCAG 1.4.1, 3.3.1, 3.3.2, 3.3.3, 4.1.3).
- **[verbindlich]** Falls eingesetzt: Der Hilfetext ist programmatisch mit dem Feld verknüpft und wird beim Fokus vorgelesen (WCAG 1.3.1).
- **[verbindlich]** Feld mindestens **24 × 24 CSS-Pixel**, bei markenspezifisch gestalteter Optionsliste auch die Optionen (WCAG 2.5.8; die Liste des Browsers ist davon ausgenommen).
- **[verbindlich]** Kontraste: Feldrahmen und Aufklapp-Symbol mindestens 3:1 (WCAG 1.4.11); Texte mindestens 4,5:1 (WCAG 1.4.3).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Select:** Label, Optionen (Text und Wert), optional Platzhalter, Hilfetext, Fehlermeldung.

**Farbrollen** (aus `color/map` der Marke): Fläche und Rahmen Feld, Text Wert und Platzhalter, Aufklapp-Symbol, Fläche Liste, hervorgehobene und gewählte Option, Fokus-Indikator, Fehlerzustand (`color/map/state/…`).

**Übersetzbare Texte:** Pflicht-Kennzeichnung (z.B. „Pflichtfeld"), Fehlermeldungen, Platzhalter (z.B. „Bitte wählen").

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Label, Wert und Optionen, Hilfetext und Fehlermeldung.

**Abstands- und Größenrollen:** Innenabstand Feld und Option, Abstand Label–Feld, maximale Listenhöhe, Rahmenstärke.

**Icon:** Aufklapp-Symbol — als Icon-Datei der Marke. Gemeinsame Feld-, Label- und Fehlerrollen mit [Eingabefeld](eingabefeld.md) und [Textfeld mehrzeilig](textarea.md) bevorzugen.
