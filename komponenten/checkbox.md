---
type: Modulspezifikation
title: Checkbox
description: Formularelement zum unabhängigen An- und Abwählen einzelner Optionen, einzeln oder als Gruppe — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, checkbox, formular, interaktion, baseframework]
timestamp: 2026-12-09T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/checkbox.md` bzw. `design-wiki/komponenten/checkbox.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung zum [Radiobutton](radiobutton.md):** Checkboxen sind voneinander **unabhängig** — beliebig viele (auch keine) dürfen gewählt sein. Muss aus mehreren Optionen genau eine gewählt werden, ist der Radiobutton das richtige Modul. Für eine sofort wirkende An/Aus-Einstellung ohne Absenden ist ein Schalter (Switch) passender — nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Eine Checkbox besteht aus einem **Steuerelement** (eckiges Kästchen mit Zustandszeichen, z.B. Haken) und einem **Label** (sichtbarer Text, der die Option benennt). Das Label ist Pflicht — eine Checkbox ohne sichtbares Label gibt es in dieser Baseline nicht.

**[optional]** Zusätzlich je Checkbox: ein **Hilfetext** unter dem Label (Erläuterung, z.B. Link zu Bedingungen).

**[verbindlich]** Mehrere zusammengehörige Checkboxen bilden eine **Gruppe** mit einer sichtbaren **Gruppenbezeichnung** (Frage oder Überschrift der Auswahl). Eine einzelne, für sich stehende Checkbox (z.B. Einwilligung) braucht keine Gruppe.

**[optional]** Einzel-Checkbox und Gruppe können als **Pflicht** markiert sein und zeigen dann im Fehlerfall einen **Fehlerzustand** mit Fehlermeldung als Text. Nicht jede Checkbox ist Pflicht — eine Filter-Checkbox etwa hat keinen Fehlerfall.

Zweck: Auswahl einer oder mehrerer Optionen aus einer überschaubaren Liste, oder Bestätigung einer einzelnen Aussage (Ja/Nein).

### Checkbox-Property (pro Checkbox)

| Property                  | Typ          | Status          | Beschreibung                                                                                                                             |
| ------------------------- | ------------ | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `State`                   | VARIANT      | `[verbindlich]` | `Unchecked` / `Checked`                                                                                                                  |
| `State` = `Indeterminate` | VARIANT-Wert | `[optional]`    | Gemischter Zustand — nur für eine übergeordnete Checkbox, deren untergeordnete Checkboxen teils gewählt sind (siehe Interaktionsmodell). |
| `Interaction`             | VARIANT      | `[verbindlich]` | `Default` / `Focus` — jeder Wert in Kombination mit jedem `State` darstellbar.                                                           |
| `Interaction` = `Hover`   | VARIANT-Wert | `[optional]`    | Eigener Hover-Zustand (entfällt auf Touch-Geräten).                                                                                      |
| `Interaction` = `Pressed` | VARIANT-Wert | `[optional]`    | Eigener Gedrückt-Zustand.                                                                                                                |
| `Disabled`                | BOOLEAN      | `[optional]`    | Nicht bedienbar, aber sichtbar. Vor dem Einsatz Hinweis unter Barrierefreiheit beachten.                                                 |
| `Invalid`                 | BOOLEAN      | `[optional]`    | Fehlerzustand nach Validierung (z.B. Pflicht-Checkbox nicht gewählt).                                                                    |
| `Required`                | BOOLEAN      | `[optional]`    | Pflicht-Checkbox (z.B. Einwilligung), muss gewählt sein. Pflicht sichtbar, nicht nur farblich gekennzeichnet (siehe Barrierefreiheit).   |
| `Label`                   | TEXT         | `[verbindlich]` | Sichtbarer Optionstext, ein- oder mehrzeilig.                                                                                            |
| `Help text`               | TEXT         | `[optional]`    | Hilfetext unter dem Label.                                                                                                               |

### Gruppen-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Legend` | TEXT | `[verbindlich]` | Gruppenbezeichnung. |
| `Required` | BOOLEAN | `[optional]` | Mindestens eine Auswahl erforderlich. Kennzeichnung der Pflicht ist sichtbar und nicht nur farblich (siehe Barrierefreiheit). |
| `Orientation` | VARIANT | `[optional]` | `Vertical` (Default) / `Horizontal`. Horizontal nur bei wenigen, kurzen Labels — auf kleinen Viewports bricht die Gruppe auf `Vertical` um. |
| `Invalid` | BOOLEAN | `[optional]` | Fehlerzustand der ganzen Gruppe, Fehlermeldung am Gruppenende bzw. unter der Gruppenbezeichnung. |

