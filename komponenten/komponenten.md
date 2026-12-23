# Komponenten — Übersicht (BaseFramework)

Markenneutrale Baseline-Modulspezifikationen, keine Figma-Datei zugrunde. Ein Override mit gleichem Namens-Slug unter `<marke>/komponenten/` oder `design-wiki/komponenten/` (projektweit) ersetzt den jeweiligen Eintrag vollständig.

- **Was in die Basis gehört:** Regeln, bei denen falsches Raten die Bedienung oder die Barrierefreiheit verschlechtert. Gestaltung und seltene Sonderfälle entscheidet das Projekt.
- **Property-Tabellen** beschreiben die Komponente im Design-Tool und sind keine Vorgabe für Props im Code. Kennt das Design-Tool keinen `SLOT`, ersetzt ihn ein `INSTANCE_SWAP`.
- **„(Praxis: x von 3 Beispielprojekten)“** zeigt die Herkunft einer Regel, nicht ihre Begründung.
- **„Geprüft gegen“:** bestehender Code, Figma, Browser oder Recht; in Klammern die Anzahl der Beispielprojekte.

Alle Module sind am 22.12.2026 gegen die Standards [Barrierefreiheit](../standards/barrierefreiheit.md) (WCAG 2.2 AA) und [Statusmarkierungen](../standards/statusmarkierungen.md) geprüft.

| Komponente | Definiert | Geprüft gegen |
|---|---|---|
| [Akkordeon](akkordeon.md) | 09.11.2026 | Code (3), Figma (1) |
| [Checkbox](checkbox.md) | 09.12.2026 | Code (3), Figma (2) |
| [Radiobutton](radiobutton.md) | 09.12.2026 | Code (3), Figma (2) |
| [Select](select.md) | 09.12.2026 | Code (3), Figma (2) |
| [Eingabefeld](eingabefeld.md) | 09.12.2026 | Code (3), Figma (2) |
| [Textfeld mehrzeilig](textarea.md) | 09.12.2026 | Code (3), Figma (2) |
| [Button](button.md) | 10.12.2026 | Code (3), Figma (2) |
| [Link](link.md) | 10.12.2026 | Code (2), Figma (2) |
| [Tabelle](tabelle.md) | 10.12.2026 | Code (3), Figma (2) |
| [Bild](bild.md) | 11.12.2026 | Code (3), Figma (3) |
| [Video](video.md) | 11.12.2026 | Code (3), Figma (3) |
| [Textblock](textblock.md) | 11.12.2026 | Code (3), Figma (3) |
| [Teaser](teaser.md) | 11.12.2026 | Code (3), Figma (3) |
| [Slider](slider.md) | 11.12.2026 | Code (3), Figma (3) |
| [Mediengalerie](mediengalerie.md) | 11.12.2026 | Code (3), Figma (3) |
| [Lightbox](lightbox.md) | 14.12.2026 | Code (3), Figma (3) |
| [Brotkrumen](brotkrumen.md) | 10.12.2026 | Code (3), Figma (2) |
| [Kontakt](kontakt.md) | 15.12.2026 | Code (3), Figma (3), Recht |
| [Skiplinks](skiplinks.md) | 15.12.2026 | Code (3), Figma (3), Browser (1) |
| [Dialog](dialog.md) | 15.12.2026 | Code (3), Figma (3) |
| [Laufband](laufband.md) | 16.12.2026 | Code (3), Figma (3) |
| [Fußbereich](fussbereich.md) | 16.12.2026 | Code (3), Figma (3), Recht |
| [Kopfbereich](kopfbereich.md) | 16.12.2026 | Code (3), Figma (3) |
| [Hauptnavigation](hauptnavigation.md) | 16.12.2026 | Code (3), Figma (3), Browser mit Tastatur und Screenreader (1) |
| [Reiter](reiter.md) | 22.12.2026 | Code (3), Figma (3) |
| [Sprachwahl](sprachwahl.md) | 22.12.2026 | Code (3), Figma (3) |
| [Suche](suche.md) | 22.12.2026 | Code (3), Figma (3) |
