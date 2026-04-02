[index.html](https://github.com/user-attachments/files/26436293/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pinterest Weekly Dashboard</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #ffffff;
    --bg-secondary: #f5f4f0;
    --bg-tertiary: #eeede8;
    --text: #1a1a18;
    --text-secondary: #5f5e5a;
    --text-tertiary: #8a8980;
    --border: rgba(0,0,0,0.12);
    --border-mid: rgba(0,0,0,0.2);
    --green: #1D9E75;
    --red: #D85A30;
    --amber: #BA7517;
    --blue: #378ADD;
    --purple: #7F77DD;
    --radius-md: 8px;
    --radius-lg: 12px;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #1c1c1a;
      --bg-secondary: #252523;
      --bg-tertiary: #2e2e2b;
      --text: #f0efe8;
      --text-secondary: #a8a79f;
      --text-tertiary: #6e6d67;
      --border: rgba(255,255,255,0.1);
      --border-mid: rgba(255,255,255,0.18);
    }
  }

  body { background: var(--bg-tertiary); font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; color: var(--text); min-height: 100vh; }

  .page { max-width: 1080px; margin: 0 auto; padding: 2rem 1.5rem; }

  header { display: flex; align-items: baseline; justify-content: space-between; margin-bottom: 1.75rem; flex-wrap: wrap; gap: 8px; }
  .logo { display: flex; align-items: center; gap: 10px; }
  .logo-pin { width: 28px; height: 28px; background: #E60023; border-radius: 50%; display: flex; align-items: center; justify-content: center; }
  .logo-pin svg { width: 14px; height: 14px; fill: white; }
  h1 { font-size: 20px; font-weight: 600; color: var(--text); }
  .week-label { font-size: 13px; color: var(--text-tertiary); }

  .section-label { font-size: 11px; font-weight: 600; letter-spacing: .07em; text-transform: uppercase; color: var(--text-tertiary); margin-bottom: .7rem; }

  .metric-grid { display: grid; grid-template-columns: repeat(4, minmax(0,1fr)); gap: 10px; margin-bottom: 1.5rem; }
  @media (max-width: 680px) { .metric-grid { grid-template-columns: repeat(2, 1fr); } }

  .metric-card { background: var(--bg-secondary); border-radius: var(--radius-md); padding: .85rem 1rem; }
  .metric-card .lbl { font-size: 12px; color: var(--text-secondary); margin-bottom: 4px; }
  .metric-card .val { font-size: 22px; font-weight: 600; color: var(--text); }
  .metric-card .delta { font-size: 12px; margin-top: 3px; }
  .up { color: var(--green); } .dn { color: var(--red); } .flat { color: var(--text-tertiary); }

  .row2 { display: grid; grid-template-columns: minmax(0,1.65fr) minmax(0,1fr); gap: 12px; margin-bottom: 1.25rem; }
  @media (max-width: 680px) { .row2 { grid-template-columns: 1fr; } }

  .row3 { display: grid; grid-template-columns: repeat(3, minmax(0,1fr)); gap: 12px; margin-bottom: 1.25rem; }
  @media (max-width: 740px) { .row3 { grid-template-columns: 1fr; } }

  .card { background: var(--bg); border: 0.5px solid var(--border); border-radius: var(--radius-lg); padding: 1rem 1.25rem; }
  .card-title { font-size: 14px; font-weight: 500; margin-bottom: .9rem; color: var(--text); }

  .legend { display: flex; gap: 14px; margin-bottom: 8px; flex-wrap: wrap; }
  .leg { display: flex; align-items: center; gap: 5px; font-size: 12px; color: var(--text-secondary); }
  .leg-sq { width: 10px; height: 10px; border-radius: 2px; }

  .funnel-row { display: flex; align-items: center; gap: 8px; padding: 5px 0; font-size: 13px; }
  .funnel-lbl { color: var(--text-secondary); width: 100px; flex-shrink: 0; }
  .funnel-wrap { flex: 1; background: var(--bg-secondary); border-radius: 3px; height: 10px; }
  .funnel-bar { height: 10px; border-radius: 3px; }
  .funnel-val { font-size: 12px; color: var(--text-tertiary); width: 60px; text-align: right; }

  .pin-row { display: flex; align-items: center; justify-content: space-between; padding: 7px 0; border-bottom: 0.5px solid var(--border); }
  .pin-row:last-child { border: none; }
  .pin-name { font-size: 13px; color: var(--text); max-width: 150px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .pin-bar { height: 5px; border-radius: 3px; background: var(--blue); margin-top: 4px; }
  .pin-saves { font-size: 12px; color: var(--text-tertiary); }

  .aud-row { display: flex; justify-content: space-between; padding: 4px 0; border-bottom: 0.5px solid var(--border); font-size: 12px; }
  .aud-row:last-child { border: none; }
  .aud-key { color: var(--text-secondary); }
  .aud-val { font-weight: 500; color: var(--text); }

  .insight-list { list-style: none; }
  .insight-item { display: flex; gap: 8px; align-items: flex-start; font-size: 13px; color: var(--text-secondary); padding: 6px 0; border-bottom: 0.5px solid var(--border); line-height: 1.5; }
  .insight-item:last-child { border: none; }
  .dot { width: 7px; height: 7px; border-radius: 50%; flex-shrink: 0; margin-top: 5px; }

  .growth-tip { background: rgba(29,158,117,0.08); border-left: 3px solid var(--green); border-radius: 0 var(--radius-md) var(--radius-md) 0; padding: .55rem .85rem; margin-bottom: 7px; font-size: 13px; color: var(--text-secondary); line-height: 1.5; }

  hr { border: none; border-top: 0.5px solid var(--border); margin: 1.25rem 0; }

  .error-banner { background: rgba(216,90,48,0.1); border: 0.5px solid rgba(216,90,48,0.3); border-radius: var(--radius-md); padding: 1rem 1.25rem; font-size: 14px; color: #993C1D; margin-bottom: 1.5rem; }
</style>
</head>
<body>
<div class="page">

  <header>
    <div class="logo">
      <div class="logo-pin">
        <svg viewBox="0 0 24 24"><path d="M12 0C5.373 0 0 5.373 0 12c0 5.084 3.163 9.426 7.627 11.174-.105-.949-.2-2.405.042-3.441.218-.937 1.407-5.965 1.407-5.965s-.359-.719-.359-1.782c0-1.668.967-2.914 2.171-2.914 1.023 0 1.518.769 1.518 1.69 0 1.029-.655 2.568-.994 3.995-.283 1.194.599 2.169 1.777 2.169 2.133 0 3.772-2.249 3.772-5.495 0-2.873-2.064-4.882-5.012-4.882-3.414 0-5.418 2.561-5.418 5.207 0 1.031.397 2.138.893 2.738a.36.36 0 0 1 .083.345l-.333 1.36c-.053.22-.174.267-.402.161-1.499-.698-2.436-2.889-2.436-4.649 0-3.785 2.75-7.262 7.929-7.262 4.163 0 7.398 2.967 7.398 6.931 0 4.136-2.607 7.464-6.227 7.464-1.216 0-2.359-.632-2.75-1.378l-.748 2.853c-.271 1.043-1.002 2.35-1.492 3.146C9.57 23.812 10.763 24 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0z"/></svg>
      </div>
      <h1>Pinterest weekly report</h1>
    </div>
    <span class="week-label" id="weekLabel">Loading…</span>
  </header>

  <div id="errorBanner" class="error-banner" style="display:none">
    Could not load <code>data/weekly.json</code>. Make sure the file exists and you're opening this page via a local server (not double-clicking the HTML file directly).
  </div>

  <div id="content" style="display:none">

    <div class="section-label">weekly overview</div>
    <div class="metric-grid" id="metricGrid"></div>

    <div class="row2">
      <div class="card">
        <div class="card-title">Impressions &amp; saves — daily trend</div>
        <div class="legend">
          <span class="leg"><span class="leg-sq" style="background:#378ADD"></span>Impressions</span>
          <span class="leg"><span class="leg-sq" style="background:#1D9E75"></span>Saves</span>
        </div>
        <div style="position:relative;width:100%;height:210px"><canvas id="trendChart"></canvas></div>
      </div>
      <div class="card">
        <div class="card-title">Traffic by format</div>
        <div class="legend" id="formatLegend"></div>
        <div style="position:relative;width:100%;height:210px"><canvas id="formatChart"></canvas></div>
      </div>
    </div>

    <div class="row3">
      <div class="card">
        <div class="card-title">Audience funnel</div>
        <div id="funnelRows"></div>
      </div>
      <div class="card">
        <div class="card-title">Top performing pins</div>
        <div id="topPins"></div>
      </div>
      <div class="card">
        <div class="card-title">Audience insights</div>
        <div style="position:relative;width:100%;height:160px"><canvas id="audChart"></canvas></div>
        <div id="audMeta" style="margin-top:10px"></div>
      </div>
    </div>

    <hr>
    <div class="section-label">growth opportunities</div>
    <div class="row3">
      <div class="card">
        <div class="card-title">What's working</div>
        <ul class="insight-list" id="workingList"></ul>
      </div>
      <div class="card">
        <div class="card-title">What needs fixing</div>
        <ul class="insight-list" id="fixList"></ul>
      </div>
      <div class="card">
        <div class="card-title">Actions for next week</div>
        <div id="actionList"></div>
      </div>
    </div>

  </div>
</div>

<script>
const FORMAT_COLORS = ['#7F77DD','#378ADD','#1D9E75','#BA7517'];
const WORKING_COLOR = '#1D9E75';
const FIX_COLORS    = ['#D85A30','#D85A30','#BA7517','#BA7517'];

function fmt(n) {
  if (n >= 1000000) return (n/1000000).toFixed(1).replace(/\.0$/,'') + 'M';
  if (n >= 1000)    return (n/1000).toFixed(1).replace(/\.0$/,'') + 'K';
  return n.toLocaleString();
}
function pct(val, prev) {
  const diff = Math.round(((val - prev) / prev) * 100);
  if (diff > 0)  return { txt: '+' + diff + '% vs last week', cls: 'up' };
  if (diff < 0)  return { txt: diff + '% vs last week', cls: 'dn' };
  return { txt: 'flat vs last week', cls: 'flat' };
}

const METRIC_DEFS = [
  { key: 'impressions',      label: 'Total impressions',   format: n => fmt(n) },
  { key: 'saves',            label: 'Saves (repins)',       format: n => fmt(n) },
  { key: 'clicks',           label: 'Outbound clicks',      format: n => fmt(n) },
  { key: 'engaged_audience', label: 'Engaged audience',     format: n => fmt(n) },
  { key: 'pin_click_rate',   label: 'Pin click rate',       format: n => n.toFixed(1) + '%' },
  { key: 'video_views',      label: 'Video views',          format: n => fmt(n) },
  { key: 'new_followers',    label: 'New followers',        format: n => fmt(n) },
  { key: 'avg_watch_time',   label: 'Avg. watch time',      format: n => n.toFixed(1) + 's' },
];

fetch('data/weekly.json')
  .then(r => { if (!r.ok) throw new Error(); return r.json(); })
  .then(d => {
    document.getElementById('weekLabel').textContent = d.week_label;
    document.getElementById('content').style.display = 'block';

    // Metric cards
    const grid = document.getElementById('metricGrid');
    METRIC_DEFS.forEach(def => {
      const m   = d.metrics[def.key];
      const dlt = pct(m.value, m.prev);
      grid.insertAdjacentHTML('beforeend', `
        <div class="metric-card">
          <div class="lbl">${def.label}</div>
          <div class="val">${def.format(m.value)}</div>
          <div class="delta ${dlt.cls}">${dlt.txt}</div>
        </div>`);
    });

    // Trend chart
    new Chart(document.getElementById('trendChart'), {
      type: 'line',
      data: {
        labels: d.daily_trend.labels,
        datasets: [
          { label:'Impressions', data: d.daily_trend.impressions, borderColor:'#378ADD', backgroundColor:'rgba(55,138,221,0.07)', fill:true, tension:0.4, pointRadius:3, borderWidth:2 },
          { label:'Saves',       data: d.daily_trend.saves,       borderColor:'#1D9E75', backgroundColor:'rgba(29,158,117,0.06)', fill:true, tension:0.4, pointRadius:3, borderWidth:2, yAxisID:'y2' }
        ]
      },
      options: {
        responsive:true, maintainAspectRatio:false,
        interaction:{mode:'index',intersect:false},
        plugins:{ legend:{display:false}, tooltip:{ callbacks:{ label: ctx => ctx.datasetIndex===0 ? 'Impressions: '+fmt(ctx.parsed.y) : 'Saves: '+fmt(ctx.parsed.y) } } },
        scales:{
          x:{ ticks:{font:{size:11},color:'#888'}, grid:{display:false} },
          y:{ ticks:{font:{size:10},color:'#888',callback:v=>fmt(v)}, grid:{color:'rgba(136,135,128,0.1)'} },
          y2:{ position:'right', ticks:{font:{size:10},color:'#1D9E75',callback:v=>fmt(v)}, grid:{display:false} }
        }
      }
    });

    // Format doughnut
    const fmtLegend = document.getElementById('formatLegend');
    d.format_split.labels.forEach((lbl,i) => {
      fmtLegend.insertAdjacentHTML('beforeend',`<span class="leg"><span class="leg-sq" style="background:${FORMAT_COLORS[i]}"></span>${lbl} ${d.format_split.values[i]}%</span>`);
    });
    new Chart(document.getElementById('formatChart'), {
      type:'doughnut',
      data:{ labels: d.format_split.labels, datasets:[{ data: d.format_split.values, backgroundColor: FORMAT_COLORS, borderWidth:0, hoverOffset:6 }] },
      options:{ responsive:true, maintainAspectRatio:false, cutout:'65%', plugins:{ legend:{display:false}, tooltip:{callbacks:{label:ctx=>ctx.label+': '+ctx.parsed+'%'}} } }
    });

    // Funnel
    const fKeys = ['impressions','engaged','saves','clicks','conversions'];
    const fLabels = ['Impressions','Engaged','Saves','Clicks','Conversions'];
    const fColors = ['#378ADD','#7F77DD','#1D9E75','#BA7517','#D85A30'];
    const fMax = d.funnel.impressions;
    const fContainer = document.getElementById('funnelRows');
    fKeys.forEach((k,i) => {
      const v = d.funnel[k];
      const w = Math.round((v/fMax)*100);
      fContainer.insertAdjacentHTML('beforeend',`
        <div class="funnel-row">
          <span class="funnel-lbl">${fLabels[i]}</span>
          <div class="funnel-wrap"><div class="funnel-bar" style="width:${w}%;background:${fColors[i]}"></div></div>
          <span class="funnel-val">${fmt(v)}</span>
        </div>`);
    });

    // Top pins
    const maxSaves = d.top_pins[0].saves;
    const pinsContainer = document.getElementById('topPins');
    d.top_pins.forEach(p => {
      const w = Math.round((p.saves/maxSaves)*100);
      pinsContainer.insertAdjacentHTML('beforeend',`
        <div class="pin-row">
          <div>
            <div class="pin-name">${p.name}</div>
            <div class="pin-bar" style="width:${w}%"></div>
          </div>
          <div class="pin-saves">${p.saves.toLocaleString()} saves</div>
        </div>`);
    });

    // Audience chart
    new Chart(document.getElementById('audChart'),{
      type:'bar',
      data:{ labels: d.audience.age_labels, datasets:[{ data: d.audience.age_values, backgroundColor:'#7F77DD', borderRadius:4, borderWidth:0 }] },
      options:{ responsive:true, maintainAspectRatio:false, plugins:{ legend:{display:false}, tooltip:{callbacks:{label:ctx=>ctx.parsed.y+'%'}} }, scales:{ x:{ticks:{font:{size:11},color:'#888'},grid:{display:false}}, y:{ticks:{font:{size:10},color:'#888',callback:v=>v+'%'},grid:{color:'rgba(136,135,128,0.1)'}} } }
    });
    document.getElementById('audMeta').innerHTML = `
      <div class="aud-row"><span class="aud-key">Top age group</span><span class="aud-val">${d.audience.top_age}</span></div>
      <div class="aud-row"><span class="aud-key">Top gender</span><span class="aud-val">${d.audience.top_gender}</span></div>
      <div class="aud-row"><span class="aud-key">Top country</span><span class="aud-val">${d.audience.top_country}</span></div>`;

    // Insights
    const wList = document.getElementById('workingList');
    d.insights.working.forEach(t => {
      wList.insertAdjacentHTML('beforeend',`<li class="insight-item"><span class="dot" style="background:${WORKING_COLOR}"></span>${t}</li>`);
    });
    const fList = document.getElementById('fixList');
    d.insights.fix.forEach((t,i) => {
      fList.insertAdjacentHTML('beforeend',`<li class="insight-item"><span class="dot" style="background:${FIX_COLORS[i]||'#BA7517'}"></span>${t}</li>`);
    });
    const aList = document.getElementById('actionList');
    d.insights.actions.forEach(t => {
      aList.insertAdjacentHTML('beforeend',`<div class="growth-tip">${t}</div>`);
    });
  })
  .catch(() => {
    document.getElementById('errorBanner').style.display = 'block';
  });
</script>
</body>
</html>
