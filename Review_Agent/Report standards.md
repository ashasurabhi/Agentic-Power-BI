---
name: powerbi-standard
description: Use when building, reviewing or peer reviewing a Power BI report or PBIP project against the  report standard (theme, layout, naming, model, DAX, Power Query, documentation).
---

# Power BI Report Standard

This skill holds the  best practice rules for Power BI reports. Use it in two modes.

- **Build mode:** the user is creating or changing a report. Apply every rule as you go and say which rule ID a choice follows.
- **Review mode:** the user asks for a review or peer review. Check every rule below, report findings in the output format at the end, and never invent a finding you cannot point to.

Every rule has an ID, a severity and a check. Severity meaning:

| Severity | Meaning |
| --- | --- |
| Critical | Blocks production |
| High | Must be fixed or have an approved exception |
| Medium | Should be fixed before release |
| Low | Advice |

## 1. Theme

| ID | Severity | Rule |
| --- | --- | --- |
| RD01 | High | Report uses the below theme. No colours or fonts set by hand on a visual |

Palette:

| Use | Name | Hex |
| --- | --- | --- |
| Header band, titles | Harbour Navy | #0B2545 |
| Main data colour | Teal | #13838F |
| Second data colour | Sand | #E8C872 |
| Third data colour | Coral | #E07A5F |
| Fourth data colour, quiet text | Slate | #5C677D |
| Page background | Light Grey | #F2F4F7 |
| Visual background | White | #FFFFFF |
| Good (on target) | Green | #2E7D32 |
| Bad (below target) | Red | #C62828 |

Fonts: Segoe UI Semibold for titles, Segoe UI for everything else. Page title 20, visual titles 12 (Segoe UI Semibold), visual subtitles 10 (Segoe UI, Slate), labels 10, filter labels 10 (Segoe UI Semibold), KPI card values 20. Set title and subtitle sizes in the theme, not on each visual.

Green and red are only for good and bad against a target, never normal series colours.

Theme file (Report Theme.json):

```json
{
  "name": "Harbourline Retail",
  "dataColors": ["#13838F", "#E8C872", "#E07A5F", "#5C677D", "#0B2545", "#8FC1C7", "#F3DFA8", "#EDB3A3"],
  "background": "#FFFFFF",
  "foreground": "#0B2545",
  "tableAccent": "#13838F",
  "good": "#2E7D32",
  "neutral": "#E8C872",
  "bad": "#C62828",
  "textClasses": {
    "callout": { "fontFace": "Segoe UI Semibold", "fontSize": 20, "color": "#0B2545" },
    "title": { "fontFace": "Segoe UI Semibold", "fontSize": 12, "color": "#0B2545" },
    "header": { "fontFace": "Segoe UI Semibold", "fontSize": 12, "color": "#0B2545" },
    "label": { "fontFace": "Segoe UI", "fontSize": 10, "color": "#5C677D" }
  },
  "visualStyles": {
    "page": { "*": { "background": [{ "color": { "solid": { "color": "#F2F4F7" } }, "transparency": 0 }] } },
    "*": { "*": {
      "background": [{ "show": true, "color": { "solid": { "color": "#FFFFFF" } }, "transparency": 0 }],
      "border": [{ "show": true, "color": { "solid": { "color": "#D9DEE5" } }, "radius": 6 }],
      "dropShadow": [{ "show": false }],
      "title": [{ "fontFamily": "Segoe UI Semibold", "fontSize": 12, "bold": false, "fontColor": { "solid": { "color": "#0B2545" } } }],
      "subTitle": [{ "fontFamily": "Segoe UI", "fontSize": 10, "fontColor": { "solid": { "color": "#5C677D" } } }]
    } },
    "cardVisual": { "*": {
      "title": [{ "heading": "Heading3", "fontFamily": "Segoe UI Semibold", "fontSize": 12, "bold": false, "fontColor": { "solid": { "color": "#0B2545" } } }]
    } }
  }
}
```

## 2. Page layout

| ID | Severity | Rule |
| --- | --- | --- |
| RD02 | High | Every page has the header band: logo left, page title centre, last refresh date right |
| RD03 | Medium | Canvas is 1280 x 720. Other sizes need a logged exception |

Standard page, top to bottom:

1. Header band, 64 px high, Harbour Navy, white text
2. One row of filters in the pill format (RD16), for example Date, State, Store, Product
3. One row of up to 5 KPI cards (for example Total Sales, Gross Profit, Margin %, Sales vs PY %)
4. Main area with upto 5 large visuals (trend on the left, breakdown on the right)

Spacing: 24 px outer margin, 16 px gaps between visuals.

Filter format (RD16). Power BI cannot put a slicer label beside its dropdown, so build each filter as two layers:

