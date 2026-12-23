---
type: Modulspezifikation
title: Zitat
description: Hervorgehobene Aussage einer Person oder aus einer Quelle, optional mit Name, Funktion und Bild. Markenneutrale BaseFramework-Baseline.
tags: [komponente, zitat, quote, testimonial, text, barrierefreiheit, baseframework]
timestamp: 2026-12-23T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/zitat.md` bzw. `design-wiki/komponenten/zitat.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Modul beschreibt **ein** hervorgehobenes Zitat. Ein kurzes Zitat mitten im Satz gehört zum [Textblock](textblock.md). Mehrere Zitate zum Blättern zeigt der [Slider](slider.md). Das Bild folgt dem [Bild](bild.md), ein Link zur Quelle dem [Link](link.md). Soll man die Person erreichen können, ist der [Kontakt](kontakt.md) das passende Modul. Bewertungen mit Sternen oder Punkten sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Ein Zitat besteht aus dem **zitierten Text**. Er ist auch sichtbar als Zitat erkennbar, weil Besucher ihn sonst für eine Aussage der Website halten.

**[offen]** Kennzeichnung des Zitats (z.B. Anführungszeichen, Linie, Einzug, größere Schrift) — Empfehlung: Anführungszeichen, weil jeder sie als Zeichen für ein Zitat kennt.

**[offen]** Quelle (Name der Person oder des Werks) — Empfehlung: immer nennen, weil Besucher eine Aussage ohne Quelle nicht einordnen können.

**[optional]** Zusätzlich:
- eine **Angabe zur Quelle** (z.B. Funktion, Ort, Jahr),
- ein **Bild** der Person (nach [Bild](bild.md)),
- ein **Link** zur Quelle.

**[verbindlich]** Falls aus einem geschützten Werk zitiert wird (z.B. Buch, Artikel, Lied): Die Quelle samt Name des Urhebers ist genannt, außer das ist nicht möglich (EU-Richtlinie 2001/29/EG, Art. 5 Abs. 3 lit. d). Ob der Fall vorliegt, entscheidet das Projekt (Recht).

**[verbindlich]** Falls das Zitat eine erkennbare Person zeigt oder nennt: Für die Veröffentlichung gibt es eine Rechtsgrundlage (DSGVO Art. 6 Abs. 1). Welche das ist, entscheidet das Projekt; Name und Bild lassen sich einzeln entfernen.

**[verbindlich]** Falls das Zitat die Bewertung eines Kunden ist: Sie ist echt, und die Website sagt, ob und wie das geprüft wird (EU-Richtlinie 2005/29/EG, Art. 7 Abs. 6 und Anhang I Nr. 23b und 23c). Ob der Fall vorliegt, entscheidet das Projekt (Recht).

**[verbindlich]** Falls ein Bild eingesetzt wird: Es behält seine **KI-Kennzeichnung** nach [Bild](bild.md), falls es eine braucht; sie lässt sich im Zitat nicht abschalten (EU AI Act, Art. 50). Die **Urheberangabe** erscheint, wenn das Bild eine hat und das Zitat sie zeigt.

**[offen]** Urheberangabe im Modul anzeigen — Empfehlung: anzeigen, weil Bildlizenzen oft die Nennung verlangen; die Entscheidung gilt für das ganze Modul (siehe [Bild](bild.md)).

**[verbindlich]** Fehlt eine Angabe, entfällt sie, statt eine leere Zeile oder einen leeren Platz für das Bild zu zeigen.

**[offen]** Anordnung — Bild oben oder Bild neben dem Text. Empfehlung: nach der Breite des Platzes, nicht nach der Bildschirmbreite (schmal: Bild oben; breit: Bild daneben), weil dasselbe Zitat in einer Spalte und allein unterschiedlich viel Platz hat.

Zweck: eine Aussage hervorheben und zeigen, von wem sie stammt.

