---
type: Modulspezifikation
title: Fußbereich
description: Bereich am Ende jeder Seite mit Links zu Impressum und Datenschutz, optional Kontakt, Social Media, Newsletter, Logos und Copyright. Markenneutrale BaseFramework-Baseline.
tags: [komponente, fussbereich, footer, impressum, datenschutz, navigation, barrierefreiheit, baseframework]
timestamp: 2026-12-16T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/fussbereich.md` bzw. `design-wiki/komponenten/fussbereich.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Der Fußbereich ordnet Inhalte an, die ihren eigenen Modulen folgen: [Kontakt](kontakt.md), [Link](link.md), [Bild](bild.md), [Eingabefeld](eingabefeld.md), [Button](button.md). Die Inhalte der verlinkten Seiten (z.B. Impressum), der Einwilligungsdialog und die Widerrufsfunktion für online geschlossene Verträge (EU-Richtlinie 2011/83/EU, Art. 11a) sind nicht Teil dieser Baseline.

## Aufbau / Funktion

**[verbindlich]** Der Fußbereich steht **am Ende jeder Seite**, auch bei Vollbildseiten wie einer Karte, und enthält eine **Linkliste**.

**[verbindlich]** Die Linkliste enthält mindestens:
- das **Impressum**, weil die Angaben zum Anbieter leicht, unmittelbar und ständig verfügbar sein müssen (EU-Richtlinie 2000/31/EG, Art. 5),
- den **Datenschutz**, weil die Informationen dazu leicht zugänglich sein müssen (DSGVO Art. 12 und 13).

**[verbindlich]** Falls die Website eine Erklärung oder Informationen zur **Barrierefreiheit** braucht: Sie sind im Fußbereich verlinkt, weil er auf jeder Seite steht; das Recht schreibt den Ort nicht fest vor. Das betrifft öffentliche Stellen (EU-Richtlinie 2016/2102, Art. 7) und viele Dienstleistungen für Verbraucher, z.B. Online-Buchung oder Shop (EU-Richtlinie 2019/882, Art. 13). Ob der Fall vorliegt, entscheidet das Projekt (Recht).

**[verbindlich]** Falls die Website Einwilligungen einholt (z.B. für Cookies): Sie lassen sich so einfach widerrufen, wie sie erteilt wurden (DSGVO Art. 7 Abs. 3). Dafür gibt es auf jeder Seite einen Zugang — z.B. „Cookie-Einstellungen" in der Linkliste, falls er nicht schon woanders ständig sichtbar ist.

**[optional]** Zusätzlich:
- **weitere Links** (z.B. Presse, Karriere, AGB), auch in mehreren Gruppen,
- ein **Kontakt** (nach [Kontakt](kontakt.md), auch mit Adresse),
- Links zu **Social-Media-Profilen**,
- **Newsletter**: ein Link zur Anmeldung oder ein kurzes Formular,
- **Logos** (z.B. eigenes Logo, Partner, Förderer), mit oder ohne Link,
- **Copyright**-Zeile.

**[verbindlich]** Fehlt ein Teil, entfällt er samt Überschrift, statt eine leere Fläche zu zeigen.

**[offen]** Anordnung — Empfehlung: Auf breiten Bildschirmen stehen die Teile nebeneinander, auf schmalen untereinander und alle aufgeklappt, weil Impressum und Datenschutz so ohne Suchen zu finden sind. Kontakt weit vorn, Logos und Copyright zuletzt, weil alle drei Beispielprojekte es so machen und der Nutzen für Besucher so vor den Formalien steht.

**[offen]** Überschriften über den Teilen — Empfehlung: eine kurze Überschrift je Linkgruppe, sobald es mehrere gibt (z.B. „Service", „Rechtliches"), weil man eine lange Linkliste sonst ganz durchlesen muss.

**[verbindlich]** Die Reihenfolge, in der assistive Technologien den Fußbereich lesen, entspricht der sichtbaren Reihenfolge (WCAG 1.3.2).

Zweck: Pflichtangaben, Kontakt und Service sind von jeder Seite aus an derselben Stelle zu finden.

### Fußbereich-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `More links` | BOOLEAN | `[optional]` | Weitere Linkgruppe anzeigen (z.B. „Service"). |
| `Contact` | BOOLEAN | `[optional]` | Kontakt anzeigen (Instanz des Moduls Kontakt). |
| `Social` | BOOLEAN | `[optional]` | Social-Media-Links anzeigen. |
| `Newsletter` | BOOLEAN | `[optional]` | Newsletter anzeigen. |
| `Logos` | BOOLEAN | `[optional]` | Logos anzeigen. |
| `Copyright` | BOOLEAN | `[optional]` | Copyright-Zeile anzeigen. |
| `Copyright text` | TEXT | `[optional]` | Text der Copyright-Zeile. |

