---
type: Standard
title: Typografie-Rollen
description: Standardsatz an Typografie-Rollen (Überschriften, Dachzeile, Subline, Fließtext, Listen) samt Token-Pfaden und Barrierefreiheit — Grundlage für Textstile in Figma, Textstil-Mixins im Frontend und die Typografie-Rollen aller Modulspezifikationen.
tags: [standard, typografie, textstil, article, fontstyle, barrierefreiheit, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **Systemweiter Standard** — gilt für jedes Projekt, das das BaseFramework einbindet. Er benennt **Rollen**, keine Werte: Schriftfamilie, Schnitt, Größe und Zeilenhöhe legt die Marke fest (Figma-Variablen, Kurzfassung in der `design-rules.md` der Marke, Abschnitt „Typografie").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](statusmarkierungen.md).

## Name und Einordnung

**[verbindlich]** Die Typografie-Rollen liegen in der Token-Familie **`article`** (siehe [Token-Namensstandard](token-naming-standard.md), §2.3 und Komponenten-/Kontext-Familien). `article` ist der Name der Familie für redaktionellen Text — er bedeutet **nicht**, dass der Text ein Artikel ist oder auf Artikelseiten steht. Die Rollen gelten überall, wo Fließtext und Überschriften vorkommen.

**[verbindlich]** Pro Rolle gibt es:
- **Größe und Zeilenhöhe** in `size/map/article/<rolle>/fontsize` bzw. `…/lineheight` (Modes `sd`/`ld`),
- **Schriftschnitt** in `fontstyle/map/default/<rolle>` (Modes `default`/`highlight`/`info`),
- einen **Textstil** in Figma mit dem Namen `<rolle>` (z.B. `title/h1`, `copy/default`).

Der Rollenname ist überall gleich, weil Größe, Schnitt und Textstil sonst nicht zusammenfinden.

**Nicht hier:** Rollen, die nur ein Modul braucht (z.B. Teaser-Überschrift, Navigationseintrag, Button-Beschriftung), stehen in der Familie dieses Moduls (`teaser/…`, `button/…`) und in dessen Modulspezifikation.

## Rollen

| Rolle | Status | Zweck |
|---|---|---|
| `title/h1` … `title/h6` | `[verbindlich]` | Überschriften der Stufen 1 bis 6. |
| `title/roofline` | `[optional]` | Dachzeile — kurze Zeile **über** einer Überschrift (Rubrik, Kategorie). |
| `title/subline` | `[optional]` | Subline — ergänzende Zeile **unter** einer Überschrift. |
| `copy/default` | `[verbindlich]` | Fließtext — die Standard-Textrolle. Module verweisen darauf als „Fließtext-Rolle der Marke". |
| `copy/sm` | `[verbindlich]` | Kleiner Text — Hilfetexte, Fehlermeldungen, Bildunterschriften, Metaangaben. Module verweisen darauf als „kleinere Fließtext-Rolle". |
| `copy/lg` | `[optional]` | Großer Text — Einleitung (Teaser-Text, Lead) über dem Fließtext. |
| `copy/<rolle>/listitem` | `[optional]` | Listenpunkt innerhalb einer Textrolle — eigene `lineheight` und `gap` (Abstand zwischen Listenpunkten). Größe und Schnitt erbt er von der Textrolle. Ohne eigene Rolle gilt die Textrolle selbst. |

**[optional]** Mehrere Überschrift-Stufen dürfen gleich aussehen (z.B. `title/h5` = `title/h6`). Die Rollen bleiben trotzdem getrennt, weil die Gliederung im Inhalt unabhängig von der Optik ist.

**[offen]** Weitere Textrollen (z.B. `copy/caption` als eigene Rolle neben `copy/sm`) — Empfehlung: nur anlegen, wenn keine bestehende Rolle passt, weil jede zusätzliche Rolle den Satz schwerer überschaubar macht. Neue Rollen folgen dem Muster `copy/<name>` bzw. `title/<name>`.

## Schrift und Satz

**[offen]** Schriftart pro Rolle — Empfehlung: Überschriften (`title/…`) dürfen eine Auszeichnungsschrift nutzen; Fließtext, kleiner Text, großer Text und Listen nutzen die Textschrift, weil sie lange Lesestrecken tragen.

**[offen]** Buchstabenabstand und Großschreibung pro Rolle — Empfehlung: Großschreibung nur für kurze Rollen (z.B. Dachzeile), nicht für Fließtext, weil durchgehende Großbuchstaben längere Texte schwer lesbar machen.

**[verbindlich]** Es werden nur Schnitte verwendet, die die Schrift wirklich mitbringt. Fehlt ein Schnitt (z.B. Fett), erzeugt ihn der Browser nicht künstlich — sonst sieht der Text verzerrt aus und weicht vom Design ab.

**[verbindlich]** Solange die Schrift der Marke lädt, steht der Text bereits in einer Ersatzschrift ähnlicher Größe da. Beim Wechsel springt das Layout nicht sichtbar — so verrutscht nichts, während man schon liest oder tippt.

## Umbruch und Zeilenlänge

**[verbindlich]** Lange Wörter und Adressen (z.B. URLs) brechen um, statt über den Rand zu ragen oder abgeschnitten zu werden (WCAG 1.4.10).

**[verbindlich]** Bereiche mit Text haben keine feste Höhe, sie wachsen mit dem Text — auch bei vergrößerten Text-Abständen (WCAG 1.4.12).

**[verbindlich]** Überschriften brechen ausgeglichen um (Zeilen etwa gleich lang). Im Fließtext steht kein einzelnes Wort allein in der letzten Zeile, soweit der Browser das kann — so bleiben Überschriften als Ganzes lesbar und Absätze ruhig. Browser ohne diese Möglichkeit umbrechen normal.

**[offen]** Silbentrennung — Empfehlung: im Fließtext automatisch an, in Überschriften aus, weil lange Wörter so auf schmalen Bildschirmen umbrechen, Überschriften aber als Ganzes lesbar bleiben. Voraussetzung ist die ausgezeichnete Sprache (siehe [Barrierefreiheit](barrierefreiheit.md)).

**[offen]** Ausrichtung — Empfehlung: linksbündig (bzw. am Zeilenanfang der Sprache), kein Blocksatz, weil Blocksatz ungleiche Wortabstände erzeugt, die das Lesen stören.

**[offen]** Zeilenlänge im Fließtext — Empfehlung: höchstens etwa 80 Zeichen pro Zeile, weil längere Zeilen den Sprung zur nächsten Zeile erschweren. Wie breit der Text steht, legt das Modul fest, das ihn enthält (z.B. Textblock).

## Auszeichnung im Text

**[verbindlich]** Fett, kursiv oder hervorgehoben werden **nicht** als eigene Textstile angelegt (kein `copy/default-bold`), sondern über die Modes von `fontstyle/map` (`highlight`, `info`) — siehe Token-Namensstandard §2.3.

**[verbindlich]** Ein Link im Fließtext ist **nicht allein über die Farbe** vom umgebenden Text unterscheidbar (WCAG 1.4.1).

**[offen]** Betonung im Text — Empfehlung: über die Schriftstärke (`highlight`), nicht über Großschreibung, und sparsam, weil Betonung an zu vielen Stellen ihre Wirkung verliert.

**[offen]** Wie der Link im Fließtext zusätzlich gekennzeichnet ist (z.B. Unterstreichung) — Empfehlung: unterstrichen, weil Links so auch ohne Farbunterschied im Text erkennbar sind.

## Optik und Gliederung

**[verbindlich]** Die **Stufe einer Überschrift in der Gliederung** und ihre **optische Rolle** sind zwei getrennte Angaben. Eine Überschrift der Stufe 3 darf optisch `title/h2` tragen, wenn das Layout es verlangt. Die Gliederung folgt dem Inhalt, nicht der Optik (WCAG 1.3.1).

**[verbindlich]** Text, der wie eine Überschrift aussieht, ist auch als Überschrift erkennbar — für assistive Technologien, nicht nur optisch (WCAG 1.3.1).

**[verbindlich]** Dachzeile und Subline gehören zur Überschrift. Sie sind keine eigene Stufe in der Gliederung (WCAG 1.3.1).

**[offen]** Optik der Hauptüberschrift — Empfehlung: Die Hauptüberschrift einer Seite sieht nicht kleiner aus als ihre Zwischenüberschriften, weil die Rangfolge sonst optisch umgekehrt wirkt.

## Barrierefreiheit

Es gilt der Standard [Barrierefreiheit](barrierefreiheit.md). Für Text gilt zusätzlich:

- **[verbindlich]** Bei vergrößerten Text-Abständen (Zeilenhöhe 1,5-fach, Absatzabstand 2-fach, Buchstabenabstand 0,12-fach, Wortabstand 0,16-fach der Schriftgröße) bleibt alles vollständig lesbar (WCAG 1.4.12).
- **[verbindlich]** Text ist echter Text, kein Bild von Text (WCAG 1.4.5).
- **[offen]** AAA: Zeilen im Fließtext höchstens 80 Zeichen, Zeilenhöhe mindestens 1,5-fach, Absatzabstand mindestens 1,5-fach der Zeilenhöhe, kein Blocksatz (WCAG 1.4.8) — Empfehlung: umsetzen, weil lange Zeilen und enger Satz das Lesen erschweren.
- **[offen]** AAA: Längere Inhalte sind durch Überschriften gegliedert (WCAG 2.4.10) — Empfehlung: umsetzen, weil Nutzer Texte über Überschriften überfliegen und anspringen.

## Größen und Zeilenhöhe

**[verbindlich]** Dieser Standard nennt keine Werte. Sie kommen aus den Figma-Variablen der Marke und werden pro Projekt festgelegt. Für die Werte gelten aber diese Regeln:

**[verbindlich]** Schriftgrößen folgen den Einstellungen im Browser und im System (Textgröße, Zoom) — keine festen Größen, die sich nicht mitvergrößern (WCAG 1.4.4).

**[verbindlich]** Pro Rolle ist die Größe in `ld` höchstens 2,5-mal so groß wie in `sd`. Wächst die Schrift stärker mit der Bildschirmbreite, kann Zoom sie nicht mehr sicher auf 200 % bringen (WCAG 1.4.4).

**[verbindlich]** Pro Rolle ist `ld` nie kleiner als `sd` — sonst entstehen ungültige Größenbereiche.

**[verbindlich]** Die optischen Überschrift-Rollen werden von `title/h1` bis `title/h6` kleiner oder bleiben gleich, nie größer — sonst stimmt die Rangfolge nicht.

**[verbindlich]** Die Zeilenhöhe ist konzeptionell ein Faktor der Schriftgröße (ohne Einheit), weil sie so mit der Schrift mitwächst.

**[verbindlich]** Abstände zwischen Textteilen (Absatz, Liste, Überschrift) gehören zum Modul, das den Text enthält, nicht zum Textstil — denn sie hängen davon ab, was folgt. Für redaktionellen Text legt der [Textblock](../komponenten/textblock.md) sie fest (`size/map/article/copy/gap`, `size/map/article/section/gap`).

**[offen]** Absatzabstand im Figma-Textstil — Empfehlung: an `size/map/article/copy/gap` binden oder 0 lassen, weil Figma und Code sonst verschiedene Abstände zeigen.

**[offen]** Zeilenhöhe pro Rolle — Empfehlung: Überschriften enger als Fließtext, weil große Schrift mit weiter Zeilenhöhe auseinanderfällt; Fließtext eher weit (AAA siehe Barrierefreiheit).

**[offen]** Übergang der Größen zwischen `sd` und `ld` — Empfehlung: gleitend statt in Sprüngen, weil sich die Schrift so ohne sichtbare Sprünge an die Bildschirmbreite anpasst. Wie das gebaut wird (fließende Zwischenwerte oder feste Stufen), entscheidet die Umsetzungsebene, siehe [Token-Standard](token-naming-standard.md), Abschnitt zu `sd`/`ld`.
