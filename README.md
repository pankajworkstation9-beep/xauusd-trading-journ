[trading-journal.html](https://github.com/user-attachments/files/29159711/trading-journal.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ledger — Trading Journal</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0F1115;
  --panel:#171A21;
  --panel-2:#1D2129;
  --line:#2A2E38;
  --line-soft:#22252E;
  --text:#E8E9ED;
  --muted:#8A8F9C;
  --dim:#5C6170;
  --bull:#3DDC97;
  --bull-dim:#1F4D3C;
  --bear:#FF6B6B;
  --bear-dim:#4D2424;
  --amber:#E8B339;
  --fx:#5B9BD5;
  --metal:#C9A24B;
  --oil:#7A6BD9;
  --radius:10px;
}
*{box-sizing:border-box; margin:0; padding:0;}
body{
  background:var(--bg);
  color:var(--text);
  font-family:'IBM Plex Sans', sans-serif;
  font-size:14px;
  line-height:1.5;
  -webkit-font-smoothing:antialiased;
}
.mono{font-family:'IBM Plex Mono', monospace;}
::selection{background:var(--bull-dim); color:var(--bull);}

/* ===== Scrollbar ===== */
::-webkit-scrollbar{width:8px; height:8px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:var(--line); border-radius:4px;}

/* ===== Shell ===== */
.shell{max-width:1280px; margin:0 auto; padding:28px 24px 64px;}

