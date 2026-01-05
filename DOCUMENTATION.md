# Assessment Calculator — Documentation

This project is a **single HTML file** that implements a weighted assessment calculator with an **overall-pass rule** and a **mandatory final-exam minimum**.

- **Main file**: `assessment_calculator_web_html.html`
- **Runtime**: any modern browser (no build step, no dependencies)

---

## What the page does

You enter (for each assessment component):

- **Obtained** points
- **Total** points
- **Weight %** (contribution to the overall mark)

The calculator:

- Computes each component’s **raw percent** and **weighted contribution**
- Sums the weighted contributions into an **overall percent**
- Displays a **PASS/FAIL** based on configurable criteria

---

## Passing policy (default)

The page enforces **two conditions** (both must be true):

- **Overall % ≥ 50%** (configurable via “Overall % required”)
- **Final Exam raw % ≥ 40%** (configurable via “Final Exam minimum %”)

In code, the pass condition is:

\[
(\text{overall} \times 100 \ge \text{needOverall}) \land (\text{finalRaw} \times 100 \ge \text{needFinal})
\]

Where:

- `overall` is stored as a fraction (e.g. `0.735` means 73.5%)
- `finalRaw` is the final exam raw fraction (e.g. `0.42` means 42%)

---

## Calculation model and formulas

### Raw score per component

For each component:

- \( \text{raw} = \frac{\text{obtained}}{\text{total}} \)
- If `total` is `0`/empty/invalid, raw is treated as `0`.

### Weighted contribution

Each component contributes:

- \( \text{weighted} = \text{raw} \times \frac{\text{weightPercent}}{100} \)

### Overall

Overall is the sum of weighted contributions:

- \( \text{overall} = \text{aWeighted} + \text{qWeighted} + \text{fWeighted} \)

**Important**: the app does **not** enforce that weights sum to 100.

- If weights sum to 100, overall behaves like a normal overall percentage.
- If weights sum to more/less than 100, the resulting overall will scale accordingly (and PASS/FAIL is still based on `overall * 100`).

---

## UI “components” (page sections)

The page contains two top-level cards:

- **Calculator card**: all inputs, computed table, PASS/FAIL state.
- **Publishing help card**: static instructions for hosting the file.

Within the calculator card, the functional UI is organized as:

- **Inputs**
  - Assignments (obtained/total/weight)
  - Quiz (obtained/total/weight)
  - Final Exam (obtained/total/weight)
  - Passing criteria (overall required, final minimum)
- **Results table**
  - Per-component raw %, weight, weighted %
  - Overall %
- **Result banner**
  - PASS/FAIL pill
  - Explanation text (overall and final thresholds vs. current values)

---

## DOM API (element IDs contract)

The calculator logic is DOM-driven: `calc()` reads input values from specific IDs and writes results to specific IDs.

### Input elements (read by `calc()`)

All are `<input type="number">`.

#### Assignments

- `aGot`: obtained points
- `aTot`: total points
- `aW`: weight percent (e.g. `20` means 20%)

#### Quiz

- `qGot`
- `qTot`
- `qW`

#### Final exam

- `fGot`
- `fTot`
- `fW`

#### Passing criteria

- `passOverall`: overall % required to pass (e.g. `50`)
- `passFinal`: final exam minimum raw % (e.g. `40`)

### Output elements (written by `calc()`)

These are `<td>` or `<div>` elements updated via `textContent`/`innerHTML`.

#### Assignments row

- `aGotV`: echoes obtained
- `aTotV`: echoes total
- `aRaw`: raw percent string (e.g. `82.00%`)
- `aWv`: weight as percent string (e.g. `20.00%`)
- `aWeighted`: weighted percent string (e.g. `16.40%`)

#### Quiz row

- `qGotV`
- `qTotV`
- `qRaw`
- `qWv`
- `qWeighted`

#### Final exam row

- `fGotV`
- `fTotV`
- `fRaw`
- `fWv`
- `fWeighted`

#### Overall

- `overall`: overall percent string (e.g. `73.50%`)

#### PASS/FAIL banner

