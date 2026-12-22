---
type: Modulspezifikation
title: Button
description: Bedienelement, das eine Aktion auslöst oder zu einem Ziel führt, in einheitlicher Button-Optik — markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, button, cta, link, interaktion, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/button.md` bzw. `design-wiki/komponenten/button.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Ein Link im Fließtext (unterstrichener Text ohne Button-Optik) ist nicht Teil dieser Baseline. Die klickbare Fläche, in der ein `Fake`-Button sitzt (z.B. ein Teaser), gehört zum umgebenden Modul.

## Aufbau / Funktion

**[verbindlich]** Ein Button besteht aus einer **Fläche bzw. einem Rahmen** und einem **Text**, der die Aktion oder das Ziel benennt. Der Text ist Pflicht — einen Button ohne sichtbaren Text gibt es in dieser Baseline nicht. Ausnahme: Ein anderes Modul sieht ausdrücklich ein Bedienelement nur aus einem Symbol vor (z.B. Vor/Zurück im [Slider](slider.md), Menü-Knopf im [Kopfbereich](kopfbereich.md)); dann ist ein zugänglicher Name Pflicht, der Aktion oder Ziel nennt (WCAG 1.1.1, 4.1.2).

**[optional]** Zusätzlich ein **Icon**, entweder vor oder hinter dem Text.

