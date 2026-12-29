# Workflow

## Neue Pauschal Daten

1. Neues `BMF-Schreiben` als pdf herunterladen
2. Alle Seiten, die keine Pauschalentabelle enthalten, löschen [PDF24](https://tools.pdf24.org/de/seiten-entfernen)
3. PDf zu Excel konvertieren [PDF24](https://tools.pdf24.org/de/von-pdf-umwandeln)
4. Alle Tabellen zusammenführen (Copy & Paste)
5. Neue TSV-Datei in `./data` mit Kopfzeile `country	catering24	catering8	overnight` erstellen & Tabelle einfügen

## Neues Release

| Feld                      | Wert                        |
| ------------------------- | --------------------------- |
| Tag                       | 20XX-01-01                  |
| Release-Titel             | v1.2.20XX0101 _freiwählbar_ |
| Target                    | main                        |
| Resultierende npm-Version | 1.2.20XX0101                |

Der GitHub-Workflow startet bei jedem neuen Tag. Der Release-Titel ist frei wählbar. Die npm-Version wird automatisch aus der package.json und dem neuesten TSV-Dateinamen generiert. Du musst die Version also nicht manuell erhöhen.

## Lump Sums for Germany

Keep in mind that the lump sums for Germany are not included in the publications of the `Bundesministerium der Finanzen`.

To update the lump sums of Germany update `data/DE.json` manually.
