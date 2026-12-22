# Report parts

The page skeleton and the building blocks. Use the class names exactly: the stylesheet depends on them.

**How to build it well.** The report is one HTML file. Calculate every figure and every chart point from
the user's exports, never by eye, and use your calculation tools for it if you have them. Build the report
section by section with the recipes below. Hand over only the finished files, not your working files.

Replace every marker in double braces. Write special characters in client text, such as the ampersand and
angle brackets, so that they show correctly on a web page. Set `lang`, and `dir="rtl"` for a
right-to-left language.

## Skeleton

```html
<!DOCTYPE html>
<html lang="en" dir="ltr"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>{{Client}}: SEO report, {{Month Year}}</title><style>{{stylesheet}}</style></head>
<body><div class="progress"></div>
<header class="cover"><div class="wrap">
  <div class="ctop"><div class="agency">{{agency name, or <img src="data:..." alt="Agency name">}}</div><div>{{Month Year}}</div></div>
  <div class="cmain">
    <div><p class="what">SEO report</p><h1>{{Client}}</h1><p class="meta">{{website}}<br>{{What the business is and where. Month number together, if known.}}</p></div>
    <div class="verdict">{{dial}}<p class="state">{{On track}}</p><dl>
      <div><dt>Results</dt><dd>{{Up. 56 quote requests, from 45 in October.}}</dd></div>
      <div><dt>Search</dt><dd>{{...}}</dd></div><div><dt>Work</dt><dd>{{...}}</dd></div></dl></div>
  </div>
  <div class="band"><!-- exactly five, or change the column count -->
    <div><div class="name">{{Quote requests}}</div><div class="big">{{56}}</div><div class="chg">{{+24% on October}}</div>{{small trend line}}</div>
  </div>
</div></header>
<nav class="nav" aria-label="Report sections"><div class="wrap"><a href="#summary">Summary</a>{{one link per section}}</div></nav>
<main class="wrap">{{sections}}</main>
<footer><div class="wrap"><div class="agency">{{agency}}</div><p>{{sources and exact dates}}</p><p>{{what cannot be compared, and why}}</p></div></footer>
</body></html>
```

## Section, figures and summary cards

```html
<section class="sec" id="{{id}}"><p class="topic">{{Topic}}</p><h2>{{The finding}}</h2><p class="lead">{{One to three sentences}}</p>{{evidence}}</section>

<div class="three">
  <div class="card sum g"><h3>What went well</h3><div class="big">{{56}}</div><p>{{...}}</p></div>
  <div class="card sum b"><h3>What needs attention</h3><div class="big">{{-155}}</div><p>{{...}}</p></div>
  <div class="card sum n"><h3>What we do next</h3><div class="big">{{Costs guide}}</div><p>{{...}}</p></div>
</div>

<div class="figs"><div class="fig"><div class="name">{{Clicks from Google}}</div><div class="big">{{1,174}}</div><span class="chg down">{{-7%}}</span><div class="from">{{1,262 in October, 1,048 a year ago}}</div></div></div>
```

Change labels: `chg up` for good news, `chg down` for bad news, `chg flat` for no change. Use a real minus
sign. For the average place write words, "3.3 better" or "1.2 worse", because a lower place is better and a
plus or minus sign confuses people.

`<div class="two">` puts two cards side by side. Add `keep` to a card that must not be split in print.

## Table

`r` aligns figures, and only figures: names, page addresses, types and sentences stay on the left, without
`r`. `hide` drops a less important column on phones: keep at most four visible there. `now`
marks the current month or the client's own row.

```html
<div class="card keep"><h3>{{Title}}</h3><div class="tw"><table>
<thead><tr><th>Page</th><th class="r">Clicks</th><th class="r">Change</th><th class="r hide">Times shown</th></tr></thead>
<tbody><tr><td><span class="path">{{/shaker-kitchens/}}</span></td><td class="r">{{241}}</td><td class="r"><span class="chg up">{{+73}}</span></td><td class="r hide">{{11,890}}</td></tr></tbody>
</table></div></div>
```

## Reasons, work and plan

```html
<div class="card"><div class="why"><div class="big up">{{+73}}</div><div><h3>{{Shaker kitchens}}</h3><p>{{Reason with its evidence}}</p><p class="sure">How sure we are: {{clear, likely or not known yet}}.</p></div></div></div>

<div class="card"><ul class="items"><li><h3>{{Job}}</h3><span class="seal">Checked on the site</span><p>{{Why it helps}}</p><p class="small path">{{page address}}</p></li></ul></div>
<div class="card need"><h3>We need one thing from you</h3><p>{{What, by when, and what it makes possible}}</p></div>

<div class="card"><ol class="plan"><li><div><h3>{{Job}}</h3><p>{{Reason from this report}}</p></div></li></ol></div>
```

Category and owner go in a small line: `<p class="small"><span class="tag">Content</span>Our job</p>`. In the
work list the tag stands before the page address. Categories: Content, On-page, Technical, Local, Links.

Milestones:

```html
<div class="mil"><div><span class="place">{{4}}</span><b>{{shaker kitchens leeds}}</b><p class="small">{{Entered the top 5. Was 8.}}</p></div></div>
```

`<div class="three">` puts three small cards side by side, for example the three link breakdowns.

The label is `seal` for "Checked on the site", `seal word` for "Done by our team" and `seal wait` for "In
progress".