## Interaktionsmodell

- **[verbindlich]** Klick/Tap auf das Kästchen **oder auf das Label** togglet den `State` zwischen `Unchecked` und `Checked`.
- **[verbindlich]** Enthält das Label einen Link, öffnet ein Klick auf den Link nur den Link und schaltet die Checkbox **nicht** um.
- **[verbindlich]** Per Tastatur: Jede Checkbox ist einzeln in der Tab-Reihenfolge; die Leertaste togglet den `State`.
- **[verbindlich]** Checkboxen einer Gruppe sind vollständig unabhängig — das Wählen einer Option ändert keine andere (Ausnahme: übergeordnete Checkbox, siehe unten).
- **[verbindlich]** Das Umschalten löst **keinen Kontextwechsel** aus (kein Absenden, kein Seitenwechsel, kein Fokussprung). Sofortige Folgen sind nur zulässig, wenn sie im selben Bereich sichtbar sind (z.B. Filter aktualisiert eine Liste) und vorher erkennbar angekündigt werden.
- **[verbindlich]** Der Zustandswechsel ist sofort sichtbar; das Zustandszeichen wechselt synchron zum `State`.
- **[optional]** Übergeordnete Checkbox („Alle auswählen"): wählt bzw. leert alle untergeordneten Checkboxen. Sind diese teils gewählt, zeigt sie `Indeterminate`. Ein Klick auf eine `Indeterminate`-Checkbox setzt sie auf `Checked` (und alle untergeordneten mit). `Indeterminate` entsteht nur aus dem Zustand der untergeordneten Checkboxen, nie durch direkte Nutzeraktion.
- **[verbindlich]** Falls Pflicht und Fehlerzustand eingesetzt werden: Ist die Ursache eines Fehlers behoben (Pflicht-Checkbox gewählt bzw. in der Pflichtgruppe mindestens eine Option gewählt), verschwinden Fehlerzustand und Fehlermeldung.
- **[offen]** Vorbelegung beim Laden (gewählt/nicht gewählt) — Anwendungsfall-Entscheid. *Hinweis:* Einwilligungen (Datenschutz, Newsletter) dürfen aus rechtlichen Gründen in der Regel nicht vorbelegt sein.
- **[optional]** Der Zustandswechsel ist animiert.
- **[verbindlich]** Falls animiert: Die Animation entfällt bei der Systemeinstellung „Bewegung reduzieren".

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt — natives Formularelement oder selbstgebautes Widget — entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Das Label ist programmatisch mit der Checkbox verknüpft und bildet ihren zugänglichen Namen; der sichtbare Labeltext ist darin enthalten (WCAG 2.5.3).
- **[verbindlich]** Der Zustand (`Unchecked` / `Checked` / ggf. `Indeterminate`) ist für assistive Technologien erkennbar und bleibt synchron zum sichtbaren `State`.
- **[verbindlich]** Falls eingesetzt, ist der Fehlerzustand (`Invalid`) für assistive Technologien erkennbar und bleibt synchron zum sichtbaren Fehlerzustand (WCAG 3.3.1).
- **[verbindlich]** Falls eingesetzt: Erscheint eine Fehlermeldung, wird sie assistiven Technologien mitgeteilt, ohne dass der Fokus dafür verschoben wird (WCAG 4.1.3).
- **[verbindlich]** Die Gruppenbezeichnung ist programmatisch mit der Gruppe verknüpft (WCAG 1.3.1).
- **[verbindlich]** Falls eingesetzt, sind Hilfetext und Fehlermeldung programmatisch mit der Checkbox bzw. Gruppe verknüpft und werden beim Fokus vorgelesen.
- **[verbindlich]** Falls eingesetzt, werden Fehler und Pflicht **in Text** benannt, nie nur über Farbe (WCAG 1.4.1, 3.3.1, 3.3.2). Die Fehlermeldung sagt, was zu tun ist (WCAG 3.3.3).
- **[verbindlich]** Die bedienbare Fläche (Kästchen und Label zusammen) misst mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8); das sichtbare Kästchen darf kleiner sein.
- **[offen]** AAA: bedienbare Fläche mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontraste: Kästchenrahmen und Zustandszeichen mindestens 3:1 gegen die angrenzende Fläche (WCAG 1.4.11); Label, Hilfetext und Fehlermeldung mindestens 4,5:1 (WCAG 1.4.3). Der gewählte Zustand ist nicht allein an einer Farbänderung erkennbar, sondern an der Form des Zustandszeichens.
- **[offen]** AAA: Label, Hilfetext und Fehlermeldung mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Steuerelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Bei 200 % Textvergrößerung und 320 CSS-Pixel Breite bleibt das Label vollständig lesbar und umbricht neben dem Kästchen, statt abgeschnitten zu werden (WCAG 1.4.4, 1.4.10).
- **[offen]** Falls `Disabled` eingesetzt wird: Ob deaktivierte Optionen ausgeblendet oder erklärt werden (warum nicht wählbar), entscheidet das Projekt. Hintergrund: Deaktivierte Elemente sind von der Kontrastanforderung ausgenommen und für viele Nutzer schwer erkennbar.

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt (siehe Hinweis unten).

