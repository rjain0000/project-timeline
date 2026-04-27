# Project Timeline

A self-contained, zero-dependency HTML/JavaScript project timeline viewer. Drop two files into any folder, open in a browser — no build step, no server, no framework.

![Themes: Violet · Ocean Blue · Slate Dark · Executive Grey · Warm Amber](https://img.shields.io/badge/themes-5-blueviolet) ![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![Pure HTML/JS](https://img.shields.io/badge/stack-HTML%20%2B%20JS-orange)

![Project Timeline screenshot showing the gradient arrow chart with diamond milestones above, major dot milestones below, and the editable milestone data table](docs/screenshot.png)

---

## Files

| File | Purpose |
|---|---|
| `project-timeline.html` | The viewer — open this in your browser |
| `project-timeline.js` | Your milestone data (edit to customise) |

---

## Features

### Timeline Arrow Chart
- A horizontal gradient arrow spans the full page width, auto-scaling to fit all milestones.
- **Today line** — a red vertical marker shows the current date at a glance.
- **Month tick marks** with abbreviated labels; January ticks are bold and include the year.
- The arrow length and pixel-per-day scale are computed automatically from the data on every render and on window resize.

### Three Milestone Tiers
| Tier | `indent` value | Visual on chart | Placed |
|---|---|---|---|
| **Milestone** | `0` | Diamond ◆ | Above the arrow |
| **Major** | `1` | Large circle ● | Below the arrow |
| **Minor** | `2+` | Small circle · | On the arrow (hidden by default) |

- Labels are **staggered vertically** to prevent overlap when milestones fall close together.
- Hovering any shape opens a **tooltip** showing name, date, dependency, and notes.

### Show Minor Toggle
Click the **Show Minor** chip button to reveal or hide the minor milestones (indent ≥ 2) directly on the arrow bar. The button glows when active.

### Five Colour Themes
Click a swatch in the theme bar at the top to switch instantly:

| Swatch | Name |
|---|---|
| 🟣 | **Violet** (default) |
| 🔵 | **Ocean Blue** |
| ⚫ | **Slate Dark** |
| 🩶 | **Executive Grey** |
| 🟠 | **Warm Amber** |

All chart colours, table colours, and backgrounds switch together. The chart re-renders immediately.

### Editable Milestone Table
Below the chart is a live-editable data table listing every milestone item. **Editing any cell instantly re-renders the chart.**

| Column | Editable? | Description |
|---|---|---|
| Type | ✅ | Milestone / Major / Minor (sets indent level) |
| Name | ✅ | Label shown on the chart |
| Start Date | ✅ | Date picker |
| Effective Date | — | Auto-calculated from the dependency's end date |
| Duration (days) | ✅ | Drives the end date calculation |
| End Date | — | Auto-calculated (Start + Duration − 1) |
| Dependency | ✅ | Drop-down of all other milestone labels |
| Notes | ✅ | Free-text; shown in tooltip |
| (delete) | ✅ | 🗑 button removes the row and re-renders |

### Add Milestone
Click **+ Add Milestone** to append a new row to the table and chart, pre-filled with today's date and "New Milestone" as the name. Focus moves to the name field automatically.

### Export CSV
Click **Export CSV** to download all milestone rows as a UTF-8 CSV file. The filename is derived from the chart title. Columns exported:

```
Type, Name, Start Date, Effective Date, Duration (days), End Date, Dependency, Notes
```

### Import CSV
Click **Import CSV** and choose a `.csv` file. The file must contain at minimum `Name` and `Start Date` columns (matching the export format). On successful import, the existing milestones are replaced and the chart re-renders. Supported `Type` values: `Milestone`, `Major`, `Minor` (case-insensitive).

---

## How to Use

### Quick Start
1. Clone or download this repository.
2. Open `project-timeline.html` in any modern browser (Chrome, Edge, Firefox, Safari).
3. The chart loads automatically using the data in `project-timeline.js`.

### Customise the Data
Edit `project-timeline.js` directly. The file exports a single `GANTT_DATA` object:

```js
var GANTT_DATA = {
  "title":   "My Project Schedule",   // displayed as the page heading
  "source":  "optional source note",
  "sheet":   "optional sheet name",
  "dateMin": "2026-01-01",            // optional; auto-calculated if omitted
  "dateMax": "2027-12-31",            // optional; auto-calculated if omitted
  "items": [ /* see item schema below */ ]
};
```

#### Item Schema

```js
{
  "id":          42,            // any unique integer
  "indent":      1,             // 0 = Milestone, 1 = Major, 2+ = Minor
  "label":       "Design Freeze",
  "start":       "2026-09-01", // YYYY-MM-DD
  "end":         "2026-09-01", // YYYY-MM-DD  (same as start for a point-in-time milestone)
  "isGroup":     false,        // true makes this a collapsible group header (not plotted)
  "isMilestone": true,         // must be true to appear on the timeline arrow
  "dep":         "Kick-off",   // label of predecessor milestone (optional)
  "notes":       "Freeze all requirements before this date.",
  "effective":   "2026-08-28", // optional override for the Effective Date column
  "color":       "#E74C3C"     // optional; only used when isGroup=true
}
```

> **Tip:** Items with `isGroup: true` define section headers for the editable table but are **not drawn** on the timeline arrow. Use them to organise your data into phases.

### Use the CSV Workflow
If you prefer to manage milestones in a spreadsheet:

1. Click **Export CSV** to get the current data as a CSV.
2. Edit in Excel, Google Sheets, or any CSV editor.
3. Click **Import CSV** to load the updated file back in.

Required columns: `Name`, `Start Date`.  
Optional columns: `Type`, `Duration (days)`, `Dependency`, `Notes`.

---

## Data Tips

- **Effective Date** is driven by the dependency's end date — it updates automatically when you change the `Dependency` drop-down.
- **Duration** defaults to `1` (single day / point-in-time) if not specified.
- Multiple milestones on the same date are grouped into a single shape; hovering it shows all items in one tooltip.
- Labels that would overlap are automatically staggered to different vertical levels.

---

## Browser Support

Any modern browser that supports ES6 and SVG. No polyfills required.

| Browser | Tested |
|---|---|
| Chrome / Edge (Chromium) | ✅ |
| Firefox | ✅ |
| Safari | ✅ |

---

## License

This project is released as open source. See [LICENSE](LICENSE) for details.  
All company, product, and project names in the sample data (`project-timeline.js`) are entirely fictional and used for demonstration only.