Die Linkgruppe mit Impressum und Datenschutz hat keine Property zum Ausblenden, weil sie Pflicht ist.

## Interaktionsmodell

- **[verbindlich]** Links verhalten sich nach [Link](link.md), Kontaktwege nach [Kontakt](kontakt.md). Abweichend vom Link dürfen Social-Media-Links und Logos nur aus einem Symbol bzw. Logo bestehen; der zugängliche Name ist dann Pflicht (siehe Barrierefreiheit).
- **[verbindlich]** Links und Teile, die sich auf mehreren Seiten wiederholen, stehen überall in derselben Reihenfolge (WCAG 3.2.3); das gilt auch für den Kontakt (WCAG 3.2.6). Einzelne Links dürfen auf einer Seite fehlen oder dazukommen.
- **[verbindlich]** Links und Symbole mit demselben Ziel sind auf allen Seiten einheitlich benannt (WCAG 3.2.4).
- **[verbindlich]** Falls der Newsletter ein Formular ist: Es folgt [Eingabefeld](eingabefeld.md) und [Button](button.md), und die Informationen zum Datenschutz sind direkt am Formular verlinkt (DSGVO Art. 13).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Der Fußbereich ist für assistive Technologien als Fußbereich der Seite erkennbar (WCAG 1.3.1), genau einmal pro Seite, und ist das Ziel des [Skiplinks](skiplinks.md) „Zum Fußbereich".
- **[verbindlich]** Links einer Gruppe sind als Liste erkennbar, sichtbare Überschriften als Überschriften (WCAG 1.3.1).
- **[verbindlich]** Falls Linkgruppen für assistive Technologien als Navigation erkennbar sind: Jede hat einen eigenen Namen (z.B. „Service", „Social Media"), weil sie sonst in der Übersicht des Screenreaders nicht zu unterscheiden sind.
- **[verbindlich]** Links, die nur aus einem Symbol oder Logo bestehen, haben einen zugänglichen Namen, der das Ziel nennt (z.B. „Instagram") (WCAG 1.1.1, 2.4.4). Logos ohne Link haben den Namen der Organisation als Alternativtext (WCAG 1.1.1).
- **[verbindlich]** Links in einem Fließtext sind nicht nur an der Farbe erkennbar (WCAG 1.4.1).
- **[verbindlich]** Links und Knöpfe messen mindestens **24 × 24 CSS-Pixel** oder haben entsprechend Abstand zueinander; ausgenommen sind Links im Fließtext (WCAG 2.5.8).
- **[offen]** AAA: Links und Knöpfe mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontraste gegen die Fläche des Fußbereichs: Text mindestens 4,5:1, großer Text (siehe Typografie-Rollen) mindestens 3:1 (WCAG 1.4.3); Symbole, die allein ein Link sind, mindestens 3:1 (WCAG 1.4.11). Logos sind ausgenommen.
- **[offen]** AAA: Text mindestens 7:1, großer Text mindestens 4,5:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7) und hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11), auch wenn der Fußbereich eine andere Fläche hat als die Seite. Stehende Elemente (z.B. eine Leiste am unteren Rand) verdecken das fokussierte Element nicht ganz (WCAG 2.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt das Bedienelement und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen wird nichts abgeschnitten oder überdeckt, und die Seite scrollt nicht seitlich; lange Wörter und E-Mail-Adressen brechen um (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Website (einmal gepflegt, auf allen Seiten gleich):** Linkliste mit Beschriftung und Ziel, darunter Impressum und Datenschutz; optional weitere Links mit Gruppe, Kontakt, Social-Media-Links (Dienst, Ziel), Newsletter (Link oder Formular), Logos (Bild, Name, optional Ziel), Copyright-Text.

**Übersetzbare Texte:** alle Beschriftungen und Überschriften, Namen der Linkgruppen, Namen der Symbol- und Logo-Links.

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Überschriften `title/h5` oder `title/h6`, Links und Text `copy/default` oder `copy/sm`, Copyright `copy/sm`.

**Farbrollen** (aus `color/map` der Marke): Fläche, Überschrift, Text, Link, Symbol, Fokus-Indikator.

**Abstands- und Größenrollen:** Innenabstand, Abstand zwischen den Teilen, Abstand zwischen den Links, Höhe der Logos.

**Icons:** Telefon, E-Mail und Social-Media-Dienste — als Icon-Dateien der Marke, gemeinsam mit [Kontakt](kontakt.md).