## Charts

General rules: every scale starts at zero, except the step chart, which says so. The top of the scale is a
round number just above the highest value. Colors come from the stylesheet variables. Give each chart an
`aria-label` that says what it shows. Percentages keep their sign on the scale (2%).
On tables, last month's figure goes in its own column or a change label, never in brackets after the figure,
because that breaks over two lines on a phone. Scale labels have at most five
characters, so write 80k and not 80,000, and 1.5% and not 1.50%. When two trend charts stand side by side,
draw the first in the brand color and the second in the accent color. Look at every chart once before handing
over.

**Trend line** (half width, `viewBox="0 0 480 262"`). Drawing area x 54 to 464, y 34 (top) to 230 (zero).
Point i of N: x = 80 + i x 358 / (N - 1), y = 230 - 196 x value / top. Five grid lines. With more than
eight months, write every second month name, counting back from the last. Label the values of the first and
last point only, plus the one before last when there are six points or fewer. Put the last label below its
point (26 lower) when the line falls into it, otherwise 13 above.

```html
<svg class="chart" viewBox="0 0 480 262" role="img" aria-label="{{...}}">
  <line class="grid" x1="54" x2="464" y1="230" y2="230"/><text x="46" y="234" text-anchor="end">0</text><!-- five of these -->
  <polygon fill="var(--brand)" opacity=".12" points="{{first x}},230 {{points}} {{last x}},230"/>
  <polyline fill="none" stroke="var(--brand)" stroke-width="3.5" stroke-linejoin="round" stroke-linecap="round" points="{{points}}"/>
  <text x="{{x}}" y="251" text-anchor="middle">Nov</text>
  <circle cx="{{x}}" cy="{{y}}" r="5.5" fill="#fff" stroke="var(--brand)" stroke-width="3"/><text class="val" x="{{x}}" y="{{y - 13}}" text-anchor="end">1,174</text>
</svg>
```

**Results by month** (full width, `class="chart cols"`, `viewBox="0 0 760 262"`). Drawing area x 54 to 744,
same heights. Each month has a slot of 690 / N; the column is 64% of the slot, centered. The lower part is
search in the brand color, the upper part is everything else in the lighter tint that the legend below uses.
Write every month name, because the
columns are wide enough. The total stands 7 above the column. Put both parts of a column in `<g class="rise">`. Above the chart:

```html
<p class="legend"><span><i style="background:var(--brand)"></i>From search</span><span><i style="background:color-mix(in srgb,var(--brand) 32%,#fff)"></i>From everywhere else</span></p>
```

**Step chart** (`class="chart big-m"`, `viewBox="0 0 760 312"`, inside `<div class="tw">`). First column: last
month. Last column: this month, both in the brand color. Between them the steps, gains first and losses after,
each starting where the one before it ended: the good color up, the bad color down, with a dashed line joining
each column to the next. Base line y 266, highest point y 40. The scale starts at a round number well below
the lowest step. Columns are 76% of a slot of 740 / N, starting at x 10. Values stand 9 above each column,
names at y 286 and 303 on two lines. Under it: `<p class="small phone">Slide the chart sideways to see
{{month}}.</p>` and `<p class="small">The columns do not start at zero, so that the changes are easy to
see.</p>`

**Bars that compare two months.** One bar instead of two for shares or for competitors, where the client's bar
is in the brand color and the others are `#aab4c3`:

```html
<div class="hb"><span>Places 1 to 3</span><span class="track"><i class="grow" style="width:{{36}}%;background:var(--brand)"></i><i class="grow" style="width:{{21}}%;background:color-mix(in srgb,var(--brand) 30%,#fff)"></i></span><b>{{10}}</b></div>
```

**Small trend line on the cover:** `viewBox="0 0 204 36"`. Lowest value at y 32, highest at y 5, x from 2 to
198. It shows the shape only.

```html
<svg viewBox="0 0 204 36" preserveAspectRatio="none" aria-hidden="true"><polyline fill="none" stroke="rgba(255,255,255,.9)" stroke-width="2" vector-effect="non-scaling-stroke" points="{{points}}"/></svg>
```

**Status dial.** Only the needle changes. The drawing below shows On track. For the other two, change the
end point of the needle and the starting angle of its movement:

| Status | End point, x2 and y2 | Starting angle |
|---|---|---|
| On track | 229.3 and 103.2 | -149deg |
| Keep an eye on it | 150 and 58 | -90deg |
| Needs action | 70.7 and 103.2 | -31deg |

```html
<svg viewBox="0 0 300 172" role="img" aria-label="Status: on track"><path d="M40.0,150.0 A110,110 0 0 1 92.5,56.2" fill="none" stroke="#ef5a68" stroke-width="18"/>
  <path d="M97.0,53.6 A110,110 0 0 1 203.0,53.6" fill="none" stroke="#f0b13c" stroke-width="18"/>
  <path d="M207.5,56.2 A110,110 0 0 1 260.0,150.0" fill="none" stroke="#3ecf9a" stroke-width="18"/>
  <g class="needle" style="--back:-149deg"><line x1="150" y1="150" x2="229.2" y2="103.2" stroke="#fff" stroke-width="5" stroke-linecap="round"/>
  </g><circle cx="150" cy="150" r="10" fill="#fff"/>
  </svg>
```
