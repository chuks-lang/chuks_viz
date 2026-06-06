# chuks_viz

Rich, interactive visualizations for [Chuks](https://chuks.org) — designed for Jupyter notebooks (via the Chuks kernel) but works anywhere.

`@chuks/viz` emits [Vega-Lite v5](https://vega.github.io/vega-lite/) specs wrapped in Jupyter MIME bundles, so charts render inline in VS Code notebooks with **zoom, pan, tooltips, and selection** — the same engine that powers [Altair](https://altair-viz.github.io/) (Python) and [Observable Plot](https://observablehq.com/plot).

- **Zero native dependencies.** Pure Chuks. No FFI, no Rust shim to build.
- **Zero std/\* imports.** Doesn't request any capabilities in `chuks.lock`.
- **Works with raw arrays or `chuks_polars` DataFrames** via a fluent builder.
- **Self-contained HTML export** via `toHtml()` for offline viewing or static reports.

## Install

```bash
chuks add @chuks/viz
```

Or vendor manually under `chuks_packages/@chuks/viz/`.

## Quick start

### From parallel arrays

```chuks
import { Chart } from "pkg/@chuks/viz"

Chart.bar(
    ["Manhattan", "Brooklyn", "Queens", "Bronx", "Staten Island"],
    [21661.0, 20104.0, 5666.0, 1091.0, 373.0],
    "Listings by NYC borough"
).display()
```

### From a chuks_polars DataFrame

```chuks
import { Polars, DataFrame } from "pkg/@chuks/polars"
import { Chart } from "pkg/@chuks/viz"

const pl = new Polars()
const df = pl.readCsv("./data/airbnb.csv")
const g  = df.groupBy("neighbourhood_group", "id:count")
             .sortBy("id_count", "1")

Chart.fromDataFrame(g)
     .mark("bar")
     .x("neighbourhood_group", "nominal")
     .y("id_count", "quantitative")
     .title("Listings by NYC borough")
     .colorScheme("viridis")
     .size(600, 400)
     .display()
```

## Chart types

All static helpers return a `Chart` you can further customize before calling `.display()`.

| Helper                                        | Use case                                    |
| --------------------------------------------- | ------------------------------------------- |
| `Chart.bar(labels, values, title)`            | Categorical comparisons                     |
| `Chart.line(xs, ys, title, xType)`            | Trends over time / continuous x             |
| `Chart.area(xs, ys, title, xType)`            | Cumulative / filled trend                   |
| `Chart.scatter(xs, ys, title)`                | Correlation / distribution of two variables |
| `Chart.hist(values, title, bins)`             | Distribution of one numeric variable        |
| `Chart.density(values, title)`                | Smoothed KDE distribution                   |
| `Chart.pie(labels, values, title)`            | Part-of-whole (use sparingly)               |
| `Chart.boxplot(groups, values, title)`        | Quartile distribution, optionally grouped   |
| `Chart.heatmap(xs, ys, values, title)`        | 2D categorical-by-categorical magnitude     |
| `new Chart().mark(kind).fromDataFrame(df)...` | Any Vega-Lite mark, fully custom            |

`mark()` accepts every Vega-Lite mark type: `"bar"`, `"line"`, `"area"`, `"point"`, `"circle"`, `"square"`, `"tick"`, `"rect"`, `"rule"`, `"arc"`, `"boxplot"`, plus internal aliases `"hist"`/`"histogram"`/`"scatter"`/`"density"`.

## Fluent builder

```chuks
const c = new Chart()
    .mark("point")
    .x("price", "quantitative")
    .y("reviews", "quantitative")
    .color("neighbourhood_group", "nominal")
    .sizeBy("nights", "quantitative")
    .colorScheme("category10")
    .title("Price vs reviews by borough")
    .size(700, 450)
    .tooltip(true)
    .interactive(true)
    .data(rows, ["price", "reviews", "neighbourhood_group", "nights"])

c.display()
```

| Method                        | Purpose                                                                                      |
| ----------------------------- | -------------------------------------------------------------------------------------------- |
| `.mark(kind)`                 | Vega-Lite mark name.                                                                         |
| `.x(field, type)` / `.y(...)` | Bind a column to the x/y channel. Type: `nominal` / `ordinal` / `quantitative` / `temporal`. |
| `.xTitle(t)` / `.yTitle(t)`   | Override the axis label.                                                                     |
| `.color(field, type)`         | Color encoding.                                                                              |
| `.sizeBy(field, type)`        | Size encoding (scatter / bubble).                                                            |
| `.colorScheme(name)`          | Any Vega scheme: `viridis`, `magma`, `plasma`, `category10`, `blues`, `reds`, `tableau10`, … |
| `.title(t)`                   | Chart title.                                                                                 |
| `.size(w, h)`                 | Pixel width / height. Pass `0, 0` for responsive (`width: "container"`).                     |
| `.tooltip(on)`                | Show all-column tooltip on hover (default `true`).                                           |
| `.interactive(on)`            | Enable pan/zoom for continuous axes (default `true`).                                        |
| `.binX(maxBins)`              | Bin the x channel (histograms).                                                              |
| `.aggregateY(op)`             | Aggregate y values: `mean`, `sum`, `min`, `max`, `count`, `median`, `stdev`, `variance`.     |
| `.data(rows, columns)`        | Provide rows directly (array of objects).                                                    |

## Output paths

| Call              | Returns     | When to use                                                  |
| ----------------- | ----------- | ------------------------------------------------------------ |
| `chart.display()` | `void`      | Inside the Chuks Jupyter kernel — renders inline.            |
| `chart.toSpec()`  | JSON string | Embed in your own HTML, send over the wire, or save to disk. |
| `chart.toHtml()`  | HTML string | Self-contained page (loads vega-embed from CDN).             |

Outside the kernel, `display()` prints a harmless marker line (`\u001d__CHUKS_MIME__…`) to stdout. Inside the kernel, that marker is intercepted and forwarded as an IOPub `display_data` message.

## How the MIME marker works

`chuks_viz` does not call any kernel-specific API. It writes one line to stdout in this format:

```text
<U+001D>__CHUKS_MIME__{"application/vnd.vegalite.v5+json": {...spec...}, "text/html": "...", "text/plain": "..."}
```

The [Chuks Jupyter kernel](https://chuks.org/ai-data/jupyter) parses any line starting with the marker and emits a real Jupyter `display_data` message containing every MIME type in the bundle. Outside the kernel, the line is just noise in your terminal.

This means the same `chart.display()` call works in:

- VS Code notebooks (the Chuks kernel) — renders inline.
- Classic Jupyter, JupyterLab — renders inline.
- nbviewer / GitHub notebook preview — renders via the HTML fallback in the bundle.
- A terminal script — prints one marker line you can ignore.

## Bridging to chuks_polars

`Chart.fromDataFrame(df)` accepts any object that exposes:

```chuks
columns(): []string
height(): int
get(col: string, row: int): string
```

That matches `chuks_polars`'s `DataFrame` exactly. Cells are auto-coerced: numeric strings become floats, `"true"`/`"false"` become bools, empty strings become nulls, everything else stays as a string.

```chuks
const c = Chart.fromDataFrame(df)
    .mark("line")
    .x("date", "temporal")
    .y("price", "quantitative")
    .color("symbol", "nominal")
```

## Saving to disk

```chuks
import { fs } from "std/fs"
import { Chart } from "pkg/chuks_viz"

const c = Chart.scatter(xs, ys, "Price vs reviews")
fs.writeFile("chart.html", c.toHtml())
```

Open the resulting file in any browser — vega-embed is loaded from a CDN.

## Why Vega-Lite?

| Compared to     | Why we picked Vega-Lite                                        |
| --------------- | -------------------------------------------------------------- |
| Chart.js / D3   | Declarative spec, not imperative drawing code.                 |
| matplotlib PNGs | Real interactivity (zoom, pan, tooltips) and crisp at any DPI. |
| Plotly          | Tiny spec, no proprietary runtime, BSD-licensed.               |
| Custom HTML     | First-class native support in VS Code's notebook renderer.     |

## License

MIT.