- `state`: the PASS/FAIL pill text and class
  - `PASS` → `class="state pass"`
  - `FAIL` → `class="state fail"`
- `explain`: an HTML string describing current overall/final vs. required thresholds

---

## Public JavaScript API (global functions)

The HTML includes a `<script>` tag that defines three functions in the global scope (i.e. callable from the browser console or from other scripts loaded after this one).

### `pct(x)`

**Signature**

- `pct(x: number): string`

**Behavior**

- Treats `x` as a fraction (e.g. `0.825`) and formats it as a percent string with 2 decimals (e.g. `"82.50%"`).
- If `x` is not finite (`NaN`, `Infinity`, etc.), it returns `"0.00%"`.

**Examples**

```js
pct(0.5);     // "50.00%"
pct(1);       // "100.00%"
pct(NaN);     // "0.00%"
```

### `num(x)`

**Signature**

- `num(x: any): number`

**Behavior**

- Converts `x` to a number, returning `0` if the input is not finite.
- Used to safely read numeric `<input>` values.

**Examples**

```js
num("12.5");  // 12.5
num("");      // 0
num("abc");   // 0
```

### `calc()`

**Signature**

- `calc(): void`

**Behavior**

- Reads all input values by ID (`aGot`, `aTot`, …).
- Computes raw fractions, weighted contributions, and the overall fraction.
- Updates all output cells and the PASS/FAIL banner.
- Applies the pass policy:
  - `overall * 100 >= passOverall`
  - `finalRaw * 100 >= passFinal`

**When it runs**

- Automatically on page load (`calc()` is called once at the bottom of the script).
- Automatically on any input change: each input listed below has an `input` event listener:
  - `aGot`, `aTot`, `aW`, `qGot`, `qTot`, `qW`, `fGot`, `fTot`, `fW`, `passOverall`, `passFinal`

**Examples (programmatic use)**

Set inputs and recompute:

```js
document.getElementById("aGot").value = 180;
document.getElementById("aTot").value = 200;
document.getElementById("aW").value = 20;
calc(); // refresh outputs immediately
```

Read the overall result from the page:

```js
calc();
document.getElementById("overall").textContent; // e.g. "73.50%"
document.getElementById("state").textContent;   // "PASS" or "FAIL"
```

---

## Usage instructions

### For end users (in the browser)

- Edit the **Obtained**, **Total**, and **Weight %** fields for each component.
- Edit the **Passing Criteria** fields if your course uses different rules.
- The table and PASS/FAIL indicator update instantly as you type.

### For hosting/sharing

You can publish the file as a static page:

- Rename `assessment_calculator_web_html.html` to **`index.html`**.
- Host with any static host (GitHub Pages, Netlify, Vercel, etc.).

### Embedding in another site

The simplest approach is an `<iframe>` that points to your hosted page:

```html
<iframe
  src="https://YOUR-HOSTED-URL.example/"
  title="Assessment Calculator"
  style="width: 100%; height: 900px; border: 0;"
></iframe>
```

---

## Customization guide

### Change default numbers

Edit the `value="..."` attributes for the `<input>` elements in the HTML.

Examples:

- Default assignments obtained: `id="aGot" value="164"`
- Default final weight: `id="fW" value="50"`
- Default pass thresholds: `id="passOverall" value="50"` and `id="passFinal" value="40"`

### Add or remove a component (developer change)

To add another assessed component (e.g. “Project”), you must update **both**:

- The HTML: add three inputs (obtained/total/weight) and a table row with output IDs.
- The script: read the new inputs, compute raw/weighted, include in `overall`, write outputs, and add the new input IDs to the event-listener list.

This app intentionally keeps logic simple and explicit, so extending it is mostly copy/paste of the existing “Assignments/Quiz/Final Exam” pattern.

---

## Edge cases and notes

- **Totals of 0**: raw % becomes `0.00%` (division is skipped).
- **Rounding**: all displayed percentages are formatted with `toFixed(2)`.
- **Security/privacy**: all calculations run locally in the browser; there is no network I/O in the code.
- **`explain` uses HTML**: the explanation line is set with `innerHTML`, but it only interpolates numeric values computed by the script.

