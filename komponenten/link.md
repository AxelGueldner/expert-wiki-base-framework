---
type: Modulspezifikation
title: Link
description: Bedienelement in Link-Optik (Text mit optionalem Icon, ohne Fläche), das eine Aktion auslöst oder zu einem Ziel führt — auch „LinkButton" genannt; markenneutrale BaseFramework-Baseline, Bestandteil jedes Projekts.
tags: [komponente, link, linkbutton, interaktion, baseframework]
timestamp: 2026-12-14T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/link.md` bzw. `design-wiki/komponenten/link.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung zum [Button](button.md):** Gleiche Funktion, andere Optik — der Link hat keine Fläche und keinen Rahmen. Ein Link mitten im Fließtext ist nicht Teil dieser Baseline: Er gehört zum [Textblock](textblock.md), seine Kennzeichnung regeln die [Typografie-Rollen](../standards/typografie.md). Die klickbare Fläche, in der ein `Fake`-Link sitzt (z.B. ein Teaser), gehört zum umgebenden Modul.

## Aufbau / Funktion

**[verbindlich]** Ein Link besteht aus einem **Text**, der die Aktion oder das Ziel benennt — ohne Fläche und ohne Rahmen. Der Text ist Pflicht — einen Link ohne sichtbaren Text gibt es in dieser Baseline nicht. Ausnahme: Ein anderes Modul sieht ausdrücklich einen Link nur aus einem Symbol oder Bild vor (z.B. Logo im [Kopfbereich](kopfbereich.md), Social-Media-Links im [Kontakt](kontakt.md)); dann ist ein zugänglicher Name Pflicht, der das Ziel nennt (WCAG 1.1.1, 2.4.4).

**[optional]** Zusätzlich ein **Icon**, entweder vor oder hinter dem Text.

