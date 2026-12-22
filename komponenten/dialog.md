---
type: Modulspezifikation
title: Dialog
description: Fenster über der Seite mit Überschrift, freiem Inhalt und Schließen-Knopf; die Seite dahinter ist gesperrt, solange es offen ist. Markenneutrale BaseFramework-Baseline.
tags: [komponente, dialog, fenster, modal, overlay, barrierefreiheit, baseframework]
timestamp: 2026-12-15T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/dialog.md` bzw. `design-wiki/komponenten/dialog.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Der Dialog regelt nur das **Fenster**: Öffnen, Schließen und Fokus. Der Inhalt folgt seinen eigenen Modulen. Die Großansicht eines Mediums ist die [Lightbox](lightbox.md). Menüs, Tooltips, kurze Meldungen und die Cookie-Einwilligung sind keine Dialoge im Sinn dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Der Dialog ist ein Fenster über der Seite. Die Seite dahinter ist abgedeckt, lässt sich nicht bedienen und nicht scrollen, solange er offen ist.

**[verbindlich]** Er besteht aus:
- einer **Überschrift**, die sagt, worum es geht,
- dem **Inhalt** (z.B. Text, Liste, Formular),
- einem Knopf zum **Schließen**.

**[verbindlich]** Ist der Inhalt höher als der Bildschirm, scrollt er im Dialog; der Schließen-Knopf bleibt dabei sichtbar, damit Nutzer jederzeit hinauskommen.

**[optional]** **Aktionen** am Ende des Dialogs (z.B. „Anwenden"), als [Button](button.md).

**[verbindlich]** Es ist immer nur ein Dialog offen, weil Nutzer sonst nicht wissen, welchen sie gerade schließen.

Zweck: etwas zeigen oder abfragen, ohne dass Nutzer die Seite verlassen.

### Dialog-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Headline` | TEXT | `[verbindlich]` | Text der Überschrift. |
| `Content` | INSTANCE_SWAP | `[verbindlich]` | Inhalt des Dialogs. |
| `Actions` | BOOLEAN | `[optional]` | Aktionen am Ende anzeigen. |

## Interaktionsmodell

- **[verbindlich]** Der Dialog öffnet sich per Klick/Tap, Enter oder Leertaste auf einem Knopf (WCAG 2.1.1) — nie allein dadurch, dass etwas den Fokus erhält (WCAG 3.2.1).
- **[optional]** Abweichend davon öffnet er sich von selbst, für einen wichtigen Hinweis. Hat der Nutzer ihn geschlossen, erscheint derselbe Hinweis während des Besuchs nicht noch einmal, weil er sonst auf jeder Seite stört.
- **[offen]** AAA: Nutzer können Dialoge, die sich von selbst öffnen, unterdrücken oder aufschieben, außer bei Notfällen (WCAG 2.2.4).
- **[verbindlich]** Beim Öffnen springt der Fokus in den Dialog: auf das erste Bedienelement oder, bei langem Text, auf die Überschrift, damit der Anfang sichtbar bleibt (WCAG 2.4.3).
- **[verbindlich]** Solange der Dialog offen ist, bleibt der Fokus in ihm; Tastatur und assistive Technologien erreichen die Seite dahinter nicht (WCAG 2.4.3, 1.3.1).
- **[verbindlich]** Schließen geht per Schließen-Knopf (WCAG 2.1.1, 2.1.2) und per Escape-Taste, weil Tastaturnutzer das bei einem Fenster über der Seite erwarten. Mit Maus oder Finger löst es erst beim Loslassen aus (WCAG 2.5.2).
- **[verbindlich]** Ein Klick/Tap neben den Dialog schließt ihn, weil Nutzer das erwarten (wie in der [Lightbox](lightbox.md)). Er zählt nur, wenn er neben dem Dialog beginnt und endet, damit z.B. das Markieren von Text ihn nicht schließt.
- **[verbindlich]** Falls der Dialog Eingaben enthält: Ein Klick/Tap daneben schließt ihn nicht, weil Eingaben sonst versehentlich verloren gehen. Schließen-Knopf und Escape schließen ihn weiterhin.
- **[verbindlich]** Ist im Dialog selbst etwas aufgeklappt (z.B. eine [Auswahlliste](select.md)), schließt Escape zuerst dieses und erst beim nächsten Mal den Dialog, weil sonst beides auf einmal zugeht.
- **[verbindlich]** Nach dem Schließen steht der Fokus wieder auf dem Knopf, der den Dialog geöffnet hat. Hat er sich von selbst geöffnet, steht der Fokus dort, wo er vorher war (WCAG 2.4.3).
- **[verbindlich]** Der Dialog schließt sich nicht von selbst nach einer Zeit, weil nicht jeder gleich schnell liest (WCAG 2.2.1).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Der Dialog ist für assistive Technologien als Dialog erkennbar, der den Rest der Seite sperrt; seine Überschrift ist sein Name (WCAG 1.3.1, 4.1.2).
- **[verbindlich]** Der Schließen-Knopf hat einen zugänglichen Namen (z.B. „Schließen"), auch wenn er nur aus einem Symbol besteht (WCAG 4.1.2). Sichtbarer Text ist unverändert darin enthalten (WCAG 2.5.3).
- **[verbindlich]** Bedienelemente messen mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8).
- **[offen]** AAA: Bedienelemente mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontraste gegen die Fläche des Dialogs: Text mindestens 4,5:1, großer Text (siehe Typografie-Rollen) mindestens 3:1 (WCAG 1.4.3); das Schließen-Symbol mindestens 3:1 (WCAG 1.4.11).
- **[offen]** AAA: Text mindestens 7:1, großer Text mindestens 4,5:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar, hat mindestens 3:1 Kontrast gegen die angrenzenden Farben und ist nicht vollständig verdeckt, z.B. durch stehende Teile des Dialogs (WCAG 2.4.7, 1.4.11, 2.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Bedienelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleibt der Dialog vollständig lesbar und bedienbar, ohne seitliches Scrollen (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Dialog:** Überschrift, Inhalt, der Knopf, der ihn öffnet (oder: öffnet sich von selbst), optional Aktionen.

**Übersetzbare Texte:** „Schließen", Überschrift, Beschriftung der Aktionen.

**Typografie-Rollen:** Überschrift des Dialogs; Inhalt nach seinem eigenen Modul.

**Farbrollen** (aus `color/map` der Marke): Fläche des Dialogs, Abdeckung der Seite, Text, Schließen-Symbol, Fokus-Indikator.

**Abstands- und Größenrollen:** Breite des Dialogs, Abstand zum Bildschirmrand, Innenabstand, Abstand zwischen Überschrift, Inhalt und Aktionen.

**Icons:** Schließen — als Icon-Datei der Marke, gemeinsam mit [Lightbox](lightbox.md).
