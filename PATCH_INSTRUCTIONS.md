# POD Health Dashboard — Patch Instructions (v4 → v6)

Apply these patches to your current working file:
`pod_health_dashboard_full_realdata_v4_clean_activity_table (1).html`

---

## Summary of Approach

| Problem | Fix | Rationale |
|---------|-----|-----------|
| **#1 Header tooltips** | Remove `class="tip"` from `#leader thead th`; add native `title=""` instead; add CSS override as safety net | Safest approach — `::after` pseudo-elements on sticky `<th>` cause z-index/paint conflicts across browsers. Native `title` tooltips are rendered by the OS compositor and never interfere with layout. |
| **#2 Sticky header overlap** | JS measures `#mainHeader.offsetHeight` on load + resize and writes `--headerH` dynamically | The only reliable way to handle wrapping filters on narrow viewports. Pure-CSS can't reference another element's computed height. |
| **#3 Legacy activity code** | Confirm activity table is the sole renderer; no stacked bar or legend code should exist | Preserves your v4 cleanup. The reference file has only `renderActivityTable()`. |
| **#4 nan% chips** | Add `safePct()` helper; use it everywhere capacity-derived percentages are shown | Catches `null`, `0`, `undefined`, and `NaN` at the source. |

---

## Step-by-Step Patches

### PATCH 1 — Disable tooltip overlays on leaderboard headers (CSS)

**Insert** this CSS block immediately after your existing `.tip:hover::after { ... }` rule:

```css
/* FIX #1: Disable tooltips on leaderboard table headers only.
   Prevents ::after pseudo-element from overlapping sticky <th> cells.
   Tooltips on KPI cards, labels, and diagnostics remain active. */
#leader thead th.tip:hover::after {
  display: none;
}
#leader thead th.tip {
  cursor: default;
}
```

### PATCH 1b — Replace `class="tip"` with `title=""` on leaderboard headers (HTML)

In your `<thead>` inside `<table id='leader'>`, **find** each `<th>` that has `class='tip' data-tip='...'` and replace with just `title='...'`.

**Find:**
```html
<th class='tip' data-tip='Relative rank across PODs'>Rank</th>
```
**Replace with:**
```html
<th title="Relative rank across PODs">Rank</th>
```

Repeat for every `<th>` in `#leader thead`. Full replacement set:

```
Find:    <th class='tip' data-tip='...'>Rank</th>
Replace: <th title="Relative rank across PODs">Rank</th>

Find:    <th class='tip' data-tip='...'>POD</th>
Replace: <th title="POD name">POD</th>

Find:    <th class='tip' data-tip='...'>Health</th>
Replace: <th title="Composite health score (0-100). Weights: Done vs Cap 18%, Alloc vs Cap 12%, Commitment 15%, Delay 15%, Flow 10%, Hygiene 10%, Burn 10%, Activity 10%">Health</th>

Find:    <th class='tip' data-tip='...'>Segment</th>
Replace: <th title="Business segment">Segment</th>

Find:    <th class='tip' data-tip='...'>Delay Impact</th>
Replace: <th title="Delay Severity score - penalises features in Major(8-20d) and Severe(>20d) buckets (weight 15%)">Delay Impact</th>

Find:    <th class='tip' data-tip='...'>Data Hygiene</th>
Replace: <th title="Data Hygiene score - checks Assigned To, Effort, Target date, Live date, Project type, Delivery owner, PMO IT owner, Created By breaches (weight 10%)">Data Hygiene</th>

Find:    <th class='tip' data-tip='...'>Burn Integrity</th>
Replace: <th title="Burn Integrity score - flags under-burn <6h, over-burn >7.5h, very high >9h, missing+>9h backfill, >30% leave overlap (weight 10%)">Burn Integrity</th>

Find:    <th class='tip' data-tip='...'>Activity Compliance</th>
Replace: <th title="Activity Compliance score - validates role-activity rules, SDM dev share 40-60%, review+sol >=10%, meetings <=50% (weight 10%)">Activity Compliance</th>
```

> **Why native `title` instead of `data-tip`?** The `title` attribute triggers the browser's native tooltip (rendered by the OS), which never creates a DOM element, never interferes with `position:sticky`, and works cross-browser without CSS.

---

### PATCH 2 — Dynamic header height measurement (JS)

**Find** your existing `--headerH:160px` declaration in `:root`:
```css
:root{...; --headerH:160px;}
```
Keep it — it serves as a sensible default before JS runs.

**Add** your `<header>` an `id` attribute if it doesn't have one:
```html
<header id="mainHeader">
```

**Insert** this JS block at the end of your `<script>`, before the closing `</script>` tag (or inside your init/DOMContentLoaded handler):