/* ===== Header ===== */
.header{
  display:flex; justify-content:space-between; align-items:flex-end;
  margin-bottom:22px; gap:24px; flex-wrap:wrap;
}
.brand{display:flex; align-items:center; gap:12px;}
.brand-mark{
  width:34px; height:34px; border-radius:8px;
  background:linear-gradient(135deg, var(--bull) 0%, #1a8a5f 100%);
  display:flex; align-items:center; justify-content:center;
  font-family:'IBM Plex Mono'; font-weight:700; color:#06120D; font-size:16px;
  flex-shrink:0;
}
.brand h1{font-size:18px; font-weight:600; letter-spacing:-0.01em;}
.brand .sub{color:var(--muted); font-size:12px; margin-top:1px;}

.session-clock{
  font-family:'IBM Plex Mono'; color:var(--muted); font-size:12px; text-align:right;
}
.session-clock .time{color:var(--text); font-size:15px; font-weight:600;}

/* ===== Equity strip (signature element) ===== */
.equity-strip{
  background:var(--panel);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:18px 20px;
  margin-bottom:18px;
  display:grid;
  grid-template-columns:1.4fr repeat(4, 1fr);
  gap:0;
  align-items:center;
}
.equity-strip > div{
  padding:0 20px;
  border-right:1px solid var(--line-soft);
}
.equity-strip > div:last-child{border-right:none;}
.equity-strip > div:first-child{padding-left:0;}
.stat-label{
  color:var(--dim); font-size:10.5px; text-transform:uppercase; letter-spacing:0.08em;
  margin-bottom:6px; font-weight:600;
}
.stat-value{font-family:'IBM Plex Mono'; font-size:21px; font-weight:600; letter-spacing:-0.01em;}
.stat-value.pos{color:var(--bull);}
.stat-value.neg{color:var(--bear);}
.stat-sub{font-size:11px; color:var(--muted); margin-top:3px; font-family:'IBM Plex Mono';}
#equitySpark{display:block;}

/* ===== Tabs ===== */
.tabs{display:flex; gap:4px; margin-bottom:18px; border-bottom:1px solid var(--line);}
.tab{
  padding:10px 16px; cursor:pointer; color:var(--muted); font-size:13px; font-weight:500;
  border-bottom:2px solid transparent; transition:color .15s, border-color .15s;
  user-select:none;
}
.tab:hover{color:var(--text);}
.tab.active{color:var(--text); border-bottom-color:var(--bull);}
.view{display:none;}
.view.active{display:block;}

/* ===== Panel ===== */
.panel{
  background:var(--panel);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:20px;
  margin-bottom:18px;
}
.panel-head{display:flex; justify-content:space-between; align-items:center; margin-bottom:16px; flex-wrap:wrap; gap:10px;}
.panel-head h2{font-size:14px; font-weight:600;}
.panel-head .hint{color:var(--dim); font-size:11.5px;}

/* ===== Form ===== */
.form-grid{
  display:grid;
  grid-template-columns:repeat(6, 1fr);
  gap:12px;
  margin-bottom:14px;
}
.field{display:flex; flex-direction:column; gap:6px;}
.field label{font-size:10.5px; color:var(--dim); text-transform:uppercase; letter-spacing:0.06em; font-weight:600;}
.field input, .field select, .field textarea{
  background:var(--panel-2);
  border:1px solid var(--line);
  border-radius:6px;
  padding:9px 10px;
  color:var(--text);
  font-family:'IBM Plex Mono';
  font-size:13px;
  outline:none;
  transition:border-color .15s;
  width:100%;
}
.field select{font-family:'IBM Plex Sans'; cursor:pointer;}
.field input:focus, .field select:focus, .field textarea:focus{border-color:var(--bull);}
.field textarea{font-family:'IBM Plex Sans'; resize:vertical; min-height:36px;}
.field.span2{grid-column:span 2;}
.field.span3{grid-column:span 3;}
.field.span6{grid-column:span 6;}

.dir-toggle{display:flex; gap:6px;}
.dir-btn{
  flex:1; padding:9px 0; text-align:center; border:1px solid var(--line); border-radius:6px;
  cursor:pointer; font-size:12.5px; font-weight:600; color:var(--muted); transition:all .15s;
  background:var(--panel-2);
}
.dir-btn.long.active{background:var(--bull-dim); border-color:var(--bull); color:var(--bull);}
.dir-btn.short.active{background:var(--bear-dim); border-color:var(--bear); color:var(--bear);}

.btn{
  padding:10px 18px; border-radius:6px; border:1px solid var(--line);
  background:var(--panel-2); color:var(--text); font-size:13px; font-weight:600;
  cursor:pointer; transition:all .15s; font-family:'IBM Plex Sans';
}
.btn:hover{border-color:var(--dim);}
.btn-primary{background:var(--bull); color:#06120D; border-color:var(--bull);}
.btn-primary:hover{background:#34c98a;}
.btn-ghost{background:transparent;}
.btn-danger:hover{border-color:var(--bear); color:var(--bear);}
.btn-row{display:flex; justify-content:flex-end; gap:8px;}

/* ===== Filters ===== */
.filter-row{display:flex; gap:8px; flex-wrap:wrap;}
.chip{
  padding:6px 13px; border-radius:99px; border:1px solid var(--line);
  font-size:12px; font-weight:500; color:var(--muted); cursor:pointer; user-select:none;
  transition:all .15s; background:var(--panel-2);
}
.chip:hover{color:var(--text);}
.chip.active{background:var(--panel-2); border-color:var(--text); color:var(--text);}
.chip .dot{display:inline-block; width:6px; height:6px; border-radius:50%; margin-right:6px;}

/* ===== Table ===== */
.table-wrap{overflow-x:auto;}
table{width:100%; border-collapse:collapse; font-size:12.5px;}
thead th{
  text-align:left; padding:9px 10px; color:var(--dim); font-weight:600;
  text-transform:uppercase; font-size:10.5px; letter-spacing:0.05em;
  border-bottom:1px solid var(--line); white-space:nowrap;
}
tbody td{padding:11px 10px; border-bottom:1px solid var(--line-soft); white-space:nowrap; font-family:'IBM Plex Mono';}
tbody tr:hover{background:var(--panel-2);}
tbody td.notes-cell{
  font-family:'IBM Plex Sans'; white-space:normal; max-width:220px; color:var(--muted); font-size:12px;
}
.badge{
  display:inline-flex; align-items:center; gap:5px; padding:3px 8px; border-radius:5px;
  font-size:11px; font-weight:600; font-family:'IBM Plex Sans';
}
.badge.long{background:var(--bull-dim); color:var(--bull);}
.badge.short{background:var(--bear-dim); color:var(--bear);}
.class-tag{
  font-size:10.5px; font-weight:600; padding:2px 7px; border-radius:4px; font-family:'IBM Plex Sans';
}
.class-tag.fx{background:rgba(91,155,213,0.15); color:var(--fx);}
.class-tag.metal{background:rgba(201,162,75,0.18); color:var(--metal);}
.class-tag.oil{background:rgba(122,107,217,0.18); color:var(--oil);}
.pnl-pos{color:var(--bull); font-weight:600;}
.pnl-neg{color:var(--bear); font-weight:600;}
.row-actions{display:flex; gap:6px;}
.icon-btn{
  width:26px; height:26px; border-radius:5px; border:1px solid var(--line); background:var(--panel-2);
  color:var(--dim); cursor:pointer; display:flex; align-items:center; justify-content:center; font-size:13px;
  transition:all .15s;
}
.icon-btn:hover{color:var(--text); border-color:var(--dim);}
.icon-btn.del:hover{color:var(--bear); border-color:var(--bear);}

.empty-state{
  text-align:center; padding:48px 20px; color:var(--dim);
}
.empty-state .glyph{font-size:28px; margin-bottom:10px; opacity:0.5;}
.empty-state .title{color:var(--muted); font-size:13.5px; font-weight:600; margin-bottom:4px;}
.empty-state .desc{font-size:12px;}

/* ===== Reports ===== */
.report-grid{display:grid; grid-template-columns:1fr 1fr; gap:18px;}
.report-grid .panel{margin-bottom:0;}
.kpi-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:12px; margin-bottom:18px;}
.kpi{
  background:var(--panel); border:1px solid var(--line); border-radius:var(--radius); padding:16px;
}
.kpi .stat-label{margin-bottom:8px;}
.kpi .stat-value{font-size:19px;}
.bar-row{display:flex; align-items:center; gap:10px; margin-bottom:10px;}
.bar-label{width:90px; font-size:11.5px; color:var(--muted); font-family:'IBM Plex Mono'; flex-shrink:0;}
.bar-track{flex:1; height:18px; background:var(--panel-2); border-radius:4px; overflow:hidden; position:relative;}
.bar-fill{height:100%; border-radius:4px; transition:width .4s ease;}
.bar-fill.bull{background:var(--bull);}
.bar-fill.bear{background:var(--bear);}
.bar-val{width:64px; text-align:right; font-size:11.5px; font-family:'IBM Plex Mono'; color:var(--text); flex-shrink:0;}

.calendar{display:grid; grid-template-columns:repeat(7,1fr); gap:4px;}
.cal-cell{
  aspect-ratio:1; border-radius:5px; display:flex; align-items:center; justify-content:center;
  font-size:10px; font-family:'IBM Plex Mono'; color:var(--dim); border:1px solid var(--line-soft);
}
.cal-cell.has-data{color:var(--text); font-weight:600; border-color:transparent;}

.footer-note{
  text-align:center; color:var(--dim); font-size:11.5px; margin-top:28px; line-height:1.7;
}
.footer-note code{
  background:var(--panel); padding:1px 6px; border-radius:4px; font-family:'IBM Plex Mono'; color:var(--muted);
}

@media (max-width: 900px){
  .equity-strip{grid-template-columns:repeat(2,1fr); gap:14px;}
  .equity-strip > div{border-right:none; padding:0;}
  .form-grid{grid-template-columns:repeat(2,1fr);}
  .field.span2, .field.span3, .field.span6{grid-column:span 2;}
  .report-grid{grid-template-columns:1fr;}
  .kpi-grid{grid-template-columns:repeat(2,1fr);}
}
</style>
</head>
<body>

<div class="shell">

  <div class="header">
    <div class="brand">
      <div class="brand-mark">L</div>
      <div>
        <h1>Ledger</h1>
        <div class="sub">Forex · Metals · Oil — Trading Journal</div>
      </div>
    </div>
    <div class="session-clock">
      <div class="time mono" id="clockTime">--:--:--</div>
      <div id="clockDate">—</div>
    </div>
  </div>

  <div class="equity-strip">
    <div>
      <div class="stat-label">Equity Curve (cumulative P&L)</div>
      <svg id="equitySpark" width="100%" height="46" viewBox="0 0 400 46" preserveAspectRatio="none"></svg>
    </div>
    <div>
      <div class="stat-label">Net P&L</div>
      <div class="stat-value" id="kpiNetPnl">0.00</div>
      <div class="stat-sub" id="kpiNetPnlSub">— all time</div>
    </div>
    <div>
      <div class="stat-label">Win Rate</div>
      <div class="stat-value" id="kpiWinRate">0%</div>
      <div class="stat-sub" id="kpiWinRateSub">0W / 0L</div>
    </div>
    <div>
      <div class="stat-label">Profit Factor</div>
      <div class="stat-value" id="kpiPF">0.00</div>
      <div class="stat-sub">gross win ÷ gross loss</div>
    </div>
    <div>
      <div class="stat-label">Avg R</div>
      <div class="stat-value" id="kpiAvgR">0.00R</div>
      <div class="stat-sub">per closed trade</div>
    </div>
  </div>

  <div class="tabs">
    <div class="tab active" data-view="journal">Journal</div>
    <div class="tab" data-view="report">Report</div>
  </div>

  <!-- ===================== JOURNAL VIEW ===================== -->
  <div class="view active" id="view-journal">

    <div class="panel">
      <div class="panel-head">
        <h2>Log a Trade</h2>
        <div class="hint">Fields marked with a label are required except notes</div>
      </div>

      <div class="form-grid">
        <div class="field span2">
          <label>Instrument</label>
          <select id="f-instrument">
            <optgroup label="Forex">
              <option>EUR/USD</option><option>GBP/USD</option><option>USD/JPY</option>
              <option>USD/CHF</option><option>AUD/USD</option><option>USD/CAD</option>
              <option>NZD/USD</option><option>EUR/GBP</option><option>EUR/JPY</option>
              <option>GBP/JPY</option>
            </optgroup>
            <optgroup label="Metals">
              <option>XAU/USD (Gold)</option><option>XAG/USD (Silver)</option>
              <option>XPT/USD (Platinum)</option><option>XPD/USD (Palladium)</option>
            </optgroup>
            <optgroup label="Oil">
              <option>WTI Crude (USOIL)</option><option>Brent Crude (UKOIL)</option>
              <option>Natural Gas</option>
            </optgroup>
            <option value="__custom">+ Custom symbol…</option>
          </select>
        </div>
        <div class="field" id="customInstrumentWrap" style="display:none;">
          <label>Custom Symbol</label>
          <input type="text" id="f-instrument-custom" placeholder="e.g. USD/SGD">
        </div>
        <div class="field">
          <label>Direction</label>
          <div class="dir-toggle">
            <div class="dir-btn long active" data-dir="long">LONG</div>
            <div class="dir-btn short" data-dir="short">SHORT</div>
          </div>
        </div>
        <div class="field">
          <label>Date</label>
          <input type="date" id="f-date">
        </div>
        <div class="field">
          <label>Lot Size</label>
          <input type="number" id="f-lots" step="0.01" placeholder="1.00">
        </div>
        <div class="field">
          <label>Entry Price</label>
          <input type="number" id="f-entry" step="any" placeholder="0.00000">
        </div>

        <div class="field">
          <label>Exit Price</label>
          <input type="number" id="f-exit" step="any" placeholder="0.00000">
        </div>
        <div class="field">
          <label>Stop Loss</label>
          <input type="number" id="f-sl" step="any" placeholder="optional">
        </div>
        <div class="field">
          <label>Take Profit</label>
          <input type="number" id="f-tp" step="any" placeholder="optional">
        </div>
        <div class="field">
          <label>P&L (account currency)</label>
          <input type="number" id="f-pnl" step="any" placeholder="e.g. 125.40 or -80">
        </div>
        <div class="field">
          <label>Strategy / Setup</label>
          <input type="text" id="f-strategy" placeholder="e.g. Breakout, NFP fade">
        </div>
        <div class="field">
          <label>R Multiple (optional)</label>
          <input type="number" id="f-r" step="any" placeholder="e.g. 2.0">
        </div>

        <div class="field span6">
          <label>Notes</label>
          <textarea id="f-notes" placeholder="Reasoning, mistakes, market context…"></textarea>
        </div>
      </div>

      <div class="btn-row">
        <button class="btn btn-ghost" id="clearFormBtn">Clear</button>
        <button class="btn btn-primary" id="addTradeBtn">Add Trade</button>
      </div>
    </div>

    <div class="panel">
      <div class="panel-head">
        <h2>Trade Log</h2>
        <div class="filter-row" id="classFilters">
          <div class="chip active" data-class="all">All</div>
          <div class="chip" data-class="fx"><span class="dot" style="background:var(--fx)"></span>Forex</div>
          <div class="chip" data-class="metal"><span class="dot" style="background:var(--metal)"></span>Metals</div>
          <div class="chip" data-class="oil"><span class="dot" style="background:var(--oil)"></span>Oil</div>
        </div>
      </div>
      <div class="table-wrap">
        <table id="tradeTable">
          <thead>
            <tr>
              <th>Date</th><th>Instrument</th><th>Dir</th><th>Lots</th>
              <th>Entry</th><th>Exit</th><th>SL</th><th>TP</th>
              <th>P&L</th><th>R</th><th>Strategy</th><th>Notes</th><th></th>
            </tr>
          </thead>
          <tbody id="tradeTableBody"></tbody>
        </table>
        <div class="empty-state" id="emptyState">
          <div class="glyph">◇</div>
          <div class="title">No trades logged yet</div>
          <div class="desc">Add your first trade above — it'll show up here and feed the report.</div>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================== REPORT VIEW ===================== -->
  <div class="view" id="view-report">

    <div class="kpi-grid">
      <div class="kpi">
        <div class="stat-label">Total Trades</div>
        <div class="stat-value" id="rTotal">0</div>
      </div>
      <div class="kpi">
        <div class="stat-label">Gross Profit</div>
        <div class="stat-value pos" id="rGrossProfit">0.00</div>
      </div>
      <div class="kpi">
        <div class="stat-label">Gross Loss</div>
        <div class="stat-value neg" id="rGrossLoss">0.00</div>
      </div>
      <div class="kpi">
        <div class="stat-label">Best / Worst Trade</div>
        <div class="stat-value" id="rBestWorst" style="font-size:14px;">—</div>
      </div>
    </div>

    <div class="report-grid" style="margin-bottom:18px;">
      <div class="panel">
        <div class="panel-head"><h2>P&L by Instrument Class</h2></div>
        <div id="classBreakdown"></div>
      </div>
      <div class="panel">
        <div class="panel-head"><h2>P&L by Instrument</h2></div>
        <div id="instrumentBreakdown" style="max-height:220px; overflow-y:auto;"></div>
      </div>
    </div>

    <div class="report-grid" style="margin-bottom:18px;">
      <div class="panel">
        <div class="panel-head"><h2>Long vs Short</h2></div>
        <div id="dirBreakdown"></div>
      </div>
      <div class="panel">
        <div class="panel-head"><h2>By Strategy</h2></div>
        <div id="strategyBreakdown" style="max-height:220px; overflow-y:auto;"></div>
      </div>
    </div>

    <div class="panel">
      <div class="panel-head">
        <h2>Export</h2>
        <div class="hint">Download your journal for backup or external analysis</div>
      </div>
      <div class="btn-row" style="justify-content:flex-start;">
        <button class="btn" id="exportCsvBtn">Export CSV</button>
        <button class="btn" id="exportJsonBtn">Export JSON (full backup)</button>
        <button class="btn btn-ghost" id="importJsonBtn">Import JSON backup</button>
        <input type="file" id="importFileInput" accept=".json" style="display:none;">
      </div>
    </div>
  </div>

  <div class="footer-note">
    All data is stored locally in this browser via <code>localStorage</code> — nothing leaves your machine.<br>
    Export a JSON backup periodically if you want a portable copy of your journal.
  </div>

</div>

<script>
(function(){
  const STORAGE_KEY = 'ledger_trades_v1';
  let trades = [];
  let activeClassFilter = 'all';
  let activeDir = 'long';

  // ---------- Persistence ----------
  function load(){
    try{
      const raw = localStorage.getItem(STORAGE_KEY);
      trades = raw ? JSON.parse(raw) : [];
    }catch(e){ trades = []; }
  }
  function save(){
    localStorage.setItem(STORAGE_KEY, JSON.stringify(trades));
  }

  // ---------- Helpers ----------
  function classify(instrument){
    const s = instrument.toUpperCase();
    if(s.includes('XAU')||s.includes('XAG')||s.includes('XPT')||s.includes('XPD')||s.includes('GOLD')||s.includes('SILVER')||s.includes('PLATINUM')||s.includes('PALLADIUM')) return 'metal';
    if(s.includes('OIL')||s.includes('WTI')||s.includes('BRENT')||s.includes('GAS')) return 'oil';
    return 'fx';
  }
  function classLabel(c){ return c==='fx'?'FX':c==='metal'?'Metal':'Oil'; }
  function fmt(n){
    if(n===null||n===undefined||isNaN(n)) return '—';
    const sign = n>0?'+':'';
    return sign + Number(n).toFixed(2);
  }
  function fmtPrice(n){
    if(n===null||n===undefined||n===''||isNaN(n)) return '—';
    return Number(n).toString();
  }
  function uid(){ return 't_' + Date.now() + '_' + Math.random().toString(36).slice(2,8); }
  function todayISO(){ return new Date().toISOString().slice(0,10); }

  // ---------- Clock ----------
  function tickClock(){
    const now = new Date();
    document.getElementById('clockTime').textContent = now.toLocaleTimeString();
    document.getElementById('clockDate').textContent = now.toLocaleDateString(undefined,{weekday:'short', year:'numeric', month:'short', day:'numeric'});
  }
  tickClock(); setInterval(tickClock, 1000);

  // ---------- Form interactions ----------
  document.getElementById('f-date').value = todayISO();

  document.getElementById('f-instrument').addEventListener('change', (e)=>{
    document.getElementById('customInstrumentWrap').style.display = e.target.value === '__custom' ? 'flex' : 'none';
  });

  document.querySelectorAll('.dir-btn').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      document.querySelectorAll('.dir-btn').forEach(b=>b.classList.remove('active'));
      btn.classList.add('active');
      activeDir = btn.dataset.dir;
    });
  });

  function clearForm(){
    document.getElementById('f-instrument').value = 'EUR/USD';
    document.getElementById('customInstrumentWrap').style.display='none';
    document.getElementById('f-instrument-custom').value='';
    document.getElementById('f-date').value = todayISO();
    document.getElementById('f-lots').value='';
    document.getElementById('f-entry').value='';
    document.getElementById('f-exit').value='';
    document.getElementById('f-sl').value='';
    document.getElementById('f-tp').value='';
    document.getElementById('f-pnl').value='';
    document.getElementById('f-strategy').value='';
    document.getElementById('f-r').value='';
    document.getElementById('f-notes').value='';
    document.querySelectorAll('.dir-btn').forEach(b=>b.classList.remove('active'));
    document.querySelector('.dir-btn.long').classList.add('active');
    activeDir = 'long';
  }
  document.getElementById('clearFormBtn').addEventListener('click', clearForm);

  document.getElementById('addTradeBtn').addEventListener('click', ()=>{
    const instSel = document.getElementById('f-instrument').value;
    const instrument = instSel === '__custom'
      ? document.getElementById('f-instrument-custom').value.trim()
      : instSel;
    const date = document.getElementById('f-date').value;
    const pnlRaw = document.getElementById('f-pnl').value;

    if(!instrument){ alert('Please enter an instrument.'); return; }
    if(!date){ alert('Please select a date.'); return; }
    if(pnlRaw === ''){ alert('Please enter the P&L for this trade.'); return; }

    const trade = {
      id: uid(),
      date,
      instrument,
      cls: classify(instrument),
      dir: activeDir,
      lots: parseFloat(document.getElementById('f-lots').value) || null,
      entry: document.getElementById('f-entry').value,
      exit: document.getElementById('f-exit').value,
      sl: document.getElementById('f-sl').value,
      tp: document.getElementById('f-tp').value,
      pnl: parseFloat(pnlRaw),
      r: document.getElementById('f-r').value !== '' ? parseFloat(document.getElementById('f-r').value) : null,
      strategy: document.getElementById('f-strategy').value.trim(),
      notes: document.getElementById('f-notes').value.trim(),
      createdAt: Date.now()
    };
    trades.push(trade);
    save();
    clearForm();
    renderAll();
  });

  // ---------- Filters ----------
  document.getElementById('classFilters').addEventListener('click', (e)=>{
    const chip = e.target.closest('.chip');
    if(!chip) return;
    document.querySelectorAll('#classFilters .chip').forEach(c=>c.classList.remove('active'));
    chip.classList.add('active');
    activeClassFilter = chip.dataset.class;
    renderTable();
  });

  // ---------- Delete ----------
  function deleteTrade(id){
    if(!confirm('Delete this trade entry? This cannot be undone.')) return;
    trades = trades.filter(t=>t.id!==id);
    save();
    renderAll();
  }

  // ---------- Render: Table ----------
  function renderTable(){
    const tbody = document.getElementById('tradeTableBody');
    const empty = document.getElementById('emptyState');
    const filtered = trades
      .filter(t=> activeClassFilter==='all' || t.cls===activeClassFilter)
      .sort((a,b)=> new Date(b.date) - new Date(a.date) || b.createdAt - a.createdAt);

    if(filtered.length===0){
      tbody.innerHTML='';
      empty.style.display='block';
      return;
    }
    empty.style.display='none';

    tbody.innerHTML = filtered.map(t=>{
      const pnlClass = t.pnl>0 ? 'pnl-pos' : t.pnl<0 ? 'pnl-neg' : '';
      return `<tr>
        <td>${t.date}</td>
        <td><span class="class-tag ${t.cls}">${classLabel(t.cls)}</span> ${escapeHtml(t.instrument)}</td>
        <td><span class="badge ${t.dir}">${t.dir==='long'?'LONG':'SHORT'}</span></td>
        <td>${t.lots ?? '—'}</td>
        <td>${fmtPrice(t.entry)}</td>
        <td>${fmtPrice(t.exit)}</td>
        <td>${fmtPrice(t.sl)}</td>
        <td>${fmtPrice(t.tp)}</td>
        <td class="${pnlClass}">${fmt(t.pnl)}</td>
        <td>${t.r!==null ? t.r.toFixed(2)+'R' : '—'}</td>
        <td>${escapeHtml(t.strategy)||'—'}</td>
        <td class="notes-cell">${escapeHtml(t.notes)||''}</td>
        <td><div class="row-actions"><button class="icon-btn del" data-id="${t.id}" title="Delete">✕</button></div></td>
      </tr>`;
    }).join('');

    tbody.querySelectorAll('.icon-btn.del').forEach(btn=>{
      btn.addEventListener('click', ()=> deleteTrade(btn.dataset.id));
    });
  }

  function escapeHtml(s){
    if(!s) return '';
    return s.replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
  }

  // ---------- Render: KPI strip ----------
  function renderKpis(){
    const closed = trades; // all logged trades have a pnl
    const net = closed.reduce((s,t)=>s+t.pnl,0);
    const wins = closed.filter(t=>t.pnl>0);
    const losses = closed.filter(t=>t.pnl<0);
    const winRate = closed.length ? (wins.length/closed.length*100) : 0;
    const grossWin = wins.reduce((s,t)=>s+t.pnl,0);
    const grossLoss = Math.abs(losses.reduce((s,t)=>s+t.pnl,0));
    const pf = grossLoss>0 ? grossWin/grossLoss : (grossWin>0 ? Infinity : 0);
    const rs = closed.filter(t=>t.r!==null).map(t=>t.r);
    const avgR = rs.length ? rs.reduce((a,b)=>a+b,0)/rs.length : 0;

    const netEl = document.getElementById('kpiNetPnl');
    netEl.textContent = fmt(net);
    netEl.className = 'stat-value ' + (net>0?'pos':net<0?'neg':'');
    document.getElementById('kpiNetPnlSub').textContent = `${closed.length} trade${closed.length!==1?'s':''} logged`;

    document.getElementById('kpiWinRate').textContent = closed.length ? winRate.toFixed(1)+'%' : '0%';
    document.getElementById('kpiWinRateSub').textContent = `${wins.length}W / ${losses.length}L`;

    document.getElementById('kpiPF').textContent = isFinite(pf) ? pf.toFixed(2) : '∞';
    document.getElementById('kpiAvgR').textContent = (avgR>=0?'+':'') + avgR.toFixed(2) + 'R';

    renderSparkline(closed);
  }

  function renderSparkline(closed){
    const svg = document.getElementById('equitySpark');
    if(closed.length===0){
      svg.innerHTML = `<line x1="0" y1="23" x2="400" y2="23" stroke="#2A2E38" stroke-width="1.5" stroke-dasharray="4 4"/>`;
      return;
    }
    const sorted = [...closed].sort((a,b)=> new Date(a.date)-new Date(b.date) || a.createdAt-b.createdAt);
    let cum = 0;
    const pts = sorted.map(t=>{ cum += t.pnl; return cum; });
    const min = Math.min(0, ...pts);
    const max = Math.max(0, ...pts);
    const range = (max-min) || 1;
    const W = 400, H = 46, pad = 4;
    const stepX = pts.length>1 ? (W-2*pad)/(pts.length-1) : 0;
    const coords = pts.map((v,i)=>{
      const x = pad + i*stepX;
      const y = H - pad - ((v-min)/range)*(H-2*pad);
      return [x,y];
    });
    const lastVal = pts[pts.length-1];
    const lineColor = lastVal>=0 ? '#3DDC97' : '#FF6B6B';
    const pathD = coords.map((c,i)=> (i===0?'M':'L')+c[0].toFixed(1)+','+c[1].toFixed(1)).join(' ');
    const zeroY = H - pad - ((0-min)/range)*(H-2*pad);
    const areaD = pathD + ` L${coords[coords.length-1][0].toFixed(1)},${zeroY.toFixed(1)} L${coords[0][0].toFixed(1)},${zeroY.toFixed(1)} Z`;

    svg.innerHTML = `
      <defs>
        <linearGradient id="sparkFill" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="${lineColor}" stop-opacity="0.25"/>
          <stop offset="100%" stop-color="${lineColor}" stop-opacity="0"/>
        </linearGradient>
      </defs>
      <line x1="0" y1="${zeroY.toFixed(1)}" x2="${W}" y2="${zeroY.toFixed(1)}" stroke="#2A2E38" stroke-width="1" stroke-dasharray="3 3"/>
      <path d="${areaD}" fill="url(#sparkFill)" stroke="none"/>
      <path d="${pathD}" fill="none" stroke="${lineColor}" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/>
      <circle cx="${coords[coords.length-1][0].toFixed(1)}" cy="${coords[coords.length-1][1].toFixed(1)}" r="3" fill="${lineColor}"/>
    `;
  }

  // ---------- Render: Report ----------
  function renderReport(){
    const closed = trades;
    document.getElementById('rTotal').textContent = closed.length;

    const wins = closed.filter(t=>t.pnl>0);
    const losses = closed.filter(t=>t.pnl<0);
    const grossWin = wins.reduce((s,t)=>s+t.pnl,0);
    const grossLoss = Math.abs(losses.reduce((s,t)=>s+t.pnl,0));
    document.getElementById('rGrossProfit').textContent = fmt(grossWin);
    document.getElementById('rGrossLoss').textContent = fmt(-grossLoss);

    if(closed.length){
      const best = closed.reduce((a,b)=> a.pnl>b.pnl?a:b);
      const worst = closed.reduce((a,b)=> a.pnl<b.pnl?a:b);
      document.getElementById('rBestWorst').innerHTML =
        `<span class="pnl-pos">${fmt(best.pnl)}</span> / <span class="pnl-neg">${fmt(worst.pnl)}</span>`;
    } else {
      document.getElementById('rBestWorst').textContent = '—';
    }

    // class breakdown
    const classes = ['fx','metal','oil'];
    const classColors = {fx:'var(--fx)', metal:'var(--metal)', oil:'var(--oil)'};
    let maxAbs = 0;
    const classStats = classes.map(c=>{
      const ts = closed.filter(t=>t.cls===c);
      const pnl = ts.reduce((s,t)=>s+t.pnl,0);
      maxAbs = Math.max(maxAbs, Math.abs(pnl));
      return {c, pnl, count: ts.length};
    });
    document.getElementById('classBreakdown').innerHTML = classStats.map(s=>{
      const pct = maxAbs>0 ? Math.abs(s.pnl)/maxAbs*100 : 0;
      return `<div class="bar-row">
        <div class="bar-label">${classLabel(s.c)} (${s.count})</div>
        <div class="bar-track"><div class="bar-fill ${s.pnl>=0?'bull':'bear'}" style="width:${pct}%; background:${s.pnl>=0?'var(--bull)':'var(--bear)'};"></div></div>
        <div class="bar-val ${s.pnl>0?'pnl-pos':s.pnl<0?'pnl-neg':''}">${fmt(s.pnl)}</div>
      </div>`;
    }).join('') || '<div style="color:var(--dim); font-size:12px;">No trades yet.</div>';

    // instrument breakdown
    const byInstrument = {};
    closed.forEach(t=>{
      byInstrument[t.instrument] = byInstrument[t.instrument] || {pnl:0,count:0,cls:t.cls};
      byInstrument[t.instrument].pnl += t.pnl;
      byInstrument[t.instrument].count += 1;
    });
    const instArr = Object.entries(byInstrument).sort((a,b)=> b[1].pnl - a[1].pnl);
    const maxInstAbs = Math.max(1, ...instArr.map(([,v])=>Math.abs(v.pnl)));
    document.getElementById('instrumentBreakdown').innerHTML = instArr.map(([name,v])=>{
      const pct = Math.abs(v.pnl)/maxInstAbs*100;
      return `<div class="bar-row">
        <div class="bar-label" title="${escapeHtml(name)}">${escapeHtml(name)}</div>
        <div class="bar-track"><div class="bar-fill" style="width:${pct}%; background:${v.pnl>=0?'var(--bull)':'var(--bear)'};"></div></div>
        <div class="bar-val ${v.pnl>0?'pnl-pos':v.pnl<0?'pnl-neg':''}">${fmt(v.pnl)}</div>
      </div>`;
    }).join('') || '<div style="color:var(--dim); font-size:12px;">No trades yet.</div>';

    // direction breakdown
    const longT = closed.filter(t=>t.dir==='long');
    const shortT = closed.filter(t=>t.dir==='short');
    const longPnl = longT.reduce((s,t)=>s+t.pnl,0);
    const shortPnl = shortT.reduce((s,t)=>s+t.pnl,0);
    const maxDirAbs = Math.max(1, Math.abs(longPnl), Math.abs(shortPnl));
    document.getElementById('dirBreakdown').innerHTML = `
      <div class="bar-row">
        <div class="bar-label">Long (${longT.length})</div>
        <div class="bar-track"><div class="bar-fill" style="width:${Math.abs(longPnl)/maxDirAbs*100}%; background:${longPnl>=0?'var(--bull)':'var(--bear)'};"></div></div>
        <div class="bar-val ${longPnl>0?'pnl-pos':longPnl<0?'pnl-neg':''}">${fmt(longPnl)}</div>
      </div>
      <div class="bar-row">
        <div class="bar-label">Short (${shortT.length})</div>
        <div class="bar-track"><div class="bar-fill" style="width:${Math.abs(shortPnl)/maxDirAbs*100}%; background:${shortPnl>=0?'var(--bull)':'var(--bear)'};"></div></div>
        <div class="bar-val ${shortPnl>0?'pnl-pos':shortPnl<0?'pnl-neg':''}">${fmt(shortPnl)}</div>
      </div>`;

    // strategy breakdown
    const byStrategy = {};
    closed.forEach(t=>{
      const key = t.strategy || '(unspecified)';
      byStrategy[key] = byStrategy[key] || {pnl:0,count:0};
      byStrategy[key].pnl += t.pnl;
      byStrategy[key].count += 1;
    });
    const stratArr = Object.entries(byStrategy).sort((a,b)=> b[1].pnl - a[1].pnl);
    const maxStratAbs = Math.max(1, ...stratArr.map(([,v])=>Math.abs(v.pnl)));
    document.getElementById('strategyBreakdown').innerHTML = stratArr.map(([name,v])=>{
      const pct = Math.abs(v.pnl)/maxStratAbs*100;
      return `<div class="bar-row">
        <div class="bar-label" title="${escapeHtml(name)}">${escapeHtml(name)} (${v.count})</div>
        <div class="bar-track"><div class="bar-fill" style="width:${pct}%; background:${v.pnl>=0?'var(--bull)':'var(--bear)'};"></div></div>
        <div class="bar-val ${v.pnl>0?'pnl-pos':v.pnl<0?'pnl-neg':''}">${fmt(v.pnl)}</div>
      </div>`;
    }).join('') || '<div style="color:var(--dim); font-size:12px;">No trades yet.</div>';
  }

  function renderAll(){
    renderTable();
    renderKpis();
    renderReport();
  }

  // ---------- Tabs ----------
  document.querySelectorAll('.tab').forEach(tab=>{
    tab.addEventListener('click', ()=>{
      document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
      document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));
      tab.classList.add('active');
      document.getElementById('view-'+tab.dataset.view).classList.add('active');
    });
  });

  // ---------- Export / Import ----------
  document.getElementById('exportCsvBtn').addEventListener('click', ()=>{
    if(trades.length===0){ alert('No trades to export yet.'); return; }
    const headers = ['date','instrument','class','direction','lots','entry','exit','sl','tp','pnl','r','strategy','notes'];
    const rows = trades.map(t=>[
      t.date, t.instrument, classLabel(t.cls), t.dir, t.lots??'', t.entry, t.exit, t.sl, t.tp, t.pnl, t.r??'', t.strategy, (t.notes||'').replace(/"/g,'""')
    ]);
    const csv = [headers.join(',')].concat(
      rows.map(r=> r.map(cell=> `"${String(cell)}"`).join(','))
    ).join('\n');
    downloadFile(csv, 'ledger-trades.csv', 'text/csv');
  });

  document.getElementById('exportJsonBtn').addEventListener('click', ()=>{
    downloadFile(JSON.stringify(trades, null, 2), 'ledger-backup.json', 'application/json');
  });

  function downloadFile(content, filename, mime){
    const blob = new Blob([content], {type: mime});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = filename;
    document.body.appendChild(a); a.click(); document.body.removeChild(a);
    URL.revokeObjectURL(url);
  }

  document.getElementById('importJsonBtn').addEventListener('click', ()=>{
    document.getElementById('importFileInput').click();
  });
  document.getElementById('importFileInput').addEventListener('change', (e)=>{
    const file = e.target.files[0];
    if(!file) return;
    const reader = new FileReader();
    reader.onload = (ev)=>{
      try{
        const data = JSON.parse(ev.target.result);
        if(!Array.isArray(data)) throw new Error('Invalid format');
        if(trades.length>0 && !confirm(`Import will merge ${data.length} trades with your existing ${trades.length} trades. Continue?`)) return;
        const existingIds = new Set(trades.map(t=>t.id));
        data.forEach(t=>{
          if(!t.id || existingIds.has(t.id)) t.id = uid();
          if(!t.cls) t.cls = classify(t.instrument||'');
          trades.push(t);
        });
        save();
        renderAll();
        alert('Import complete.');
      }catch(err){
        alert('Could not import file — make sure it is a valid Ledger JSON backup.');
      }
      e.target.value = '';
    };
    reader.readAsText(file);
  });

  // ---------- Init ----------
  load();
  renderAll();
})();
</script>
</body>
</html>