Es gibt drei Varianten, die sich im Verhalten unterscheiden, nicht in der Optik:
- **[optional]** **`Button`** löst eine Aktion auf der Seite aus (z.B. Öffnen, Filter zurücksetzen).
- **[verbindlich]** **`Link`** führt zu einem Ziel (andere Seite, Abschnitt, Datei).
- **[optional]** **`Fake`** ist nur die Optik eines Links innerhalb einer größeren klickbaren Fläche (z.B. „Mehr erfahren" in einem Teaser) und kein eigenes Bedienelement.

**[verbindlich]** Die Variante richtet sich nach der Funktion: Aktion → `Button`, Ziel → `Link` (ohne `Button`-Variante löst der [Button](button.md) die Aktion aus).

**[offen]** Woran der Link als bedienbar erkennbar ist (z.B. Icon, Farbe zusammen mit Schriftstärke, Unterstreichung) — Empfehlung: Unterstreichung oder Icon, weil Farbe allein für viele nicht erkennbar ist.

Zweck: Weniger hervorgehobene Handlungsaufforderung oder Navigation als der [Button](button.md), z.B. als zweite Aktion neben einem Button oder als „Alle anzeigen" unter einer Liste.

### Link-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Type` | VARIANT | `[verbindlich]` | `Link` — führt zu einem Ziel. |
| `Type` = `Button` | VARIANT-Wert | `[optional]` | Löst eine Aktion aus. |
| `Type` = `Fake` | VARIANT-Wert | `[optional]` | Nur Optik in einer klickbaren Fläche, kein eigenes Bedienelement. |
| `Interaction` | VARIANT | `[verbindlich]` | `Default` / `Focus` — `Fake` nur `Default` (nicht einzeln fokussierbar). |
| `Text` | TEXT | `[verbindlich]` | Sichtbarer Text, benennt Aktion oder Ziel. |
| `Icon` | VARIANT | `[optional]` | `None` / `Start` / `End` — kein Icon, Icon vor dem Text oder Icon hinter dem Text; nie an beiden Stellen. |

## Interaktionsmodell

- **[verbindlich]** Falls `Button` eingesetzt wird: Klick/Tap, Enter oder Leertaste löst die Aktion aus (WCAG 2.1.1).
- **[verbindlich]** `Link`: Klick/Tap oder Enter führt zum Ziel (WCAG 2.1.1).
- **[offen]** Neues Fenster oder fremde Seite — Empfehlung: Das wird vorher angekündigt, sichtbar (z.B. mit einem Symbol) und für Screenreader, weil der Wechsel sonst überrascht.
- **[verbindlich]** Mit Maus oder Finger löst die Aktion erst beim Loslassen aus; wer vor dem Loslassen von der Fläche wegzieht, bricht ab (WCAG 2.5.2).
- **[verbindlich]** `Button` und `Link` sind einzeln in der Tab-Reihenfolge, in logischer Reihenfolge (WCAG 2.4.3).
- **[verbindlich]** Falls `Fake` eingesetzt wird: Er hat kein eigenes Verhalten und ist nicht einzeln fokussierbar; Klick/Tap wirkt wie ein Klick auf die umgebende Fläche.
- **[verbindlich]** Der Fokus allein löst nichts aus (WCAG 3.2.1).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Für assistive Technologien ist erkennbar, ob es sich um einen `Button` oder einen `Link` handelt — passend zur Funktion, nicht zur Optik (WCAG 4.1.2).
- **[verbindlich]** Der zugängliche Name enthält den sichtbaren Text unverändert (WCAG 2.5.3). Zusätzlicher Kontext ist zulässig, wenn mehrere gleich beschriftete Links Verschiedenes tun (z.B. „Mehr erfahren" in mehreren Teasern) (WCAG 2.4.4).
- **[verbindlich]** Ein Icon neben dem Text ist für assistive Technologien ausgeblendet, damit der Name nicht doppelt vorgelesen wird (WCAG 1.1.1).
- **[verbindlich]** Falls `Fake` eingesetzt wird: Er ist für assistive Technologien kein eigenes Bedienelement. Die umgebende klickbare Fläche hat einen zugänglichen Namen, der ihr Ziel benennt (WCAG 2.4.4, 4.1.2).
- **[verbindlich]** Die bedienbare Fläche misst mindestens **24 × 24 CSS-Pixel** (WCAG 2.5.8); der sichtbare Text darf kleiner sein.
- **[offen]** AAA: bedienbare Fläche mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontrast: Text mindestens 4,5:1 gegen den Hintergrund (WCAG 1.4.3).
- **[verbindlich]** Falls ein Icon den Link als bedienbar erkennbar macht: Es hat mindestens 3:1 Kontrast gegen den Hintergrund (WCAG 1.4.11).
- **[offen]** AAA: Text mindestens 7:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7).
- **[verbindlich]** Der Fokus-Indikator hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt den Link und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Erhält der Link den Fokus, ist er nicht vollständig von anderen Inhalten verdeckt (z.B. fixierter Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[verbindlich]** Bei 200 % Textvergrößerung und 320 CSS-Pixel Breite bleibt der Text vollständig lesbar und umbricht, statt abgeschnitten zu werden (WCAG 1.4.4, 1.4.10).
- **[verbindlich]** Bei vergrößerten Text-Abständen (Zeilen-, Absatz-, Buchstaben- und Wortabstand) bleibt alles vollständig lesbar (WCAG 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Link:** Text, `Type`, Ziel (nur `Link`), optional Icon, optional zusätzlicher Kontext für den zugänglichen Namen.

**Farbrollen** (aus `color/map` der Marke): Text und Icon; Fokus-Indikator.

**Übersetzbare Texte:** Hinweis „öffnet in neuem Fenster" bzw. „externe Seite", zusätzlicher Kontext für den zugänglichen Namen (z.B. „Mehr erfahren: …").

**Typografie-Rollen:** Text des Links.

**Abstands- und Größenrollen:** Abstand Icon–Text, Innenabstand der bedienbaren Fläche (für die Mindestgröße).

**Icon:** als Icon-Datei der Marke. Icon-Rollen gemeinsam mit dem [Button](button.md) bevorzugen.
