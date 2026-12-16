# Reputation Tower report template

Copy the HTML inside the block below into a new file or artifact, then fill it.

````html
<!doctype html>
<!--
  Report template for Reputation Tower check results.
  Claude: copy this file, replace every {{…}} placeholder with values from the run result,
  repeat the marked blocks, delete blocks the result has no data for. Do not add data
  the result does not contain. Keep every row, status, date, source and link.
-->
<html lang="{{LANG}}">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{CHECK_NAME}} · {{SUBJECT}}</title>
<style>
:root{
  --bg:#ffffff;--fg:#18181b;--muted:#71717a;--card:#fafafa;--line:#e4e4e7;
  --brand:#e8a900;--brand-ink:#3f2a00;
  --ok:#15803d;--ok-bg:#dcfce7;--warn:#a16207;--warn-bg:#fef9c3;
  --bad:#b91c1c;--bad-bg:#fee2e2;--off:#52525b;--off-bg:#f4f4f5;
  --radius:10px;
  font-family:ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
}
@media (prefers-color-scheme:dark){:root{
  --bg:#18181b;--fg:#fafafa;--muted:#a1a1aa;--card:#27272a;--line:#3f3f46;
  --ok:#4ade80;--ok-bg:#14532d;--warn:#facc15;--warn-bg:#422006;
  --bad:#f87171;--bad-bg:#450a0a;--off:#d4d4d8;--off-bg:#3f3f46;
}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font-size:15px;line-height:1.55}
main{max-width:960px;margin:0 auto;padding:24px 16px 48px}
a{color:inherit;text-decoration:underline;text-decoration-color:var(--brand);text-underline-offset:3px}
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;font-size:13px;color:var(--muted)}
.mark{display:inline-flex;align-items:center;gap:8px;font-weight:600;color:var(--fg);letter-spacing:.01em}
.mark i{width:10px;height:10px;border-radius:50%;background:var(--brand);box-shadow:0 0 0 4px color-mix(in srgb,var(--brand) 25%,transparent)}
h1{font-size:26px;line-height:1.25;margin:20px 0 4px}
.sub{color:var(--muted);font-size:14px}
.verdict{margin-top:18px;border:1px solid var(--line);border-left:4px solid var(--brand);border-radius:var(--radius);padding:14px 16px;background:var(--card);font-size:16px}
.verdict.bad{border-left-color:var(--bad)}.verdict.warn{border-left-color:var(--warn)}.verdict.ok{border-left-color:var(--ok)}
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px;margin-top:14px}
.kpi{border:1px solid var(--line);border-radius:var(--radius);padding:12px 14px;background:var(--card)}
.kpi b{display:block;font-size:22px;line-height:1.2}
.kpi span{font-size:13px;color:var(--muted)}
h2{font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);margin:32px 0 10px;font-weight:600}
.findings{display:grid;gap:10px}
.finding{border:1px solid var(--line);border-radius:var(--radius);padding:12px 14px}
.finding h3{margin:0 0 4px;font-size:15.5px}
.finding p{margin:4px 0 0;color:var(--fg)}
.finding .ctx{color:var(--muted);font-size:14px}
.tablewrap{overflow-x:auto;border:1px solid var(--line);border-radius:var(--radius)}
table{width:100%;border-collapse:collapse;font-size:14px}
th{text-align:left;font-weight:600;font-size:12.5px;color:var(--muted);background:var(--card);padding:9px 12px;border-bottom:1px solid var(--line);white-space:nowrap}
td{padding:10px 12px;border-bottom:1px solid var(--line);vertical-align:top}
tr:last-child td{border-bottom:0}
.chip{display:inline-block;font-size:12px;font-weight:600;padding:2px 8px;border-radius:999px;white-space:nowrap}
.high,.bad{color:var(--bad);background:var(--bad-bg)}
.found,.medium,.partial{color:var(--warn);background:var(--warn-bg)}
.nothing,.low,.ok{color:var(--ok);background:var(--ok-bg)}
.notchecked,.unavailable,.unknown{color:var(--off);background:var(--off-bg)}
.timeline{list-style:none;margin:0;padding:0;border-left:2px solid var(--line)}
.timeline li{position:relative;padding:0 0 14px 16px}
.timeline li::before{content:"";position:absolute;left:-6px;top:6px;width:10px;height:10px;border-radius:50%;background:var(--brand)}
.timeline time{font-size:13px;color:var(--muted);display:block}
ul.plain{margin:0;padding-left:20px}ul.plain li{margin:6px 0}
ol.sources{margin:0;padding-left:22px;font-size:13.5px;color:var(--muted)}ol.sources li{margin:4px 0}
.gaps{border:1px dashed var(--line);border-radius:var(--radius);padding:12px 14px;color:var(--muted);font-size:14px}
footer{margin-top:36px;padding-top:14px;border-top:1px solid var(--line);font-size:12.5px;color:var(--muted);display:flex;flex-wrap:wrap;gap:6px 18px}
@media (max-width:640px){
  .tablewrap{border:0;overflow:visible}
  table,tbody,tr,td{display:block;width:100%}
  thead{display:none}
  tr{border:1px solid var(--line);border-radius:var(--radius);margin-bottom:8px;padding:6px 0}
  td{border:0;padding:4px 12px}
  td[data-label]::before{content:attr(data-label);display:block;font-size:12px;color:var(--muted)}
}
@media print{main{max-width:none}.tablewrap{overflow:visible}a{text-decoration:none}}
</style>
</head>
<body>
<main>
  <div class="top">
    <span class="mark"><i></i>reputation tower</span>
    <span>{{RUN_DATE}}</span>
  </div>

  <h1>{{CHECK_NAME}}: {{SUBJECT}}</h1>
  <div class="sub">{{SUBJECT_DETAILS}}</div>

  <!-- Verdict: one or two sentences, the result's own conclusion. Class: bad / warn / ok / (none). -->
  <div class="verdict {{VERDICT_CLASS}}">{{VERDICT}}</div>

  <!-- 3–4 key figures taken from the result (counts of findings, statuses, dates). Never invent a score. -->
  <div class="kpis">
    <!-- REPEAT -->
    <div class="kpi"><b>{{KPI_VALUE}}</b><span>{{KPI_LABEL}}</span></div>
    <!-- /REPEAT -->
  </div>

  <!-- What matters: the result's main findings, in its order. -->
  <h2>{{H_FINDINGS}}</h2>
  <div class="findings">
    <!-- REPEAT -->
    <div class="finding">
      <h3>{{FINDING_TITLE}}</h3>
      <p>{{FINDING_TEXT}} <a href="{{URL}}">{{SOURCE_NAME}}</a></p>
      <p class="ctx">{{FINDING_CONTEXT}}</p>
    </div>
    <!-- /REPEAT -->
  </div>

  <!-- The result's table, every row and column as given. Every cell carries data-label with its column name (rows become cards on phones).
       Status → chip class: Found→found (amber: something exists, not a verdict), Nothing found→nothing, Not checked→notchecked, Unavailable→unavailable,
       High/Medium/Low→high/medium/low; red only for what the result itself calls high risk or adverse. -->
  <h2>{{H_TABLE}}</h2>
  <div class="tablewrap"><table>
    <thead><tr><!-- REPEAT --><th>{{COLUMN}}</th><!-- /REPEAT --></tr></thead>
    <tbody>
      <!-- REPEAT one row per result row -->
      <tr><td data-label="{{COLUMN}}">{{CELL}}</td><td data-label="{{COLUMN}}"><span class="chip {{STATUS_CLASS}}">{{STATUS}}</span></td><td data-label="{{COLUMN}}">{{CELL_WITH_LINKS}}</td></tr>
      <!-- /REPEAT -->
    </tbody>
  </table></div>

  <!-- Only if the result has dated events. -->
  <h2>{{H_TIMELINE}}</h2>
  <ul class="timeline">
    <!-- REPEAT --><li><time>{{DATE}}</time>{{EVENT}} <a href="{{URL}}">{{SOURCE_NAME}}</a></li><!-- /REPEAT -->
  </ul>

  <!-- Questions to ask / what to do next / what to re-check, as the result gives them. -->
  <h2>{{H_NEXT}}</h2>
  <ul class="plain">
    <!-- REPEAT --><li><b>{{ITEM_TITLE}}</b> {{ITEM_TEXT}}</li><!-- /REPEAT -->
  </ul>

  <!-- Gaps: what was not checked or not reachable. Always keep it if the result has it. -->
  <h2>{{H_GAPS}}</h2>
  <div class="gaps">{{GAPS}}</div>

  <!-- Sources: every link the result cites, once, in order of first use. -->
  <h2>{{H_SOURCES}}</h2>
  <ol class="sources">
    <!-- REPEAT --><li><a href="{{URL}}">{{SOURCE_TITLE}}</a> {{SOURCE_DATE}}</li><!-- /REPEAT -->
  </ol>

  <footer>
    <span>Reputation Tower · {{CHECK_NAME}}</span>
    <span>{{COST_LINE}}</span>
    <span><a href="{{THREAD_URL}}">{{OPEN_IN_PRODUCT}}</a></span>
    <span>{{DISCLAIMER}}</span>
  </footer>
</main>
</body>
</html>
````