**Pro Checkbox:**
- Label (Kurztext, darf umbrechen; darf einen Link enthalten, z.B. zu Bedingungen)
- Optional: Hilfetext
- Optional: Fehlermeldung(en) je Prüfregel (nur bei Pflicht bzw. Prüfregel)
- Wert, der beim Absenden übermittelt wird (nicht sichtbar)

**Pro Gruppe:**
- Gruppenbezeichnung
- Liste der Optionen
- Optional: Fehlermeldung(en) je Prüfregel (nur bei Pflicht bzw. Prüfregel)

**Farbrollen** (aus `color/map` der Marke zu konkretisieren):
- Fläche Kästchen `Unchecked` / Fläche Kästchen `Checked` (falls abweichend)
- Rahmen Kästchen `Unchecked` / `Checked`
- Zustandszeichen (Haken, Strich bei `Indeterminate`)
- Textfarbe Label, Hilfetext, Gruppenbezeichnung
- Hover-Darstellung (falls eingesetzt; Rahmen und/oder Fläche)
- Fokus-Indikator
- Fehlerzustand (falls eingesetzt): Rahmen und Fehlertext — Zustandsfarbe nach Token-Namensstandard §2.1 („Funktions- und Zustandsfarben", `color/map/state/…`)
- Disabled (falls eingesetzt): Fläche, Rahmen, Text

**Typografie-Rollen:**
- Label (Fließtext-Rolle der Marke)
- Hilfetext und Fehlermeldung (kleinere Fließtext-Rolle)
- Gruppenbezeichnung (Rolle hängt von der Einbettung im Formular ab — keine pauschale Vorgabe)

**Abstands- und Größenrollen:**
- Größe des Kästchens (`width`)
- Abstand Kästchen–Label
- Abstand Label–Hilfetext
- Abstand zwischen Checkboxen einer Gruppe
- Abstand Gruppenbezeichnung–erste Option
- Rahmenstärke Kästchen

**Icon:**
- Zustandszeichen für `Checked` und ggf. `Indeterminate` — Form markenspezifisch, als Icon-Datei der Marke.

> **Hinweis zu neu entstehenden Tokens:** Abstands- und Größenwerte für ein Modul wie dieses existieren oft noch nicht als vorab getroffene Markenentscheidung — sie entstehen erst durch den konkreten Bau. Beim projektspezifischen Override gilt: zuerst prüfen, ob ein bestehender `size/base`-Primitivwert der Marke passt (Wiederverwendung vor Neuerfindung); nur wenn keiner passt, einen neuen Wert konsistent zur bestehenden Skala vorschlagen, in Figma als Entwurf kennzeichnen (z.B. Description-Feld der Variable: „Entwurf — Review ausstehend") und im markenspezifischen Override sowie im `log.md` der Marke dokumentieren, statt ihn im BaseFramework-Eintrag selbst festzuschreiben. Checkbox und [Radiobutton](radiobutton.md) teilen sich in der Regel Label-, Hilfetext-, Fehler- und Abstandsrollen — gemeinsame Tokens bevorzugen.
