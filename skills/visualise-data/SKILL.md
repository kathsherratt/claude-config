---
name: visualise-data
description: Figures and tables in R (ggplot2, kableExtra, patchwork). Tufte-inspired, high data-ink, greyscale by default, viridis when colour is needed, publication export, standalone captions. Overrides generic dataviz skills.
---

# Visualise data

Use when writing or reviewing any chart, plot, map, or table.
Overrides generic or plugin dataviz skills.

## Principles

Function over form. Primary reference: Tufte. Secondary: FlowingData (rigorous, contextualised).
Calibrate density to the reader: denser for analysts and papers, simpler for policy or public audiences.

- Maximise data-ink: no chart borders, light thin gridlines or none, no fills, shadows, 3D.
- No chartjunk: no decorative icons, textures, redundant legends.
- Show the data: raw points alongside summaries where n allows.
- Label directly rather than with a legend.
- Context: reference lines (null, threshold, key events), uncertainty with a labelled interval.
- Small multiples over many colours on one panel. Same scales across panels.
- Honest scales: bars and areas start at zero; label truncated axes. Dual y-axes only when the relationship is the point.
- Titles state the finding ("Growth slowed after 2008"), not the variables.

### Chart choice

| Question | Chart |
|---|---|
| Distribution | Histogram, strip, box (with points) |
| Two continuous variables | Scatter |
| Change over time | Line |
| Categories | Bar or dot, horizontal and sorted |
| Part-whole | Stacked bar sparingly, or small multiples |
| Effects | Forest plot |
| Space | Choropleth (perceptually uniform scale) or dot map |

## Colour

Default is greyscale. Use colour only when a grouping cannot be shown by position, facets (small multiples), direct labels, shape, or linetype.

| Use | Colour |
|---|---|
| Primary data | `#1a1a1a` |
| Secondary / reference group | `#7f7f7f` |
| Gridlines | `#d4d4d4` |
| Background | white |

Emphasis: dark vs light grey, or line weight, not a highlight colour.
When colour is needed, viridis:
- Discrete: `scale_colour_viridis_d(end = 0.9)` (drops pale yellow on white). Over 7 categories: small multiples instead.
- Continuous: `scale_colour_viridis_c()` / `scale_fill_viridis_c()`.
- Diverging only with a meaningful midpoint. Never rainbow.

Keep colour assignments consistent across panels and related figures.
Never encode information in colour alone: add labels, shape, or linetype.

## R conventions

- Theme: `theme_classic()` or `theme_bw()` with minimal gridlines. Greys from the Colour table; viridis scales when colour is needed, never ggplot default hues.
- Text: axis labels 10-12pt, annotations 8-10pt minimum. Full names with units ("Forecast horizon (weeks)").
- Multi-panel: `patchwork`, `plot_annotation(tag_levels = "A")`.
- Dates: `scale_x_date(date_labels = "%b %Y")`. Log axes labelled in original units.
- Forest plots: point + CI whiskers, null line (0 additive, 1 multiplicative), ordered by effect or group; open symbols unadjusted, filled adjusted.
- Time series: observed as points or thin line; model as thicker line with CI ribbon; vertical lines for key events.
- Scores: box or violin by group, log y for skewed scores, individual points if few models.

Export:
```r
ggsave(
  here("output", "plots", "figure-1.tif"),
  plot = fig1, width = 170, height = 120, units = "mm", dpi = 300
)
```
TIFF or EPS for submission, PNG for drafts. Single column ~85 mm, double ~170 mm.

## Tables

```r
df |>
  kbl(caption = "...", digits = 2, col.names = c(...)) |>
  kable_styling(full_width = FALSE) |>
  pack_rows("Group", 1, 3) |>
  footnote(general = "IQR = interquartile range.")
```
N (%), median (IQR) or mean (SD) as appropriate. Label what numbers in brackets are. Define abbreviations in footnotes.
For Table 1 design see `table1-report`.

## Captions

Standalone. Caption text is outgoing prose, so `write-prose` applies: scaffold for Kath to fill.
Scaffold order: what is shown; how measured; how to read (colours, panels, lines, intervals); abbreviations.
A reader who cannot see the figure should get the key finding from the caption.

## Accessibility

- Colour plus a second channel, always.
- No animation by default.
- Consistent axis direction, colour, layout across a series.
- Interactive charts: keyboard navigable, labelled controls.

## Language

"Data" plural. British spelling ("visualisation"). Units on all axes.

## Output

New code: apply conventions; add a brief comment at the top of the plot function noting chart type and encoding choices.
Review: one bullet per issue, `principle: found: change`, then a corrected snippet.