### Zitat-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Layout` | VARIANT | `[offen]` | Bild oben / Bild daneben — welche Werte es gibt, legt das Projekt fest; Empfehlung siehe Aufbau. |
| `Quote text` | TEXT | `[verbindlich]` | Zitierter Text. |
| `Source` | BOOLEAN | `[offen]` | Quelle anzeigen — Empfehlung: an (siehe Aufbau). |
| `Source text` | TEXT | `[offen]` | Name der Person oder des Werks. |
| `Info` | BOOLEAN | `[optional]` | Angabe zur Quelle anzeigen; nur zusammen mit `Source`. |
| `Info text` | TEXT | `[optional]` | Inhalt der Angabe (z.B. Funktion). |
| `Image` | BOOLEAN | `[optional]` | Bild anzeigen (Instanz des Moduls Bild). |
| `Link` | BOOLEAN | `[optional]` | Link zur Quelle anzeigen. |

Der Text des Links ist keine eigene Property: Die Link-Instanz im Zitat ist freigegeben, der Designer ändert den Text direkt dort. Dasselbe gilt für Urheberangabe (`Copyright`) und KI-Kennzeichnung (`AI label`) am Bild (siehe [Bild](bild.md)).

## Interaktionsmodell

- **[verbindlich]** Das Zitat selbst ist nicht klickbar. Bedienbar sind nur der Link zur Quelle sowie ©- und KI-Zeichen am Bild, falls vorhanden.
- **[verbindlich]** Der zitierte Text wird nicht gekürzt oder hinter einem Knopf versteckt, weil ein gekürztes Zitat seinen Sinn ändern kann. Das Modul hat keine feste Höhe und wächst mit dem Text (WCAG 1.4.12).

### Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA verbindlich, AAA `[offen]`). Hier steht nur, was für dieses Modul zusätzlich oder konkret gilt.

- **[verbindlich]** Der zitierte Text ist für assistive Technologien als Zitat erkennbar, und die Quelle ist ihm zugeordnet, ohne selbst Teil des Zitats zu sein (WCAG 1.3.1).
- **[verbindlich]** Der zitierte Text ist keine Überschrift, auch wenn er so groß aussieht, weil er sonst in der Gliederung der Seite auftaucht (WCAG 1.3.1).
- **[verbindlich]** Falls ein Anführungszeichen als Symbol gezeigt wird: Es ist reine Gestaltung und wird nicht vorgelesen (WCAG 1.1.1).
- **[verbindlich]** Falls ein Bild eingesetzt wird: Sein Alternativtext wiederholt den Namen nicht, weil er direkt daneben steht; sonst gilt [Bild](bild.md).
- **[verbindlich]** Die Reihenfolge beim Vorlesen entspricht der sichtbaren Reihenfolge (WCAG 1.3.2).
- **[verbindlich]** Falls ein Link zur Quelle eingesetzt wird: Sein Name nennt das Ziel, nicht nur „Quelle" (WCAG 2.4.4).
- **[verbindlich]** Kontraste: alle Texte mindestens 4,5:1 gegen ihre Fläche, großer Text (siehe Standard) mindestens 3:1 (WCAG 1.4.3).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Zitat:** zitierter Text; optional Quelle, Angabe zur Quelle, Bild mit den Angaben nach [Bild](bild.md), Text und Ziel des Links, Sprache des Zitats, falls sie von der Seite abweicht.

**Übersetzbare Texte:** keine eigenen festen Texte — Zitat, Quelle und Link sind Inhalte; Anführungszeichen in der Schreibweise der jeweiligen Sprache.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): entweder die allgemeinen Rollen (Zitat `copy/lg` oder `copy/default`, Quelle `copy/default`, Angabe zur Quelle `copy/sm`) oder eigene Rollen der Modul-Familie `quote/…`, wenn das Zitat anders aussehen soll als der Fließtext.

**Farbrollen** (aus `color/map` der Marke): Text des Zitats, Quelle, Angabe zur Quelle, Kennzeichnung (z.B. Anführungszeichen, Linie), Fokus-Indikator, optional Fläche.

**Abstands- und Größenrollen:** Abstand zwischen Zitat und Quelle, Abstand Bild–Text, Größe des Bilds, maximale Breite des Texts, optional Innenabstand der Fläche.

**Icon:** Anführungszeichen, falls als Symbol gezeigt — als Icon-Datei der Marke.
