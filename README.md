# Even-OddPro- 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Even/Odd Pro — Live Signal Engine</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'Inter', sans-serif;
  background: #0f1117;
  color: #e2e8f0;
  min-height: 100vh;
}
.mono { font-family: 'JetBrains Mono', monospace; }

/* ── HEADER ── */
.header {
  position: sticky; top: 0; z-index: 50;
  background: #0f1117;
  border-bottom: 1px solid #1e293b;
  padding: 14px 20px;
  display: flex; align-items: center; justify-content: space-between;
}
.header-title {
  font-size: 1.25rem; font-weight: 900;
  color: #f5d20a;
  letter-spacing: -0.02em;
  line-height: 1.2;
}
.header-title span { display: block; font-size: 0.85rem; font-weight: 600; color: #94a3b8; }
.conn-dot {
  width: 10px; height: 10px; border-radius: 50%;
  background: #f59e0b;
  box-shadow: 0 0 6px #f59e0b;
  display: inline-block;
  animation: blink 1s infinite;
}
.conn-dot.live { background: #10b981; box-shadow: 0 0 8px #10b981; animation: none; }
.conn-dot.err  { background: #ef4444; box-shadow: 0 0 8px #ef4444; animation: none; }
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }

/* ── TOKEN PANEL ── */
.token-panel {
  margin: 16px;
  background: #1a2236;
  border: 1px solid #334155;
  border-radius: 16px;
  padding: 20px;
}
.token-panel h3 { font-size: 0.9rem; font-weight: 700; margin-bottom: 4px; }
.token-panel p  { font-size: 0.75rem; color: #64748b; margin-bottom: 14px; }
.token-row { display: flex; gap: 10px; }
.token-input {
  flex: 1;
  background: #0f1117; border: 1px solid #334155; border-radius: 10px;
  padding: 10px 14px; color: #fff; font-size: 0.82rem;
  outline: none; transition: border 0.2s;
}
.token-input:focus { border-color: #6366f1; }
.btn-connect {
  background: #6366f1; color: #fff; font-weight: 700;
  border: none; border-radius: 10px; padding: 10px 18px;
  cursor: pointer; font-size: 0.85rem; white-space: nowrap;
  transition: background 0.2s;
}
.btn-connect:hover { background: #4f46e5; }
.btn-connect:disabled { opacity: 0.5; cursor: not-allowed; }
.msg { margin-top: 10px; font-size: 0.78rem; padding: 8px 12px; border-radius: 8px; display: none; }
.msg.err { background: rgba(239,68,68,0.12); border:1px solid rgba(239,68,68,0.25); color: #fca5a5; display: block; }
.msg.ok  { background: rgba(16,185,129,0.12); border:1px solid rgba(16,185,129,0.25); color: #6ee7b7; display: block; }

/* ── GRID HEADING ── */
.section-head {
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 16px 10px;
  font-size: 0.72rem; color: #64748b; text-transform: uppercase; letter-spacing: 0.08em;
}
.utc-clock { font-family: 'JetBrains Mono', monospace; color: #94a3b8; font-size: 0.72rem; }

/* ── MARKET CARDS GRID ── */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 12px;
  padding: 0 16px 100px;
}

/* ── SINGLE CARD ── */
.card {
  background: #1a2236;
  border: 1px solid #1e293b;
  border-radius: 16px;
  padding: 16px 12px 14px;
  display: flex; flex-direction: column; align-items: center;
  gap: 10px;
  transition: border-color 0.3s, box-shadow 0.3s;
  position: relative; overflow: hidden;
}
.card.active-even { border-color: rgba(16,185,129,0.4); box-shadow: 0 0 20px rgba(16,185,129,0.08); }
.card.active-odd  { border-color: rgba(245,158,11,0.4);  box-shadow: 0 0 20px rgba(245,158,11,0.08); }
.card.trade-even  { border-color: #10b981; box-shadow: 0 0 28px rgba(16,185,129,0.2); }
.card.trade-odd   { border-color: #f59e0b; box-shadow: 0 0 28px rgba(245,158,11,0.2); }

.card-market {
  font-size: 0.72rem; font-weight: 700; color: #94a3b8;
  text-align: center; letter-spacing: 0.04em;
  text-transform: uppercase;
}
.card-price {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.65rem; color: #475569;
}

/* ── SIGNAL CIRCLE ── */
.circle-wrap { position: relative; width: 80px; height: 80px; }
.circle-bg {
  width: 80px; height: 80px; border-radius: 50%;
  border: 3px solid #2d3a4f;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  transition: all 0.4s ease;
  position: relative;
}
/* countdown arc */
.circle-bg svg {
  position: absolute; top: -3px; left: -3px;
  width: 86px; height: 86px;
  transform: rotate(-90deg);
}
.circle-bg svg circle {
  fill: none; stroke-width: 3;
  stroke-dasharray: 245;
  stroke-linecap: round;
  transition: stroke-dashoffset 1s linear, stroke 0.4s;
}

/* phase: countdown */
.circle-bg.phase-count { background: #111827; border-color: #2d3a4f; }
.circle-count-num { font-size: 1.4rem; font-weight: 800; color: #cbd5e1; line-height: 1; }
.circle-count-unit { font-size: 0.55rem; color: #475569; letter-spacing: 0.05em; }

/* phase: signal */
.circle-bg.phase-signal-even { background: rgba(16,185,129,0.12); border-color: rgba(16,185,129,0.5); }
.circle-bg.phase-signal-odd  { background: rgba(245,158,11,0.12);  border-color: rgba(245,158,11,0.5); }
/* high confidence = bright fill */
.circle-bg.high-even { background: #10b981; border-color: #10b981; }
.circle-bg.high-odd  { background: #f5d20a; border-color: #f5d20a; }

.circle-label { font-size: 0.5rem; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; line-height: 1; }
.circle-digit { font-size: 1.5rem; font-weight: 900; line-height: 1; }

/* dark text on bright fills */
.circle-bg.high-even .circle-label,
.circle-bg.high-even .circle-digit { color: #fff; }
.circle-bg.high-odd  .circle-label,
.circle-bg.high-odd  .circle-digit { color: #1a1a00; }
/* subdued text on dim fills */
.circle-bg.phase-signal-even .circle-label { color: #10b981; }
.circle-bg.phase-signal-even .circle-digit { color: #10b981; }
.circle-bg.phase-signal-odd  .circle-label { color: #f5d20a; }
.circle-bg.phase-signal-odd  .circle-digit { color: #f5d20a; }

/* ── CONFIDENCE % ── */
.card-conf {
  font-size: 0.9rem; font-weight: 800; color: #94a3b8;
  transition: color 0.3s;
}
.card-conf.even { color: #10b981; }
.card-conf.odd  { color: #f5d20a; }

/* ── STATUS TEXT ── */
.card-status {
  font-size: 0.72rem; font-weight: 700; color: #475569;
  text-align: center; letter-spacing: 0.04em; text-transform: uppercase;
  transition: color 0.3s;
}
.card-status.countdown { color: #64748b; }
.card-status.entry     { color: #f5d20a; }
.card-status.trade     { color: #f5d20a; font-size: 1rem; font-weight: 900; letter-spacing: 0.1em; }

/* ── FLASH ANIMATION on TRADE ── */
@keyframes trade-flash { 0%,100%{opacity:1} 50%{opacity:0.4} }
.card-status.trade { animation: trade-flash 0.8s ease infinite; }

/* ── BOTTOM NAV placeholder ── */
.bottom-bar {
  position: fixed; bottom: 0; left: 0; right: 0;
  background: #0f1117; border-top: 1px solid #1e293b;
  padding: 12px 20px;
  display: flex; align-items: center; justify-content: space-between;
  font-size: 0.72rem; color: #475569;
}
.stat-pill {
  background: #1a2236; border: 1px solid #1e293b;
  border-radius: 20px; padding: 5px 12px;
  font-size: 0.7rem; font-weight: 600;
}
.stat-pill span { color: #f5d20a; }
</style>
</head>
<body>

<!-- HEADER -->
<div class="header">
  <div>
    <div class="header-title">Even/Odd Pro<span>Live Signal Engine</span></div>
  </div>
  <div style="display:flex;align-items:center;gap:8px;">
    <span id="conn-dot" class="conn-dot"></span>
    <span id="conn-label" style="font-size:0.72rem;color:#f59e0b;">OFFLINE</span>
  </div>
</div>

<!-- TOKEN PANEL -->
<div class="token-panel" id="token-panel">
  <h3>Connect to Deriv</h3>
  <p>Enter your API token to start live signals across all markets.</p>
  <div class="token-row">
    <input type="password" id="token-input" class="token-input" placeholder="Paste Deriv API token…" autocomplete="off">
    <button class="btn-connect" id="btn-connect" onclick="doConnect()">Connect</button>
  </div>
  <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px;">
    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;font-size:0.72rem;color:#64748b;">
      <input type="checkbox" id="save-tok" style="accent-color:#6366f1;"> Remember on this device
    </label>
    <a href="https://app.deriv.com/account/api-token" target="_blank" style="font-size:0.72rem;color:#6366f1;">Get token →</a>
  </div>
  <div class="msg" id="err-msg"></div>
  <div class="msg" id="ok-msg"></div>
</div>

<!-- SECTION HEADING -->
<div class="section-head">
  <span>All Markets — Even/Odd Signals</span>
  <span class="utc-clock" id="utc-clock">--:--:-- UTC</span>
</div>

<!-- CARDS -->
<div class="cards-grid" id="cards-grid">
  <!-- populated by JS -->
</div>

<!-- BOTTOM BAR -->
<div class="bottom-bar">
  <div class="stat-pill">Signals today: <span id="stat-sigs">0</span></div>
  <div class="stat-pill">Wins: <span id="stat-wins">0</span> &nbsp;|&nbsp; Losses: <span id="stat-losses">0</span></div>
  <div class="stat-pill">Win rate: <span id="stat-wr">--%</span></div>
</div>

<script>
// ─────────────────────────────────────────────────────
// CONFIG
// ─────────────────────────────────────────────────────
const WS_URL   = 'wss://ws.derivws.com/websockets/v3?app_id=1089';
const MARKETS  = [
  { sym:'1HZ10V',  label:'Volatility 10 (1s) Index' },
  { sym:'1HZ25V',  label:'Volatility 25 (1s) Index' },
  { sym:'1HZ50V',  label:'Volatility 50 (1s) Index' },
  { sym:'1HZ75V',  label:'Volatility 75 (1s) Index' },
  { sym:'1HZ100V', label:'Volatility 100 (1s) Index' },
  { sym:'R_10',    label:'Volatility 10 Index' },
  { sym:'R_25',    label:'Volatility 25 Index' },
  { sym:'R_50',    label:'Volatility 50 Index' },
  { sym:'R_75',    label:'Volatility 75 Index' },
  { sym:'R_100',   label:'Volatility 100 Index' },
];

// Cycle timing (seconds):
// Phase 1 – countdown before analysis → CYCLE_SECS ticks
// Phase 2 – signal shown, "Entry in Xs" → ENTRY_SECS
// Phase 3 – TRADE shown → TRADE_SECS
// Then loops back to Phase 1
const CYCLE_SECS  = 15;   // countdown length
const ENTRY_SECS  = 5;    // "entry in X" window
const TRADE_SECS  = 5;    // "TRADE" window
const CONF_THRESH = 60;   // min confidence to show EVEN/ODD (else shows "--")
const SAMPLE_SIZE = 50;   // ticks to analyse

// ─────────────────────────────────────────────────────
// STATE per market
// ─────────────────────────────────────────────────────
// phase: 'countdown' | 'entry' | 'trade'
const state = {};
MARKETS.forEach(m => {
  state[m.sym] = {
    digits:     [],   // last-digit history
    ticks:      [],   // raw price history
    phase:      'countdown',
    countdown:  CYCLE_SECS,
    entryLeft:  ENTRY_SECS,
    tradeLeft:  TRADE_SECS,
    signal:     null, // 'EVEN' | 'ODD'
    confidence: 0,
    lastDigit:  null,
    lastPrice:  null,
    subId:      null,
  };
});

let ws             = null;
let pingTimer      = null;
let phaseTimer     = null; // 1s interval driving all cycles
let statSigs       = 0;
let statWins       = 0;
let statLosses     = 0;

// ─────────────────────────────────────────────────────
// CLOCK
// ─────────────────────────────────────────────────────
setInterval(() => {
  const n = new Date();
  const pad = x => String(x).padStart(2,'0');
  document.getElementById('utc-clock').textContent =
    `${pad(n.getUTCHours())}:${pad(n.getUTCMinutes())}:${pad(n.getUTCSeconds())} UTC`;
}, 1000);

// ─────────────────────────────────────────────────────
// BUILD CARDS
// ─────────────────────────────────────────────────────
function buildCards() {
  const grid = document.getElementById('cards-grid');
  grid.innerHTML = MARKETS.map(m => `
    <div class="card" id="card-${m.sym}">
      <div class="card-market">${m.label}</div>
      <div class="card-price mono" id="price-${m.sym}">-.-----</div>
      <div class="circle-wrap">
        <div class="circle-bg phase-count" id="circle-${m.sym}">
          <svg viewBox="0 0 86 86"><circle id="arc-${m.sym}" cx="43" cy="43" r="39" stroke="#334155" stroke-dashoffset="0"/></svg>
          <span class="circle-count-num" id="cnum-${m.sym}">--</span>
          <span class="circle-count-unit" id="cunit-${m.sym}">s</span>
        </div>
      </div>
      <div class="card-conf" id="conf-${m.sym}">--%</div>
      <div class="card-status countdown" id="status-${m.sym}">Waiting…</div>
    </div>
  `).join('');
}
buildCards();

// ─────────────────────────────────────────────────────
// RENDER single card
// ─────────────────────────────────────────────────────
const ARC_CIRCUM = 245; // ≈ 2π × 39

function renderCard(sym) {
  const s    = state[sym];
  const card = document.getElementById(`card-${sym}`);
  const circ = document.getElementById(`circle-${sym}`);
  const arc  = document.getElementById(`arc-${sym}`);
  const cnum = document.getElementById(`cnum-${sym}`);
  const cunit= document.getElementById(`cunit-${sym}`);
  const conf = document.getElementById(`conf-${sym}`);
  const stat = document.getElementById(`status-${sym}`);
  const prc  = document.getElementById(`price-${sym}`);

  // price
  if (s.lastPrice !== null) prc.textContent = s.lastPrice.toFixed(5);

  if (s.phase === 'countdown') {
    // ── COUNTDOWN PHASE ──
    card.className = 'card';
    circ.className = 'circle-bg phase-count';
    arc.style.stroke = '#334155';
    const offset = ARC_CIRCUM * (1 - s.countdown / CYCLE_SECS);
    arc.style.strokeDashoffset = offset;
    cnum.textContent  = s.countdown;
    cunit.textContent = 's';
    conf.textContent  = '--%';
    conf.className    = 'card-conf';
    stat.textContent  = 'Next Even/Odd cycle';
    stat.className    = 'card-status countdown';

  } else if (s.phase === 'entry') {
    // ── ENTRY PHASE ──
    const isEven = s.signal === 'EVEN';
    const high   = s.confidence >= 70;
    card.className = `card ${isEven ? 'active-even' : 'active-odd'}`;

    let circClass = high
      ? (isEven ? 'circle-bg high-even' : 'circle-bg high-odd')
      : (isEven ? 'circle-bg phase-signal-even' : 'circle-bg phase-signal-odd');
    circ.className = circClass;

    arc.style.stroke = 'transparent';
    arc.style.strokeDashoffset = 0;
    // inner content
    cnum.innerHTML = `<span class="circle-label">${s.signal}</span><span class="circle-digit">${s.lastDigit !== null ? s.lastDigit : '?'}</span>`;
    cunit.textContent = '';
    // Hack: replace cnum with two spans
    cnum.style.display = 'flex';
    cnum.style.flexDirection = 'column';
    cnum.style.alignItems = 'center';
    cnum.style.lineHeight = '1.1';

    conf.textContent = `${s.confidence}%`;
    conf.className   = `card-conf ${isEven ? 'even' : 'odd'}`;
    stat.textContent = `Entry in ${s.entryLeft}s`;
    stat.className   = 'card-status entry';

  } else if (s.phase === 'trade') {
    // ── TRADE PHASE ──
    const isEven = s.signal === 'EVEN';
    const high   = s.confidence >= 70;
    card.className = `card ${isEven ? 'trade-even' : 'trade-odd'}`;

    let circClass = high
      ? (isEven ? 'circle-bg high-even' : 'circle-bg high-odd')
      : (isEven ? 'circle-bg phase-signal-even' : 'circle-bg phase-signal-odd');
    circ.className = circClass;

    arc.style.stroke = 'transparent';
    cnum.innerHTML = `<span class="circle-label">${s.signal}</span><span class="circle-digit">${s.lastDigit !== null ? s.lastDigit : '?'}</span>`;
    cunit.textContent = '';
    cnum.style.display = 'flex';
    cnum.style.flexDirection = 'column';
    cnum.style.alignItems = 'center';

    conf.textContent = `${s.confidence}%`;
    conf.className   = `card-conf ${isEven ? 'even' : 'odd'}`;
    stat.textContent = 'TRADE';
    stat.className   = 'card-status trade';
  }
}

// ─────────────────────────────────────────────────────
// ANALYSIS ENGINE
// ─────────────────────────────────────────────────────
function analyseMarket(sym) {
  const s = state[sym];
  if (s.digits.length < 10) return { signal: null, confidence: 0 };

  const total  = s.digits.length;
  const evens  = s.digits.filter(d => d % 2 === 0).length;
  const odds   = total - evens;

  // recent 10 bias
  const recent      = s.digits.slice(-10);
  const recentEven  = recent.filter(d => d % 2 === 0).length;
  const recentOdd   = 10 - recentEven;

  // Weighted: 40% global + 60% recent
  const evenScore = (evens / total) * 0.4 + (recentEven / 10) * 0.6;
  const oddScore  = (odds  / total) * 0.4 + (recentOdd  / 10) * 0.6;

  const signal     = evenScore >= oddScore ? 'EVEN' : 'ODD';
  const raw        = Math.max(evenScore, oddScore);
  const confidence = Math.min(Math.round(raw * 100), 99);

  return { signal, confidence };
}

// ─────────────────────────────────────────────────────
// PHASE ENGINE — 1 second tick for all markets
// ─────────────────────────────────────────────────────
function startPhaseEngine() {
  if (phaseTimer) clearInterval(phaseTimer);

  // Stagger market start times so they don't all fire at once
  MARKETS.forEach((m, i) => {
    const s = state[m.sym];
    s.countdown = CYCLE_SECS - (i % CYCLE_SECS);
  });

  phaseTimer = setInterval(() => {
    MARKETS.forEach(m => {
      const s = state[m.sym];

      if (s.phase === 'countdown') {
        s.countdown--;
        if (s.countdown <= 0) {
          // Analyse & decide
          const { signal, confidence } = analyseMarket(m.sym);
          if (signal && confidence >= CONF_THRESH) {
            s.signal     = signal;
            s.confidence = confidence;
            s.entryLeft  = ENTRY_SECS;
            s.phase      = 'entry';
            statSigs++;
            document.getElementById('stat-sigs').textContent = statSigs;
          } else {
            // Not enough confidence — restart countdown
            s.countdown = CYCLE_SECS;
          }
        }
      } else if (s.phase === 'entry') {
        s.entryLeft--;
        if (s.entryLeft <= 0) {
          s.tradeLeft = TRADE_SECS;
          s.phase     = 'trade';
        }
      } else if (s.phase === 'trade') {
        s.tradeLeft--;
        if (s.tradeLeft <= 0) {
          // Score result: check if actual last digit matched signal
          if (s.lastDigit !== null) {
            const actual = s.lastDigit % 2 === 0 ? 'EVEN' : 'ODD';
            if (actual === s.signal) statWins++; else statLosses++;
            updateStats();
          }
          // Reset for next cycle
          s.phase     = 'countdown';
          s.countdown = CYCLE_SECS;
          s.signal    = null;
        }
      }

      renderCard(m.sym);
    });
  }, 1000);
}

function updateStats() {
  document.getElementById('stat-wins').textContent   = statWins;
  document.getElementById('stat-losses').textContent = statLosses;
  const total = statWins + statLosses;
  document.getElementById('stat-wr').textContent = total > 0
    ? `${Math.round(statWins / total * 100)}%` : '--%';
}

// ─────────────────────────────────────────────────────
// WEBSOCKET
// ─────────────────────────────────────────────────────
function doConnect() {
  const token = document.getElementById('token-input').value.trim();
  if (!token) { showErr('Please paste your Deriv API token.'); return; }

  const btn = document.getElementById('btn-connect');
  btn.disabled = true; btn.textContent = 'Connecting…';
  clearMsg();

  if (ws) { ws.close(); ws = null; }

  try { ws = new WebSocket(WS_URL); } catch(e) { showErr(e.message); btn.disabled=false; btn.textContent='Connect'; return; }

  ws.onopen    = () => ws.send(JSON.stringify({ authorize: token }));
  ws.onmessage = e  => handleMsg(JSON.parse(e.data));
  ws.onerror   = ()  => { setConn('err'); showErr('Connection error.'); btn.disabled=false; btn.textContent='Connect'; };
  ws.onclose   = ev  => {
    clearInterval(pingTimer);
    if (ev.code !== 1000) { setConn('off'); showErr(`Disconnected (${ev.code}). Refresh to reconnect.`); }
  };
}

function handleMsg(msg) {
  if (msg.error) { showErr(msg.error.message); document.getElementById('btn-connect').disabled=false; do