Es gibt drei Varianten, die sich im Verhalten unterscheiden, nicht in der Optik:
- **[verbindlich]** **`Button`** löst eine Aktion auf der Seite aus (z.B. Absenden, Öffnen, Filtern).
- **[optional]** **`Link`** führt zu einem Ziel (andere Seite, Abschnitt, Datei).
- **[optional]** **`Fake`** ist nur die Optik eines Buttons innerhalb einer größeren klickbaren Fläche (z.B. „Mehr erfahren" in einem Teaser) und kein eigenes Bedienelement.

**[verbindlich]** Die Variante richtet sich nach der Funktion: Aktion → `Button`, Ziel → `Link` (ohne `Link`-Variante führt der [Link](link.md) zum Ziel). Jeder Stil ist mit jeder Variante kombinierbar.

Zweck: Hervorgehobene Handlungsaufforderung (Call to Action) oder Navigation, die sich optisch vom Fließtext abhebt.

### Button-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Type` | VARIANT | `[verbindlich]` | `Button` — löst eine Aktion aus. |
| `Type` = `Link` | VARIANT-Wert | `[optional]` | Führt zu einem Ziel. |
| `Type` = `Fake` | VARIANT-Wert | `[optional]` | Nur Optik in einer klickbaren Fläche, kein eigenes Bedienelement. |
| `Style` | VARIANT | `[offen]` | Stilstufen der Marke (z.B. gefüllt, nur Rahmen) — Anzahl und Namen legt das Projekt fest; Empfehlung: höchstens drei Stufen, weil sich mehr Stufen kaum unterscheiden lassen. |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` — jeder Wert in Kombination mit jedem `Style` darstellbar; `Fake` nur `Default` (nicht einzeln fokussierbar). |
| `Disabled` | BOOLEAN | `[verbindlich]` | Nicht bedienbar, aber sichtbar. Vor dem Einsatz Hinweis unter Barrierefreiheit beachten. |
| `Text` | TEXT | `[verbindlich]` | Sichtbarer Text, benennt Aktion oder Ziel. |
| `Icon` | VARIANT | `[optional]` | `None` / `Start` / `End` — kein Icon, Icon vor dem Text oder Icon hinter dem Text; nie an beiden Stellen. |

## Interaktionsmodell

- **[offen]** Hover-Darstellung (Maus darüber) — Empfehlung: wie `Focus`, weil alle drei Beispielprojekte Hover und Fokus gleich zeigen und so kein zusätzlicher Zustand gestaltet werden muss.
- **[verbindlich]** `Button`: Klick/Tap, Enter oder Leertaste löst die Aktion aus (WCAG 2.1.1).
- **[verbindlich]** Falls der Button eine kostenpflichtige Bestellung auslöst: Seine Beschriftung sagt eindeutig, dass damit eine Zahlungspflicht entsteht (z.B. „zahlungspflichtig bestellen") — nicht nur „Weiter" oder „Absenden" (EU-Verbraucherrechte-Richtlinie 2011/83/EU, Art. 8 Abs. 2).
- **[verbindlich]** Mit Maus oder Finger löst die Aktion erst beim Loslassen aus; wer vor dem Loslassen von der Fläche wegzieht, bricht ab (WCAG 2.5.2).
- **[verbindlich]** Falls `Link` eingesetzt wird: Klick/Tap oder Enter führt zum Ziel (WCAG 2.1.1).
- **[offen]** Falls `Link` eingesetzt wird: Neues Fenster oder fremde Seite — Empfehlung wie beim [Link](link.md): vorher ankündigen, sichtbar und für Screenreader.
- **[verbindlich]** `Button` und `Link` sind einzeln in der Tab-Reihenfolge, in logischer Reihenfolge (WCAG 2.4.3).
- **[verbindlich]** Falls `Fake` eingesetzt wird: Er hat kein eigenes Verhalten und ist nicht einzeln fokussierbar; Klick/Tap wirkt wie ein Klick auf die umgebende Fläche.
- **[verbindlich]** Der Fokus allein löst nichts aus (WCAG 3.2.1).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Für assistive Technologien ist erkennbar, ob es sich um einen `Button` oder einen `Link` handelt — passend zur Funktion, nicht zur Optik (WCAG 4.1.2).
- **[verbindlich]** Der zugängliche Name enthält den sichtbaren Text unverändert (WCAG 2.5.3). Zusätzlicher Kontext ist zulässig, wenn mehrere gleich beschriftete Buttons Verschiedenes tun (z.B. „Mehr erfahren" in mehreren Teasern) (WCAG 2.4.4).
- **[verbindlich]** Ein Icon neben dem Text ist für assistive Technologien ausgeblendet, damit der Name nicht doppelt vorgelesen wird (WCAG 1.1.1).
- **[verbindlich]** Falls `Fake` eingesetzt wird: Er ist für assistive Technologien kein eigenes Bedienelement. Die umgebende klickbare Fläche hat einen zugänglichen Namen, der ihr Ziel benennt (WCAG 2.4.4, 4.1.2).
- **[verbindlich]** Die bedienbare Fläche misst mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8).
- **[offen]** AAA: bedienbare Fläche mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontraste: Text mindestens 4,5:1 gegen die Fläche (WCAG 1.4.3); Fläche bzw. Rahmen mindestens 3:1 gegen den Hintergrund, falls nur sie den Button erkennbar machen (WCAG 1.4.11). Gilt in jedem `Style` und jedem Zustand außer `Disabled` (dort von WCAG ausgenommen, siehe unten).
- **[offen]** AAA: Text mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7).
- **[verbindlich]** Der Fokus-Indikator hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt den Button und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Erhält der Button den Fokus, ist er nicht vollständig von anderen Inhalten verdeckt (z.B. fixierter Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[verbindlich]** Bei 200 % Textvergrößerung und 320 CSS-Pixel Breite bleibt der Text vollständig lesbar und umbricht, statt abgeschnitten zu werden (WCAG 1.4.4, 1.4.10).
- **[verbindlich]** Bei vergrößerten Text-Abständen (Zeilen-, Absatz-, Buchstaben- und Wortabstand) bleibt alles vollständig lesbar (WCAG 1.4.12).
- **[offen]** Falls `Disabled` eingesetzt wird: Umgang mit dem deaktivierten Zustand — Empfehlung: den Grund als Text in der Nähe nennen oder das Element weglassen, weil deaktivierte Elemente von der Kontrastpflicht ausgenommen und für viele schwer erkennbar sind.

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Button:** Text, `Type`, Ziel (nur `Link`), optional Icon, optional zusätzlicher Kontext für den zugänglichen Namen.

**Farbrollen** (aus `color/map` der Marke) je `Style`: Fläche, Rahmen, Text und Icon; Fokus-Indikator; Disabled.

**Übersetzbare Texte:** Hinweis „öffnet in neuem Fenster" bzw. „externe Seite" (nur `Link`), zusätzlicher Kontext für den zugänglichen Namen (z.B. „Mehr erfahren: …").

**Typografie-Rollen:** Text des Buttons.

**Abstands- und Größenrollen:** Innenabstand, Abstand Icon–Text, Eckenradius, Rahmenstärke.

**Icon:** als Icon-Datei der Marke.
