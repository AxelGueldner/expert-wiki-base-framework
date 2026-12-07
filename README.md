# BaseFramework — Standard-Modulspezifikationen

Eigenständiges, über Projekte hinweg wiederverwendbares Repo mit einem Standardset an **Modulspezifikationen** (z.B. Akkordeon, Mediengalerie, Teaser-Slider) — **keine Figma-Datei**, sondern reine Spezifikationen von Aufbau, Funktion, Interaktionsmodell und Datenbedarf: ein standardisierter Konzeptionsoutput. Ein Design-Agent baut daraus pro Projekt ein komplett neues, markenspezifisches Modul in Figma; nur der Markenkontext (Farben, Schriften, Icons) kommt aus der projekteigenen `design-rules.md` der jeweiligen Marke hinzu.

## Einbindung in ein Projekt

1. Dieses Repo als Git Submodule einbinden: `git submodule add <url-dieses-repos> base-framework`.
2. Projektspezifische Overrides leben im Projekt selbst, nicht hier — z.B. unter `design-wiki/<marke>/komponenten/` bzw. `design-wiki/komponenten/` (projektweit). Gleicher Namens-Slug wie hier im BaseFramework = Override der Spezifikation für dieses Projekt (siehe die `AGENTS.md` des jeweiligen Projekt-Wikis, Abschnitt zur Override-Kette Marke → Projektweit → BaseFramework).

## Inhalt

* [komponenten/](komponenten/komponenten.md) — Baseline-Modulspezifikationen. Siehe dort für die aktuelle Übersicht und den Reifegrad jeder Komponente.
* [standards/](standards/token-naming-standard.md) — übergreifende, normative Standards, die nicht an eine einzelne Komponente gebunden sind (derzeit: Design-Token-Namensstandard des Easy-Designsystems).

## Konvention: Status je Entscheidungspunkt

Jede normative Aussage in einer Spezifikation trägt einen Status. Er steuert, wie die Umsetzungsebene (Techstack-Skills) und externe Guidance damit umgehen dürfen:

| Status | Bedeutung |
|---|---|
| `[verbindlich]` | Teil der Baseline. Umsetzungsebene und externe Guidance dürfen davon nicht abweichen; bei Widerspruch wird gemeldet, nicht stillschweigend aufgelöst. |
| `[offen]` | Bewusst nicht entschieden. Umsetzungsebene oder externe Guidance dürfen einen Default setzen, müssen ihn aber sichtbar machen (Eintrag im `log.md` des Projekts). |
| `[optional]` | Mögliche Erweiterung, nicht Teil der Baseline. Darf ergänzt oder weggelassen werden — kein Konfliktfall. |

**Projektspezifische Overrides bleiben davon unberührt.** Die Override-Kette gilt weiter: Ein Projekt darf auch eine `[verbindlich]`-Aussage ersetzen. Der Status regelt ausschließlich, was die *Umsetzungsebene und externe Quellen* von sich aus tun dürfen — nicht, was ein Projekt bewusst entscheidet.

**Achsenregel.** Eine Spezifikation hier beschreibt ausschließlich, *was* ein Modul ist: Aufbau, Funktion, Interaktionsmodell, Datenbedarf. Wie es in einem konkreten Techstack gebaut wird (Markup, Komponentenschnitt, Dateibenennung, Libraries), gehört in die Techstack-Skills und nicht hierher. Eine konkrete Markup- oder ARIA-Vorgabe in einer Baseline-Spezifikation ist derselbe Fehler wie ein Markenname darin: eine konkrete Instanz, die in die allgemeine Ebene durchsickert. Umgekehrt trifft die Umsetzungsebene keine Aussagen über Interaktionsmodell oder Datenbedarf — dafür ist diese Spezifikation zuständig.