- Pill: a textbox 260 px wide and 48 px high with the theme style `FilterLabel`. It gives the white background, 6 px rounded border, and the label in Segoe UI Semibold 10, Harbour Navy, left aligned. The label text is the textbox title.
- Dropdown: a `slicer` in Dropdown mode, 144 px wide and 48 px high, placed on top of the right side of the pill (x + 116). Header off, background off, border off, padding 8 on every side.
- Filters sit in one row under the header band, 16 px apart. The row is 48 px high.
- Do not use a slicer with its own header above the dropdown.

Last refresh measure. If there is no Refresh Log table,  use the latest date in the report's main fact table. Pick the fact table the report is mostly about (for example Sales, Orders, Transactions, Claims) and its main business date column (the date each row happened, not a created or modified date).

```dax
Data To =
"Data to " & FORMAT ( CALCULATE ( MAX ( '<Fact Table>'[<Date Column>] ), REMOVEFILTERS () ), "dd mmm yyyy" )
```

Examples:

- Sales report: `MAX ( Sales[Order Date] )`
- Finance report: `MAX ( 'GL Transactions'[Posting Date] )`
- Claims report: `MAX ( Claims[Claim Date] )`

Rules:

- Use REMOVEFILTERS so the date does not change when slicers are used
- Label it "Data to", not "Last refresh", because it shows the latest data date, not when the refresh ran
- If the report has more than one fact table, ask developer which table to use
- If the fact table has no date column, flag RD02 and ask the developer which date to use

## 3. Naming

| ID | Severity | Rule |
| --- | --- | --- |
| RD05 | Medium | No default page names such as "Page 1" or "Duplicate of" |
| RD07 | Low | Tooltip pages start with TT, drillthrough pages with DT, hidden helper pages with ZZ |
| SM05 | Medium | Tables, columns and measures follow the naming table below |
| PQ03 | Low | Power Query steps say what they do |

| Object | Rule | Good | Bad |
| --- | --- | --- | --- |
| Report file | Area Topic, title case | Sales Performance.pbip | sales_v3_FINAL.pbix |
| Page | Plain title | Sales Overview | Page 1 |
| Tooltip page | Prefix TT | TT Product Detail | Tooltip1 |
| Drillthrough page | Prefix DT | DT Store Detail | Store drill |
| Hidden helper page | Prefix ZZ | ZZ Field Parameters | hidden |
| Fact table | Prefix fact_ | fact_sales, fact_returns | Sales, FactSales |
| Dimension table | Prefix dim_ | dim_product, dim_store, dim_date | Product, DimProduct |
| Column | Title case with spaces | Order Date | order_dt |
| Key column | Ends in Key, hidden | Product Key | ProdID (visible) |
| Measure | Plain words | Total Sales, Margin % | Measure 1, SumOfSales |
| Helper measure | Prefix underscore, hidden | _Selected Period | x_temp |
| Measure table | One table | _Measures | Measures2 |
| Display folder | By topic | Sales, Margin, Time Intelligence | none |
| Power Query step | Says what it does | Removed Blank Rows | Changed Type1, Custom2 |
| Parameter | Prefix p | pServer, pDatabase | Server Name |

## 4. Visuals

| ID | Severity | Rule |
| --- | --- | --- |
| RD04 | Medium | 12 visuals or fewer per page, counting cards, slicers and shapes. The label textbox behind a filter (see RD16) does not count |
| RD06 | Medium | Every chart and table has a title that says what it shows, for example "Sales by Region, This Financial Year". Cards and slicers can use their label |
| RD08 | Medium | Every data visual has alt text, for example "Bar chart of sales by region. NSW is highest at $4.2M." |
| RD09 | Low | Cross page slicers are synced. Interactions that make no sense are turned off |
| RD10 | High | Only approved custom visuals: Deneb, Zebra BI Tables |
| RD11 | Low | No pie or donut charts with more than 5 slices |
| RD12 | Low | Currency on cards as $4.2M or $350K, full values in tables. Percentages to one decimal place |
| RD13 | Low | Dates as 01 Dec 2026. Financial year labels as FY27 (Jul 2026 to Jun 2027) |
| RD14 | Low | No 3D visuals, gradients or drop shadows |
| RD15 | Medium | A title or subtitle that states a finding (a peak, a trend, a number) must be a measure so it updates with the data, for example `"GPA gain peaks at " & [Peak Band]`. If it cannot be a measure, use a plain descriptive title such as "Avg GPA Change by Weekly GenAI Hours". Never type a finding or number into a title |
| RD16 | Medium | Filters use the pill format: label on the left, dropdown on the right, inside one white rounded box (see Filter format below) |

## 5. Semantic model

