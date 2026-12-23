---
type: Standard
title: Statusmarkierungen für normative Aussagen
description: Konvention, mit der Entscheidungspunkte in Spezifikationen als verbindlich, offen oder optional ausgezeichnet werden — Grundlage dafür, was Umsetzungsebene und externe Guidance von sich aus tun dürfen.
tags: [konvention, spezifikation, governance, baseframework]
timestamp: 2026-12-22T00:00:00Z
---

> **Systemweiter Standard** — gilt für **jede** Spezifikation, ob BaseFramework-Baseline oder projektspezifisch (`design-wiki/komponenten/`, `design-wiki/<marke>/komponenten/`). Projekte binden ihn über das BaseFramework-Submodule ein und kopieren ihn nicht.

## Die drei Status

Jede normative Aussage trägt einen Status. Er steuert, wie die Umsetzungsebene (Techstack-Skills) und externe Guidance damit umgehen dürfen:

| Status | Bedeutung |
|---|---|
| `[verbindlich]` | Festgelegt. Umsetzungsebene und externe Guidance dürfen davon nicht abweichen; bei Widerspruch wird gemeldet, nicht stillschweigend aufgelöst. |
| `[offen]` | Bewusst nicht entschieden. Umsetzungsebene oder externe Guidance dürfen einen Default setzen, müssen ihn aber sichtbar machen (Eintrag im `log.md` des Projekts). |
| `[optional]` | Mögliche Erweiterung, nicht Teil der Festlegung. Darf ergänzt oder weggelassen werden — kein Konfliktfall. |

Eine Spezifikation darf statt Einzelauszeichnung auch einen **Default** setzen („sofern nicht anders markiert, ist jede Aussage `[verbindlich]`") und nur die Abweichungen markieren. Das hält lange Dokumente lesbar; der [Token-Namensstandard](token-naming-standard.md) verfährt so.

## Welcher Status für welche Regel

Jede Regel wird in dieser Reihenfolge geprüft. Der erste Punkt, der passt, gilt:

1. **WCAG 2.2 AA verlangt sie** → `[verbindlich]`, mit Kriteriennummer.
2. **EU-Recht verlangt sie** → `[verbindlich]`, mit Rechtsgrundlage. Gilt sie nur in bestimmten Fällen, beginnt sie mit „Falls“. Ob der Fall vorliegt, entscheidet das Projekt.
3. **Ohne sie funktioniert das Modul nicht oder ist nicht einheitlich** → `[verbindlich]`.
4. **WCAG AAA verlangt sie** → `[offen]`, mit „AAA:“, Kriteriennummer und Empfehlung. Ausnahme: „Bewegung reduzieren“ ist `[verbindlich]` (siehe [Barrierefreiheit](barrierefreiheit.md)).
5. **Sie betrifft Verhalten, das man nicht sieht oder das die Gestaltung nicht beeinflusst** → `[verbindlich]`, mit kurzer Begründung. So ist die Bedienung in allen Projekten gleich gut.
6. **Sie betrifft Aussehen oder Layout, also etwas Sichtbares** → `[offen]`, mit Empfehlung und Begründung. Das entscheidet die Marke.

## Geltung über das BaseFramework hinaus

Die Konvention gilt nicht nur für Baseline-Spezifikationen. Eine Komponente, die in der Konzeptphase neu entsteht und **keine BaseFramework-Entsprechung hat**, wird genauso markiert. Sonst hätte die Umsetzungsebene bei genau diesen Komponenten keine Grundlage zu erkennen, was festliegt und was sie selbst entscheiden darf — und der Konfliktmechanismus griffe ausgerechnet dort nicht, wo am meisten neu entschieden wird.

## Projektspezifische Overrides bleiben unberührt

Die Override-Kette gilt weiter: Ein Projekt darf auch eine `[verbindlich]`-Aussage einer Baseline ersetzen. Der Status regelt ausschließlich, was die *Umsetzungsebene und externe Quellen* von sich aus tun dürfen — nicht, was ein Projekt bewusst entscheidet.

## Achsenregel

Eine Spezifikation beschreibt ausschließlich, *was* ein Modul ist: Aufbau, Funktion, Interaktionsmodell, Datenbedarf. Wie es in einem konkreten Techstack gebaut wird (Markup, Komponentenschnitt, Dateibenennung, Libraries), gehört in die Techstack-Skills. Eine konkrete Markup- oder ARIA-Vorgabe in einer Spezifikation ist derselbe Fehler wie ein Markenname in einer Baseline: eine konkrete Instanz, die in die allgemeine Ebene durchsickert. Umgekehrt trifft die Umsetzungsebene keine Aussagen über Interaktionsmodell oder Datenbedarf — dafür ist die Spezifikation zuständig.