```javascript
/* FIX #2: Dynamic header height measurement.
   Measures the actual rendered header height and updates --headerH
   so sticky <th> always sits directly below it.
   Runs on load, resize, and after font loading. */
function syncHeaderHeight() {
  var header = document.getElementById("mainHeader");
  if (!header) return;
  var h = header.offsetHeight;
  document.documentElement.style.setProperty("--headerH", h + "px");
}

// Call on init
syncHeaderHeight();

// Re-measure on resize (handles wrapping filters)
window.addEventListener("resize", syncHeaderHeight);

// Re-measure after web fonts load (can shift header height)
if (document.fonts && document.fonts.ready) {
  document.fonts.ready.then(syncHeaderHeight);
}
```

---

### PATCH 3 — Ensure no legacy activity bar/legend code (JS cleanup)

**Search** your JS for any of these patterns and **delete** them if found:

```
// Patterns to search for and remove:
- "canvas" references related to activity charts
- "Legend" or "legend" related to activity mix
- "stackedBar" or "stacked-bar"
- "activityChart" or "actChart"
- drawActivity / drawActivityChart / renderActivityChart
- Any <canvas> element with activity-related ID
- .legend CSS class definitions specific to activity
```

**Keep** only `renderActivityTable(pod)` as the sole activity rendering function. Verify it produces a simple HTML `<table class="actTbl">` with:
- Rows = roles (SDM, PMO, Developer-OnRoll, Developer-OffRoll)
- Columns = activities (Req, Sol, Dev, Review, IT UAT, BIZ UAT)
- Values = rounded percentages only

Here is the canonical version of that function:

```javascript
/* Activity Mix Table (clean table: roles x activities, % only) */
function renderActivityTable(pod) {
  var d = DATA[pod];
  if (!d || !d.activity || !d.activity.mix) return '<p style="color:var(--muted)">No activity mix data.</p>';

  var mix = d.activity.mix;
  var activities = ["Req", "Sol", "Dev", "Review", "IT UAT", "BIZ UAT"];
  var roles = Object.keys(mix);

  var html = '<div style="overflow-x:auto"><table class="actTbl">';
  html += '<thead><tr><th>Role</th>';
  activities.forEach(function(a) {
    html += '<th>' + a + '</th>';
  });
  html += '</tr></thead><tbody>';

  roles.forEach(function(role) {
    html += '<tr><td>' + role + '</td>';
    activities.forEach(function(a) {
      var val = mix[role][a];
      html += '<td>' + (val != null ? Math.round(val) + "%" : "\u2014") + '</td>';
    });
    html += '</tr>';
  });

  html += '</tbody></table></div>';
  return html;
}
```

---

### PATCH 4 — Handle nan% in chips and KPI display (JS)

**Insert** this helper function near the top of your `<script>` (before any code that uses percentages):

```javascript
/* FIX #4: Safe percentage display.
   Returns "—" instead of "nan%" when capacity is null/0/undefined. */
function safePct(numerator, denominator) {
  if (denominator == null || denominator === 0 || numerator == null) return "\u2014";
  var pct = Math.round((numerator / denominator) * 100);
  if (isNaN(pct) || !isFinite(pct)) return "\u2014";
  return pct + "%";
}
```

**Then find** every place in your `selectPod()` function (or wherever diagnostics HTML is built) where you compute `Alloc` or `Done` percentages against capacity. Common patterns:

**Find:**
```javascript
Math.round(d.alloc / d.capacity * 100) + '%'
```
**Replace with:**
```javascript
safePct(d.alloc, d.capacity)
```

**Find:**
```javascript
Math.round(d.done / d.capacity * 100) + '%'
```
**Replace with:**
```javascript
safePct(d.done, d.capacity)
```

**Also find** any inline chip HTML like:
```javascript
'Alloc ' + Math.round(d.alloc/d.capacity*100) + '% / Done ' + Math.round(d.done/d.capacity*100) + '%'
```
**Replace with:**
```javascript
'Alloc ' + safePct(d.alloc, d.capacity) + ' / Done ' + safePct(d.done, d.capacity)
```

**For the capacity label itself**, guard against null:
```javascript
var capLabel = (d.capacity != null) ? d.capacity : "\u2014";
```

---

## Verification Checklist

After applying all patches, verify:

- [ ] Hovering over `#leader thead th` does NOT trigger a custom tooltip overlay
- [ ] Hovering over `#leader thead th` DOES show a native browser tooltip (from `title`)
- [ ] Table headers remain readable and never have text obscured
- [ ] Resizing the browser window causes `--headerH` to update (inspect `:root` in DevTools)
- [ ] On narrow screens where filters wrap, `<th>` sticky offset matches the actual header bottom
- [ ] Clicking a POD with `capacity: null` shows "Alloc — / Done —" chips (not "nan%")
- [ ] Activity Mix section shows a clean table (roles × activities) with percentage values
- [ ] No stacked bar chart or color legend appears anywhere
- [ ] All tooltips on KPI cards in the diagnostics panel still work normally

---

## Reference Implementation

See `pod_health_dashboard_full_realdata_v6_fixed.html` for a complete working reference
with all four fixes applied and sample DATA.
