# Report stylesheet

This is the complete design. **Copy the block into the report's `<style>` element with a copy command, not
by retyping it.** Then change only these values at the top:

- `--brand`: the agency's main color.
- `--accent`: its second color. Without one, use the main color again.
- `--on-brand`: `#ffffff`, or `#0d1526` when the main color is very light.

If the main color is so light that headings in `--brand-ink` are hard to read on white, set `--brand-ink`
to a darker shade by hand. The cover, the charts and the links all follow these values.

Nothing here loads from the internet, and the report needs no script: the movement is part of the
stylesheet, and the page is complete without it, in email previews and in print too.

```css
:root{
  --brand:#1d4ed8;            /* agency main color */
  --accent:#14b8a6;           /* agency second color, or the same as --brand */
  --on-brand:#ffffff;         /* text on the brand color: white or #0d1526 */
  --brand-ink:color-mix(in srgb,var(--brand) 82%,#0b1220);
  --deep:color-mix(in srgb,var(--brand) 24%,#070b14);
  --wash:color-mix(in srgb,var(--brand) 7%,#ffffff);
  --page:#f4f6f9;--card:#ffffff;--ink:#141c2b;--soft:#566176;--line:#e0e5ec;
  --good:#0b7a55;--good-bg:#e3f5ee;--bad:#b4232f;--bad-bg:#fcebec;--warn:#8a5a00;--warn-bg:#fdf3dd;
  --head:"Segoe UI Variable Display","SF Pro Display",-apple-system,"Segoe UI",Inter,Roboto,Helvetica,Arial,sans-serif;
  --text:"Segoe UI Variable Text","SF Pro Text",-apple-system,"Segoe UI",Inter,Roboto,Helvetica,Arial,sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;-webkit-text-size-adjust:100%}
body{font:16px/1.6 var(--text);color:var(--ink);background:var(--page);font-variant-numeric:tabular-nums}
h1,h2,h3,.big{font-family:var(--head);text-wrap:balance}
.wrap{max-width:1120px;margin:0 auto;padding:0 32px}
.progress{position:fixed;inset:0 0 auto 0;height:4px;background:var(--accent);transform-origin:left;transform:scaleX(0);z-index:9}
/* cover */
.cover{background:radial-gradient(900px 620px at 88% 8%,color-mix(in srgb,var(--accent) 42%,transparent),transparent 70%),radial-gradient(1000px 760px at 0% 100%,color-mix(in srgb,var(--brand) 62%,transparent),transparent 72%),var(--deep);color:#fff}
.cover .wrap{min-height:min(100vh,900px);display:flex;flex-direction:column}
.ctop{display:flex;justify-content:space-between;align-items:center;gap:20px;padding:30px 0;font-weight:600}
.agency{font:700 20px/1.2 var(--head)}.agency img{display:block;max-height:46px;width:auto}
.cmain{flex:1;display:grid;grid-template-columns:1.35fr 1fr;gap:56px;align-items:center;padding:36px 0 52px}
.cover h1{font-size:clamp(46px,7.2vw,92px);line-height:.98;letter-spacing:-.035em;font-weight:700}
.cover .what{font-size:20px;margin-bottom:20px;color:rgba(255,255,255,.82)}
.cover .meta{margin-top:26px;font-size:18px;color:rgba(255,255,255,.82)}
.verdict{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.2);border-radius:22px;padding:26px 28px}
.verdict svg{display:block;width:100%;max-width:300px;margin:0 auto}
.verdict .state{font:700 26px/1.2 var(--head);text-align:center;margin:2px 0 14px}
.verdict dl{display:grid;gap:10px}.verdict dl div{display:grid;grid-template-columns:74px 1fr;gap:12px;font-size:15px;line-height:1.45}
.verdict dt{font-weight:700}.verdict dd{color:rgba(255,255,255,.88)}
.band{display:grid;grid-template-columns:repeat(5,1fr);border-top:1px solid rgba(255,255,255,.2)}
.band>div{padding:20px 18px 24px;border-inline-start:1px solid rgba(255,255,255,.14)}
.band>div:first-child{border:0;padding-inline-start:0}
.band .name{font-size:14px;color:rgba(255,255,255,.8);min-height:2.8em;line-height:1.4}
.band .big{font-size:34px;font-weight:700;line-height:1.15;letter-spacing:-.02em}
.band .chg{font-size:14px;margin-top:2px;color:rgba(255,255,255,.88)}
.band svg{display:block;width:100%;height:36px;margin-top:10px}
/* navigation */
.nav{position:sticky;top:0;z-index:5;background:rgba(255,255,255,.94);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
.nav .wrap{max-width:1280px;display:flex;justify-content:safe center;gap:2px;overflow-x:auto;scrollbar-width:none}
.nav a{padding:15px 10px;font-size:14px;font-weight:600;color:var(--soft);text-decoration:none;white-space:nowrap}
.nav a:hover,.nav a:focus-visible{color:var(--brand-ink);box-shadow:inset 0 -3px var(--brand)}
/* sections: the heading carries the finding */
.sec{padding:68px 0 8px;scroll-margin-top:44px}
.topic{color:var(--brand-ink);font-weight:700;font-size:15px;margin-bottom:8px}
.sec h2{font-size:clamp(27px,3.4vw,40px);line-height:1.12;letter-spacing:-.022em;max-width:24em;margin-bottom:14px}
.sec h3{font-size:19px;line-height:1.3;margin:30px 0 12px}
.lead{font-size:18px;max-width:44em;margin-bottom:22px}
.sec p{max-width:46em}.small{font-size:14px;color:var(--soft)}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:24px 26px;margin:16px 0}
.card>h3:first-child{margin-top:0}
.two{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin:16px 0}
.three .hb{grid-template-columns:1fr 1fr 44px;gap:10px}.two>.card{margin:0;min-width:0}
.three{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin:16px 0}.three>.card{margin:0}
/* summary */
.sum.g h3{color:var(--good)}.sum.b h3{color:var(--bad)}.sum.n h3{color:var(--brand-ink)}
.sum h3{margin:0 0 8px}th.r+th:not(.r),td.r+td:not(.r){padding-inline-start:28px}
.sum .big{font-size:38px;font-weight:700;line-height:1.1;letter-spacing:-.02em;margin-bottom:8px}
/* figures */
.figs{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:20px;margin:16px 0}
.fig{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:20px 22px}
.fig .name{font-size:15px;color:var(--soft)}.fig .big{font-size:38px;font-weight:700;line-height:1.2;letter-spacing:-.02em}
.fig .from{font-size:14px;color:var(--soft);margin-top:4px}
.chg.up,.chg.down,.chg.flat{display:inline-block;font-weight:700;font-size:14px;border-radius:6px;padding:1px 7px;white-space:nowrap}
.chg.up{color:var(--good);background:var(--good-bg)}.chg.down{color:var(--bad);background:var(--bad-bg)}.chg.flat{color:var(--soft);background:#edf0f4}
/* tables */
.tw{overflow-x:auto}.phone{display:none}
table{width:100%;border-collapse:collapse;font-size:15px}
th{font-size:14px;font-weight:600;color:var(--soft);text-align:start;padding:10px 14px 10px 0;border-bottom:2px solid var(--line);vertical-align:bottom}
td{padding:11px 14px 11px 0;border-bottom:1px solid var(--line);vertical-align:top}
tr:last-child td{border-bottom:0}.r{text-align:end}th.r,td.r{padding:11px 0 11px 14px}
tr.now td{background:var(--wash);font-weight:700}tr.now td:first-child{padding-inline-start:10px;border-radius:8px 0 0 8px}tr.now td:last-child{padding-inline-end:10px;border-radius:0 8px 8px 0}
.path{overflow-wrap:break-word}
/* charts */
.chart{display:block;width:100%;height:auto;direction:ltr;font-family:var(--text)}
.chart text{font-size:13px;fill:var(--soft)}.chart .val{font-weight:700;fill:var(--ink)}
.grid{stroke:var(--line)}
.legend{font-size:14px;color:var(--soft);margin:2px 0 10px}.legend i{display:inline-block;width:12px;height:12px;border-radius:3px;margin-inline:0 6px;vertical-align:-1px}.legend span{margin-inline-end:18px}
.hb{display:grid;grid-template-columns:minmax(120px,1.1fr) 2.4fr 64px;gap:14px;align-items:center;padding:7px 0;font-size:15px}
.hb .track{display:grid;gap:3px}.hb .track i{display:block;height:13px;border-radius:3px;min-width:3px}
.hb b{text-align:end}
/* milestones and tags */
.mil{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:16px;margin:0 0 20px}
.mil>div{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:18px 20px;display:grid;grid-template-columns:auto 1fr;gap:0 16px;align-items:center;break-inside:avoid}
.mil .place{grid-row:1/3;font:700 30px/1 var(--head);color:var(--good);background:var(--good-bg);border-radius:12px;min-width:58px;padding:14px 8px;text-align:center}
.mil b{line-height:1.3;align-self:end}.mil p{align-self:start}
.tag{display:inline-block;font-weight:700;color:var(--brand-ink);background:var(--wash);border-radius:6px;padding:1px 8px;margin-inline-end:8px}
/* reasons */
.why{display:grid;grid-template-columns:120px 1fr;gap:8px 24px;padding:20px 0;border-bottom:1px solid var(--line)}
.why:last-child{border-bottom:0}.why .big{font-size:32px;font-weight:700;line-height:1.1;letter-spacing:-.02em}
.why .up{color:var(--good)}.why .down{color:var(--bad)}.why h3{margin:0 0 4px}.why .sure{font-size:14px;color:var(--soft);margin-top:4px}
/* work and plan */
.items{list-style:none}.items>li{display:grid;grid-template-columns:1fr auto;gap:4px 24px;padding:20px 0;border-bottom:1px solid var(--line)}
.items>li:last-child{border-bottom:0}.items h3{margin:0}.items p{grid-column:1}
.seal{align-self:start;font-size:14px;font-weight:700;border-radius:8px;padding:4px 11px;white-space:nowrap;color:var(--good);background:var(--good-bg)}
.seal.wait{color:var(--warn);background:var(--warn-bg)}.seal.word{color:var(--soft);background:#edf0f4}
.need{background:var(--warn-bg);border-color:#ecd9a8}
.plan{list-style:none;counter-reset:p}.plan li{counter-increment:p;display:grid;grid-template-columns:60px 1fr;padding:20px 0;border-bottom:1px solid var(--line)}
.plan li:last-child{border-bottom:0}.plan li::before{content:counter(p);font:700 40px/1 var(--head);color:var(--brand-ink)}.plan h3{margin:0 0 4px}.plan div{min-width:0}
footer{background:var(--deep);color:rgba(255,255,255,.84);margin-top:72px;padding:40px 0;font-size:14px}
footer .agency{color:#fff;margin-bottom:12px}footer p{max-width:70em;margin-bottom:8px}
@media (max-width:900px){.cmain{grid-template-columns:1fr;gap:34px}.band{grid-template-columns:1fr 1fr}.band>div,.band>div:first-child{padding:16px 12px;border:0;border-top:1px solid rgba(255,255,255,.14)}.two,.three{grid-template-columns:1fr}}
@media (max-width:600px){.figs{grid-template-columns:1fr 1fr;gap:12px}.fig{padding:14px}.fig .big{font-size:30px}.path{overflow-wrap:anywhere;display:inline-block;min-width:7em}.wrap{padding:0 18px}.sec{padding-top:48px}.card{padding:18px 16px}.verdict{padding:20px 18px}table{font-size:14px}th{font-size:12.5px}td,th{padding-inline-end:8px}td.r,th.r{padding-inline-start:6px}.hide{display:none}.hb{grid-template-columns:104px 1fr 46px;gap:10px;font-size:14px}.why{grid-template-columns:1fr}.items>li{grid-template-columns:1fr}.items p{grid-row:auto}.seal{justify-self:start;margin-top:6px}.chart text{font-size:16px}.chart.cols text{font-size:21px}.phone{display:block!important}.chart.big-m{min-width:620px}.chart.big-m text{font-size:14px}.plan li{grid-template-columns:44px 1fr}}
/* movement: only where the browser can do it, never in print, and the page is complete without it */
@media screen and (prefers-reduced-motion:no-preference){
  .needle{animation:sweep 1.5s cubic-bezier(.2,.8,.2,1) both;transform-origin:150px 150px}
  @supports (animation-timeline:view()){
    .progress{animation:fill linear both;animation-timeline:scroll(root)}
    .grow{animation:grow linear both;animation-timeline:view();animation-range:entry 0% cover 28%;transform-origin:left}
    .rise{animation:rise linear both;animation-timeline:view();animation-range:entry 0% cover 26%;transform-box:fill-box;transform-origin:bottom}
  }
}
@keyframes sweep{from{transform:rotate(var(--back))}}
@keyframes fill{to{transform:scaleX(1)}}
@keyframes grow{from{transform:scaleX(0)}}
@keyframes rise{from{transform:scaleY(0)}}
@media print{
  @page{size:A4;margin:12mm}
  body{background:#fff;font-size:10.5pt;-webkit-print-color-adjust:exact;print-color-adjust:exact}
  .nav,.progress{display:none}.wrap{max-width:none;padding:0}.mil{grid-template-columns:repeat(3,1fr);gap:10px}
  .cover{border-radius:0;break-after:page}.cover .wrap{min-height:262mm;padding:0 12mm}.cmain{grid-template-columns:1fr;gap:26px;padding:20px 0}.band{grid-template-columns:repeat(5,1fr)}.band>div,.band>div:first-child{border:0;padding:14px 8px 14px 0}.band .big{font-size:24px}.band .name{font-size:11px}.band .chg{font-size:10.5px}
  .cover h1{font-size:60px}
  .sec{padding:26px 0 0}.sec h2{font-size:24px}.lead{font-size:12.5pt}.card,.fig{padding:14px 16px}.fig .big,.sum .big{font-size:27px}
  .two{grid-template-columns:1fr 1fr}.three{grid-template-columns:repeat(3,1fr)}.two,.three,.figs{gap:12px}table{font-size:9.5pt}th{font-size:9pt}
  h2,h3,.topic,.lead,.legend{break-after:avoid}.fig,tr,.why,.items>li,.plan li,.chart,.hb,.keep,h2,.lead,.figs,.three,.two{break-inside:avoid}
  .figs{grid-template-columns:repeat(auto-fit,minmax(118px,1fr))}.nav+main{padding:0}
  footer{margin-top:26px;padding:20px 12mm}
}
```
