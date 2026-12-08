# reports

`report.qmd` is the Quarto report: text, code, figures and tables in one file.
Every number, table and figure is read from `results/` when it renders, so the
report always matches the analysis.

Render it with `pixi run report` (the last step of `pixi run reproduce`).
The rendered `report.html` is not committed; it can always be rebuilt.