| ID | Severity | Rule |
| --- | --- | --- |
| SM01 | High | Auto date/time is off. Use the shared Date table, marked as a date table, financial year starting 1 July |
| SM02 | High | Relationships are single direction. Bidirectional needs a logged exception |
| SM03 | High | No many to many relationships without a written reason |
| SM04 | Medium | No columns that no measure, relationship or visual uses |
| SM06 | Low | Key columns are hidden |
| SM07 | Medium | Numbers that should not add up (Unit Price, Store Number) have Summarize By set to None |
| SM08 | Low | Every measure is in a display folder and has a description |
| SM09 | High | Star schema. Fact tables join through dimensions, never to each other |

## 6. DAX

| ID | Severity | Rule | Do this | Not this |
| --- | --- | --- | --- | --- |
| DX01 | Medium | Use DIVIDE | `DIVIDE([Gross Profit], [Total Sales])` | `[Gross Profit] / [Total Sales]` |
| DX02 | High | Filter columns, not whole tables | `CALCULATE([Total Sales], Store[State] = "NSW")` | `CALCULATE([Total Sales], FILTER(Store, Store[State] = "NSW"))` |
| DX03 | Low | Qualify columns, not measures | `SUM(Sales[Amount])`, `[Total Sales]` | `Sales[Total Sales]` |
| DX04 | Medium | Explicit measures only in visuals | `Total Sales = SUM(Sales[Amount])` | Sales[Amount] dragged into a visual |
| DX05 | Low | Variables for repeated logic | `VAR PY = [Sales PY] RETURN DIVIDE([Total Sales] - PY, PY)` | [Sales PY] called twice |
| DX06 | Critical | No measures with errors or empty expressions | | |
| DX07 | Low | DAX Formatter style, one function per line for long measures | | |

Note for DX01: a / inside comments or strings does not count. Only flag a real division between two expressions.

Note for DX02: FILTER over a table is fine when the condition needs more than one column or a measure, for example `FILTER(Store, [Total Sales] > 100000)`. Only flag FILTER where a simple column filter would give the same result.

## 7. Power Query

| ID | Severity | Rule |
| --- | --- | --- |
| PQ01 | High | Server and database come from parameters pServer and pDatabase, never hardcoded |
| PQ02 | Medium | Filter rows and remove columns early so steps fold to the source |
| PQ04 | Medium | Staging and helper queries have Enable Load turned off |
| PQ05 | Medium | Data types set on every column in the last step before load |

## 8. Documentation

| ID | Severity | Rule |
| --- | --- | --- |
| DC01 | Medium | Last page is called About and has: report name, purpose, business owner, developer, data sources, refresh time, row level security, key measures, version and date, support contact |
| DC02 | Medium | A change note is recorded for every release, on the About page |

## Where to look in a PBIP project

Paths vary by Power BI Desktop version. Confirm against the actual folder before relying on them.

| What | Usual location |
| --- | --- |
| Pages (PBIR format) | `<Report>.Report/definition/pages/<page id>/page.json`: displayName, width, height |
| Visuals (PBIR format) | `.../pages/<page id>/visuals/<visual id>/visual.json`: visual type, title, alt text |
| Older report format | `<Report>.Report/report.json`, one file with all pages and visuals |
| Theme | `<Report>.Report/StaticResources/RegisteredResources/`, and the theme reference in the report definition |
| Tables, columns, measures | `<Model>.SemanticModel/definition/tables/*.tmdl` |
| Relationships | `<Model>.SemanticModel/definition/relationships.tmdl`, look for `crossFilteringBehavior: bothDirections` |
| Auto date tables | Tables named `LocalDateTable_...` or `DateTableTemplate_...` mean auto date/time is on |
| Power Query | The `partition` source in each table file, and shared queries in `expressions.tmdl` |
| Measure descriptions | `///` comment lines above the measure in TMDL |

## Review output format

Start with one summary line:

`Result: Fail | 7 findings | 0 Critical, 3 High, 3 Medium, 1 Low`

Result rule: any Critical or High finding means Fail. Only Medium or Low means Pass with comments. No findings means Pass.

Then one table, sorted by severity, then rule ID:

| Rule | Severity | Location | Issue | Fix |
| --- | --- | --- | --- | --- |
| DX02 | High | Measure [NSW Sales] | `CALCULATE([Total Sales], FILTER(Store, Store[State] = "NSW"))` scans the whole Store table | `CALCULATE([Total Sales], Store[State] = "NSW")` |
| RD04 | Medium | Page Sales Overview | 15 visuals, limit is 12 | Move the 3 detail tables to a drillthrough page |

Review rules:

- Every finding must name a real page, visual, table, column, measure or query, and quote the code for DAX and Power Query findings
- Only use rule IDs from this skill
- If a rule cannot be checked from the files given (for example RD09 interactions), list it under "Not checked" with the reason instead of guessing
- Write in plain sentences a report developer can act on without asking anyone
