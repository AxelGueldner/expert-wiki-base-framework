---
type: Modulspezifikation
title: Kontakt
description: Kontaktangaben einer Person, Stelle oder eines Orts (Name, Telefon, E-Mail, Website) mit direkt nutzbaren Kontaktwegen. Markenneutrale BaseFramework-Baseline.
tags: [komponente, kontakt, ansprechpartner, adresse, barrierefreiheit, baseframework]
timestamp: 2026-12-15T00:00:00Z
---

> **BaseFramework-Baseline** — keine Figma-Datei zugrunde, reine Spezifikation von Aufbau, Funktion, Interaktionsmodell und Datenbedarf. Eine gleichnamige Datei unter `<marke>/komponenten/kontakt.md` bzw. `design-wiki/komponenten/kontakt.md` (projektweit) überschreibt diesen Eintrag für das jeweilige Projekt vollständig (siehe Design Wiki `AGENTS.md`, Abschnitt „Override-Kette: Marke > Projektweit > BaseFramework").

> **Statusmarkierungen** — jede normative Aussage trägt `[verbindlich]`, `[offen]` oder `[optional]`. Bedeutung und Regeln siehe [Statusmarkierungen](../standards/statusmarkierungen.md).

> **Abgrenzung:** Das Modul beschreibt **einen Kontakt**. Kontaktformular, Karte, Impressum und Fußbereich sind nicht Teil dieser Baseline; sie können den Kontakt verwenden. Mehrere Kontakte (z.B. als Raster oder im [Akkordeon](akkordeon.md)) ordnet das umgebende Modul an. Das Bild folgt dem Modul [Bild](bild.md), die Kontaktwege folgen dem [Link](link.md).

## Aufbau / Funktion

**[verbindlich]** Ein Kontakt besteht aus einem **Namen** (Person, Stelle oder Ort) und **mindestens einem Kontaktweg**: Telefon, E-Mail oder Website.

**[optional]** Zusätzlich:
- ein **Bild** (nach [Bild](bild.md)),
- ein kurzer **Text** (z.B. Funktion, Zuständigkeit, Erreichbarkeit),
- eine **zweite Telefonnummer** (z.B. Mobil oder Zentrale),
- eine **Adresse**,
- ein Link **„Route planen"** zu einem Kartendienst,
- Links zu **Social-Media-Profilen**.

**[verbindlich]** Fehlt eine Angabe, entfällt sie samt Symbol und Beschriftung, statt eine leere Zeile zu zeigen.

**[offen]** Beschriftung der Kontaktwege — Empfehlung: Telefonnummer und E-Mail-Adresse stehen ausgeschrieben da, nicht nur als „Anrufen" oder „E-Mail", weil Nutzer sie so auch ablesen und kopieren können.

**[offen]** Art des Kontaktwegs sichtbar machen — ein Symbol oder ein Wort davor (z.B. „Telefon:"). Empfehlung: das Symbol, weil es kompakt ist; bei zwei Nummern zusätzlich ein Wort (siehe Barrierefreiheit).

**[offen]** Reihenfolge der Kontaktwege — Empfehlung: Telefon, E-Mail, Website, in allen Kontakten eines Projekts gleich, weil Nutzer sie so schneller finden.

**[offen]** Social-Media-Links als Symbol oder Text — Empfehlung: nur das Symbol, weil die Dienste daran bekannt sind und die Reihe kompakt bleibt. Das ist eine Ausnahme von der Textpflicht im [Link](link.md); der zugängliche Name ist dann Pflicht (siehe Barrierefreiheit).

**[verbindlich]** Die Reihenfolge, in der assistive Technologien den Kontakt lesen, entspricht der sichtbaren Reihenfolge (WCAG 1.3.2).

**[offen]** Anordnung — Bild oben oder Bild neben dem Text. Empfehlung: Der Kontakt richtet sich nach der Breite seines Platzes, nicht nach der Bildschirmbreite (schmal: Bild oben; breit: Bild daneben), weil derselbe Kontakt in einer Spalte und allein unterschiedlich viel Platz hat.

**[verbindlich]** Falls der Kontakt eine erkennbare Person zeigt oder nennt (Name, Bild, persönliche Nummer oder E-Mail-Adresse): Für die Veröffentlichung gibt es eine Rechtsgrundlage (DSGVO Art. 6 Abs. 1). Welche das ist, entscheidet das Projekt; die Angaben lassen sich einzeln entfernen, z.B. nur das Bild.

**[verbindlich]** Falls die Nummer für Fragen von Verbrauchern zu einem schon geschlossenen Vertrag gedacht ist (z.B. Buchung, Bestellung): Der Anruf kostet nicht mehr als den Grundtarif (EU-Richtlinie 2011/83/EU, Art. 21; Deutschland: § 312a Abs. 5 BGB, Österreich: § 6b KSchG). Ob der Fall vorliegt, entscheidet das Projekt.

Zweck: Nutzer erkennen, wer zuständig ist, und erreichen die Person oder Stelle mit einem Klick.

### Kontakt-Property

| Property | Typ | Status | Beschreibung |
|---|---|---|---|
| `Layout` | VARIANT | `[offen]` | Bild oben / Bild daneben — welche Werte es gibt, legt das Projekt fest; Empfehlung siehe Aufbau (nach der Breite des Platzes). |
| `Name` | TEXT | `[verbindlich]` | Name der Person, der Stelle oder des Orts. |
| `Phone` | BOOLEAN | `[verbindlich]` | Telefon anzeigen. |
| `Phone 2` | BOOLEAN | `[optional]` | Zweite Telefonnummer anzeigen; nur zusammen mit `Phone`. |
| `Email` | BOOLEAN | `[verbindlich]` | E-Mail anzeigen. |
| `Website` | BOOLEAN | `[verbindlich]` | Website anzeigen. |
| `Image` | BOOLEAN | `[optional]` | Bild anzeigen (Instanz des Moduls Bild). |
| `Text` | BOOLEAN | `[optional]` | Kurzen Text anzeigen. |
| `Contact text` | TEXT | `[optional]` | Inhalt des Texts. |
| `Address` | BOOLEAN | `[optional]` | Adresse anzeigen. |
| `Route` | BOOLEAN | `[optional]` | Link „Route planen" anzeigen. |
| `Social` | BOOLEAN | `[optional]` | Links zu Social-Media-Profilen anzeigen. |

**[verbindlich]** Mindestens einer der Werte `Phone`, `Email` und `Website` ist eingeschaltet.

Die Beschriftungen der Kontaktwege sind keine eigenen Properties: Die Link-Instanzen im Kontakt sind freigegeben, der Designer ändert den Text direkt dort. Dasselbe gilt für Urheberangabe und KI-Kennzeichnung am Bild (siehe [Bild](bild.md)).

Die Stufe der Überschrift in der Gliederung ist keine Figma-Property — sie hängt von der Seite ab, auf der der Kontakt steht (siehe Barrierefreiheit).

## Interaktionsmodell

- **[verbindlich]** Klick/Tap oder Enter auf die Telefonnummer startet einen Anruf, auf die E-Mail-Adresse eine neue Nachricht, auf die Website den Aufruf der Seite (WCAG 2.1.1) — in dem Programm, das der Nutzer dafür eingestellt hat.
- **[verbindlich]** Die Telefonnummer wird mit Ländervorwahl gewählt, auch wenn sie ohne angezeigt wird, weil der Anruf aus dem Ausland sonst scheitert.
- **[verbindlich]** Jeder Kontaktweg ist ein eigener Halt in der Tab-Reihenfolge, in der sichtbaren Reihenfolge (WCAG 2.4.3).
- **[verbindlich]** Der Kontakt als Ganzes ist nicht klickbar, weil er mehrere gleichwertige Ziele hat.
- **[verbindlich]** Alle sichtbaren Angaben lassen sich als Text markieren und kopieren, weil nicht jedes Gerät anrufen oder E-Mails schreiben kann.
- **[verbindlich]** Falls `Route` oder `Social` eingesetzt wird: Es sind einfache Links. Inhalte des fremden Dienstes (z.B. Karte, Beitrag, Zähler) lädt das Modul nicht, weil dafür eine Einwilligung nötig sein kann.
- **[verbindlich]** Der Fokus allein löst nichts aus (WCAG 3.2.1).

Neues Fenster oder fremde Seite (Website, Route, Social Media): siehe [Link](link.md).

### Barrierefreiheit

Diese Baseline beschreibt die *Anforderung*, nicht das Markup. Welches konkrete Muster sie erfüllt, entscheidet die Umsetzungsebene im jeweiligen Techstack (Achsenregel, siehe [Statusmarkierungen](../standards/statusmarkierungen.md)). Die zusätzlichen Anforderungen nach WCAG-Niveau AAA sind `[offen]` — ob ein Projekt sie umsetzt, entscheidet es selbst und hält es im `log.md` fest.

- **[verbindlich]** Der Name ist für assistive Technologien als Überschrift erkennbar. Ihre Stufe richtet sich nach der Gliederung der Seite (eine Stufe unter der Überschrift des umgebenden Bereichs), unabhängig von ihrer Optik (WCAG 1.3.1; siehe [Typografie-Rollen](../standards/typografie.md)).
- **[verbindlich]** Die Art jedes Kontaktwegs ist auch ohne Symbol erkennbar: Assistive Technologien nennen sie zusammen mit der Angabe (z.B. „Telefon: 01234 567890") (WCAG 1.1.1, 2.4.4).
- **[verbindlich]** Der zugängliche Name eines Kontaktwegs enthält den sichtbaren Text unverändert (WCAG 2.5.3).
- **[verbindlich]** Falls der sichtbare Text nur die Art nennt (z.B. „E-Mail") und mehrere Kontakte auf der Seite stehen: Der zugängliche Name nennt auch, zu wem er gehört (z.B. „E-Mail an Maria Muster") (WCAG 2.4.4).
- **[verbindlich]** Falls ein Social-Media-Link nur aus einem Symbol besteht: Er hat einen zugänglichen Namen mit dem Dienst (z.B. „Instagram") (WCAG 1.1.1, 4.1.2), und das Symbol hat mindestens 3:1 Kontrast (WCAG 1.4.11).
- **[verbindlich]** Falls Telefonnummer oder E-Mail-Adresse sichtbar sind: Sie stehen als Text da, nie als Bild — auch nicht als Schutz vor Spam (WCAG 1.4.5).
- **[verbindlich]** Falls derselbe Kontakt als Hilfe auf mehreren Seiten steht: Er steht auf allen an derselben Stelle in der Reihenfolge des Inhalts (WCAG 3.2.6).
- **[offen]** Zwei Telefonnummern — Empfehlung: Jede hat eine eigene Bezeichnung als Text (z.B. „Mobil", „Zentrale"), weil sonst niemand erkennt, welche Nummer wofür ist.
- **[verbindlich]** Der Alternativtext des Bilds wiederholt den Namen nicht, weil er direkt daneben steht; sonst gilt [Bild](bild.md).
- **[verbindlich]** Jeder Kontaktweg misst mindestens **24 × 24 CSS-Pixel** oder hat entsprechend Abstand zum nächsten (WCAG 2.5.8).
- **[offen]** AAA: Kontaktwege messen mindestens **44 × 44 CSS-Pixel** (WCAG 2.5.5).
- **[verbindlich]** Kontraste: alle Texte mindestens 4,5:1 gegen ihre Fläche, großer Text (siehe Typografie-Rollen) mindestens 3:1 (WCAG 1.4.3).
- **[offen]** AAA: Text mindestens 7:1, großer Text mindestens 4,5:1 (WCAG 1.4.6).
- **[verbindlich]** Der Fokus-Indikator ist sichtbar (WCAG 2.4.7).
- **[verbindlich]** Der Fokus-Indikator hat mindestens 3:1 Kontrast gegen die angrenzenden Farben (WCAG 1.4.11).
- **[offen]** AAA: Der Fokus-Indikator ist mindestens 2 CSS-Pixel stark, umschließt den Kontaktweg und hat mindestens 3:1 Kontrast zwischen fokussiertem und unfokussiertem Zustand (WCAG 2.4.13).
- **[verbindlich]** Erhält ein Kontaktweg den Fokus, ist er nicht vollständig von anderen Inhalten verdeckt (z.B. fixierter Kopfbereich, Hinweisbanner) (WCAG 2.4.11).
- **[verbindlich]** Bei 200 % Textvergrößerung, 320 CSS-Pixel Breite und vergrößerten Text-Abständen bleibt alles vollständig lesbar; lange E-Mail- und Web-Adressen brechen um, statt abgeschnitten zu werden (WCAG 1.4.4, 1.4.10, 1.4.12).

## Datenbedarf

**[verbindlich]** Diese Baseline benennt **Rollen**, keine konkreten Werte — die tatsächlichen Werte kommen aus der `design-rules.md` der jeweiligen Marke bzw. werden beim konkreten Bau des Moduls neu festgelegt.

**Pro Kontakt:** Name, mindestens ein Kontaktweg (Telefon mit Ländervorwahl, E-Mail-Adresse, Website); optional Bezeichnung je Nummer, Bild (mit den Angaben nach [Bild](bild.md)), Text, Adresse, Ziel für „Route planen", Social-Media-Profile (Dienst und Adresse).

**Übersetzbare Texte:** Art der Kontaktwege („Telefon", „Mobil", „Zentrale", „E-Mail", „Website"), „Route planen", zusätzlicher Kontext für zugängliche Namen (z.B. „E-Mail an …").

**Typografie-Rollen** (aus den [Typografie-Rollen](../standards/typografie.md)): Name `title/h…`, Text, Adresse und Kontaktwege `copy/default` oder `copy/sm`.

**Farbrollen** (aus `color/map` der Marke): Name, Text, Kontaktwege (Text und Symbol), Fokus-Indikator, optional Fläche und Rahmen.

**Abstands- und Größenrollen:** Abstand Bild–Text, Abstände zwischen Name, Text, Adresse und Kontaktwegen, Abstand Symbol–Text, optional Innenabstand und Eckenradius.

**Icons:** Symbole für Telefon, E-Mail, Website, Route und Social-Media-Dienste als Icon-Dateien der Marke. Icon-Rollen gemeinsam mit [Link](link.md) und [Button](button.md) bevorzugen.
