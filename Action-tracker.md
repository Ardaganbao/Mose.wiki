# Action tracker

A report can carry a **Suivi des actions** table: a Red / Orange / Green list of issues and the actions to close them, like the `Suivi_actions_*.xlsx` follow-up sheet. A **Synthèse** line of the counts is added underneath. It is a Markdown block you write in a section's text, and it renders both on the web report (gi.grassone.be) and in the printed PDF.

## Adding one to a report

In the [[Report layout]], `W` writes the text of a section (for example a *Summary* or *Suivi des actions* section). In that text, add a fenced block with the language `mose-actions`:

````markdown
```mose-actions
# Suivi des actions — sur base du rapport du 09/09/2026
Issue | Solution | Owner | Due date | Status | Comments
Token de téléchargement à fournir | Fournir le token | Quentin Buis |  | Orange | demande explicite, pas de clôture
Mises à jour vCenter/Windows/Veeam | Exécuter et confirmer | ONIT |  | Green | reprises dans les actions du jour
Garanties matériel expirées | Vérifier et régulariser |  | 27/06/2026 | Red | extension fournie, enregistrement nécessaire
```
````

A section with text is shown even when it has no server, so a dedicated *Suivi des actions* section works well at the top or bottom of the report.

## Writing the rows

- **One row per line**, columns separated by `|`. The leading and trailing `|` are optional, so a normal Markdown table pasted in works too (a `---|---` divider line is ignored).
- A line starting with `#` is the **table title** (optional).
- The **first line that names the columns** is the header. Leave it out and the columns are assumed to be `Issue | Solution | Owner | Due date | Status | Comments` (the workbook's order).
- Any number of columns works. The **Status** column is the one whose header contains `status` or `statut` (or, with no header, the 5th column); if none is named, the column whose values all read as a status is used.
- Empty cells are allowed — leave the space between the `|` blank.

## Status values

The status is case-insensitive. The row is tinted and a coloured pill keeps the word you typed (e.g. `Orange`).

| Colour | Accepted values |
|---|---|
| 🔴 Red | `red`, `rouge`, `R`, `critical`, `high`, `urgent`, `ko`, `nok` |
| 🟠 Orange | `orange`, `amber`, `O`, `A`, `medium`, `warning`, `attention`, `en cours`, `ongoing`, `wip` |
| 🟢 Green | `green`, `vert`, `G`, `V`, `ok`, `done`, `résolu`, `clos`, `fait`, `low` |

Anything else is shown uncoloured.

## Synthèse

A line is added below the table with the **Total**, the count per colour, how many rows have **no owner**, and how many have a **due date**. The owner and due counts appear only when those columns exist.

## Wide tables

Six columns of prose are wide. If the block overflows in portrait, wrap it between the report's landscape tokens:

```
<!--LANDSCAPE-->
...the mose-actions block...
<!--PORTRAIT-->
```

## Where it renders

- **Web** — the mose-wordpress plugin builds the table in the browser, on report pages only. It needs no Chart.js or Mermaid.
- **PDF** — the report-to-PDF converter (`htmltoPDF.ps1`) builds the same table server-side from the fetched HTML, so wkhtmltopdf gets a plain styled table.

Both builders are kept in step: a plain Markdown viewer that knows neither still shows the table inside the block.
