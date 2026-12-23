# BaseFramework — Standard-Modulspezifikationen

Eigenständiges, über Projekte hinweg wiederverwendbares Repo mit einem Standardset an **Modulspezifikationen** (z.B. Akkordeon, Mediengalerie, Teaser-Slider) — **keine Figma-Datei**, sondern reine Spezifikationen von Aufbau, Funktion, Interaktionsmodell und Datenbedarf: ein standardisierter Konzeptionsoutput. Ein Design-Agent baut daraus pro Projekt ein komplett neues, markenspezifisches Modul in Figma; nur der Markenkontext (Farben, Schriften, Icons) kommt aus der projekteigenen `design-rules.md` der jeweiligen Marke hinzu.

## Einbindung in ein Projekt

1. Dieses Repo als Git Submodule einbinden: `git submodule add <url-dieses-repos> base-framework`.
2. Projektspezifische Overrides leben im Projekt selbst, nicht hier — z.B. unter `design-wiki/<marke>/komponenten/` bzw. `design-wiki/komponenten/` (projektweit). Gleicher Namens-Slug wie hier im BaseFramework = Override der Spezifikation für dieses Projekt (siehe die `AGENTS.md` des jeweiligen Projekt-Wikis, Abschnitt zur Override-Kette Marke → Projektweit → BaseFramework).

## Inhalt

* [komponenten/](komponenten/komponenten.md) — Baseline-Modulspezifikationen. Siehe dort für die aktuelle Übersicht und den Reifegrad jeder Komponente.
* [standards/](standards/) — übergreifende, normative Standards, die nicht an eine einzelne Komponente gebunden sind: [Token-Namensstandard](standards/token-naming-standard.md) des Easy-Designsystems, [Statusmarkierungen](standards/statusmarkierungen.md), [Typografie-Rollen](standards/typografie.md) und [Barrierefreiheit](standards/barrierefreiheit.md).

## Konventionen

Normative Aussagen in Spezifikationen werden mit `[verbindlich]` / `[offen]` / `[optional]` ausgezeichnet. Definition, Geltungsbereich und Achsenregel: [standards/statusmarkierungen.md](standards/statusmarkierungen.md).
