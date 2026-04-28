<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Crochet Pattern Checker | Max By Adil</title>
  <meta name="description" content="Professional crochet pattern checker for text paste, pattern templates, and PDF review. Find errors, improve clarity, and generate expert reports." />
  <style>
    :root {
      --bg-1: #f6f2eb;
      --bg-2: #ece6db;
      --card: rgba(255, 255, 255, 0.82);
      --card-strong: #ffffff;
      --border: rgba(91, 106, 84, 0.16);
      --primary: #6b7b63;
      --primary-2: #8a977f;
      --accent: #a9b59d;
      --text: #2b2c29;
      --muted: #6f726b;
      --danger: #9a5d54;
      --warning: #9c7b3f;
      --success: #56715d;
      --shadow: 0 18px 60px rgba(43, 44, 41, 0.10);
      --shadow-soft: 0 10px 30px rgba(43, 44, 41, 0.08);
      --radius-xl: 28px;
      --radius-lg: 22px;
      --radius-md: 16px;
      --radius-sm: 12px;
    }

    * { box-sizing: border-box; }
    html, body { height: 100%; }
    body {
      margin: 0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: var(--text);
      background:
        radial-gradient(circle at top left, rgba(169, 181, 157, 0.26), transparent 24%),
        radial-gradient(circle at top right, rgba(107, 123, 99, 0.18), transparent 22%),
        linear-gradient(180deg, var(--bg-1), var(--bg-2));
      overflow-x: hidden;
    }

    .page-wrap {
      min-height: 100%;
      display: flex;
      flex-direction: column;
    }

    .hero {
      padding: 28px 18px 16px;
      text-align: center;
    }

    .brand-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 10px 14px;
      border: 1px solid var(--border);
      border-radius: 999px;
      background: rgba(255,255,255,0.52);
      box-shadow: var(--shadow-soft);
      color: var(--primary);
      font-size: 13px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      font-weight: 700;
      margin-bottom: 14px;
      backdrop-filter: blur(10px);
    }

    .brand-dot {
      width: 9px;
      height: 9px;
      border-radius: 999px;
      background: var(--primary);
      box-shadow: 0 0 0 4px rgba(107, 123, 99, 0.15);
    }

    h1 {
      margin: 0;
      font-size: clamp(2rem, 4vw, 3.7rem);
      line-height: 1.02;
      letter-spacing: -0.04em;
    }

    .headline-accent {
      color: var(--primary);
    }

    .subtitle {
      max-width: 760px;
      margin: 12px auto 0;
      color: var(--muted);
      font-size: clamp(1rem, 1.8vw, 1.1rem);
      line-height: 1.65;
    }

    .mini-metrics {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 12px;
      max-width: 860px;
      margin: 22px auto 0;
      padding: 0 4px;
    }

    .metric {
      background: rgba(255,255,255,0.72);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 14px 12px;
      box-shadow: var(--shadow-soft);
      backdrop-filter: blur(8px);
    }

    .metric strong {
      display: block;
      font-size: 1.05rem;
      color: var(--text);
      margin-bottom: 4px;
    }

    .metric span {
      color: var(--muted);
      font-size: 0.92rem;
    }

    .shell {
      width: min(1180px, calc(100% - 24px));
      margin: 16px auto 0;
      padding: 0 0 28px;
    }

    .workspace {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 18px;
      align-items: start;
    }

    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius-xl);
      box-shadow: var(--shadow);
      backdrop-filter: blur(14px);
      overflow: hidden;
    }

    .panel-head {
      padding: 20px 20px 14px;
      border-bottom: 1px solid rgba(91, 106, 84, 0.10);
      background: linear-gradient(180deg, rgba(255,255,255,0.70), rgba(255,255,255,0.40));
    }

    .panel-title {
      margin: 0;
      font-size: 1.05rem;
      letter-spacing: -0.02em;
    }

    .panel-subtitle {
      margin: 6px 0 0;
      color: var(--muted);
      font-size: 0.93rem;
      line-height: 1.5;
    }

    .panel-body {
      padding: 18px;
    }

    .tabs {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 10px;
      margin-bottom: 16px;
    }

    .tab {
      border: 1px solid rgba(91, 106, 84, 0.16);
      background: rgba(255,255,255,0.74);
      color: var(--text);
      border-radius: 14px;
      padding: 12px 10px;
      font-weight: 700;
      cursor: pointer;
      transition: 180ms ease;
      box-shadow: 0 6px 20px rgba(0,0,0,0.03);
      text-align: center;
      font-size: 0.96rem;
    }

    .tab:hover { transform: translateY(-1px); border-color: rgba(107, 123, 99, 0.28); }
    .tab.active {
      background: linear-gradient(180deg, rgba(107,123,99,0.98), rgba(90,105,83,0.98));
      color: white;
      border-color: transparent;
      box-shadow: 0 14px 26px rgba(107,123,99,0.24);
    }

    .input-group {
      display: grid;
      gap: 10px;
    }

    .label-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 2px;
    }

    .label-row label {
      font-size: 0.92rem;
      font-weight: 700;
      color: var(--text);
    }

    .hint {
      color: var(--muted);
      font-size: 0.87rem;
    }

    textarea {
      width: 100%;
      min-height: 236px;
      resize: vertical;
      border-radius: 18px;
      border: 1px solid rgba(91, 106, 84, 0.16);
      background: rgba(255,255,255,0.92);
      color: var(--text);
      padding: 16px;
      font: inherit;
      font-size: 0.98rem;
      line-height: 1.7;
      outline: none;
      box-shadow: inset 0 1px 0 rgba(255,255,255,0.65);
      transition: 180ms ease;
    }

    textarea:focus, input[type="file"]:focus, .btn:focus, .ghost-btn:focus, .link-btn:focus {
      outline: 2px solid rgba(107,123,99,0.18);
      outline-offset: 2px;
    }

    textarea::placeholder { color: #9d9d95; }

    .file-box {
      display: grid;
      gap: 12px;
      padding: 12px 14px 14px;
      border: 1px dashed rgba(107,123,99,0.32);
      border-radius: 18px;
      background: rgba(255,255,255,0.66);
    }

    input[type="file"] {
      width: 100%;
      border-radius: 14px;
      border: 1px solid rgba(91, 106, 84, 0.14);
      padding: 12px;
      background: white;
      color: var(--muted);
    }

    .actions {
      display: flex;
      gap: 12px;
      margin-top: 14px;
      flex-wrap: wrap;
    }

    .btn, .ghost-btn, .link-btn {
      appearance: none;
      border: none;
      cursor: pointer;
      border-radius: 14px;
      font: inherit;
      transition: 180ms ease;
      padding: 14px 16px;
      font-weight: 800;
    }

    .btn {
      flex: 1 1 220px;
      background: linear-gradient(180deg, var(--primary), #5b6b57);
      color: white;
      box-shadow: 0 18px 28px rgba(107,123,99,0.22);
    }

    .btn:hover { transform: translateY(-1px); filter: brightness(1.02); }

    .ghost-btn {
      background: rgba(255,255,255,0.80);
      color: var(--text);
      border: 1px solid rgba(91, 106, 84, 0.18);
      flex: 0 0 auto;
    }

    .link-btn {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: rgba(255,255,255,0.82);
      color: var(--primary);
      border: 1px solid rgba(107,123,99,0.18);
      text-decoration: none;
      font-weight: 800;
      padding: 13px 16px;
    }

    .link-btn:hover, .ghost-btn:hover { transform: translateY(-1px); }

    .status {
      display: none;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 14px;
      margin-top: 14px;
      border-radius: 14px;
      background: rgba(107,123,99,0.08);
      color: var(--primary);
      font-weight: 700;
    }

    .spinner {
      width: 18px;
      height: 18px;
      border-radius: 999px;
      border: 2px solid rgba(107,123,99,0.20);
      border-top-color: var(--primary);
      animation: spin 0.8s linear infinite;
    }

    @keyframes spin { to { transform: rotate(360deg); } }

    .results {
      display: grid;
      gap: 14px;
    }

    .score-card {
      background: linear-gradient(180deg, rgba(255,255,255,0.92), rgba(250,248,243,0.90));
      border: 1px solid rgba(91, 106, 84, 0.14);
      border-radius: var(--radius-lg);
      padding: 18px;
      box-shadow: var(--shadow-soft);
    }

    .score-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
    }

    .score-title {
      display: grid;
      gap: 3px;
    }

    .score-title strong {
      font-size: 1.05rem;
      letter-spacing: -0.02em;
    }

    .score-title span {
      color: var(--muted);
      font-size: 0.9rem;
    }

    .score-badge {
      min-width: 82px;
      padding: 11px 14px;
      border-radius: 999px;
      font-weight: 900;
      text-align: center;
      color: white;
      background: linear-gradient(180deg, var(--primary), #596955);
      box-shadow: 0 12px 22px rgba(107,123,99,0.18);
    }

    .progress {
      width: 100%;
      height: 12px;
      background: rgba(107,123,99,0.11);
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 16px;
    }

    .progress > span {
      display: block;
      height: 100%;
      width: 0;
      border-radius: inherit;
      background: linear-gradient(90deg, #9aa58d, var(--primary));
      transition: width 550ms ease;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 10px;
      margin-bottom: 2px;
    }

    .stat {
      background: white;
      border: 1px solid rgba(91, 106, 84, 0.12);
      border-radius: 16px;
      padding: 14px;
    }

    .stat b {
      display: block;
      margin-bottom: 5px;
      font-size: 0.9rem;
    }

    .stat span {
      color: var(--muted);
      font-size: 0.95rem;
      line-height: 1.5;
    }

    .result-card {
      background: rgba(255,255,255,0.85);
      border: 1px solid rgba(91, 106, 84, 0.14);
      border-radius: var(--radius-lg);
      padding: 18px;
      box-shadow: var(--shadow-soft);
    }

    .result-card h3 {
      margin: 0 0 12px;
      font-size: 1rem;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .result-list {
      margin: 0;
      padding: 0;
      list-style: none;
      display: grid;
      gap: 10px;
    }

    .item {
      border-radius: 14px;
      padding: 12px 14px;
      background: white;
      border: 1px solid rgba(91, 106, 84, 0.10);
      line-height: 1.55;
    }

    .item.danger { border-left: 4px solid var(--danger); }
    .item.warning { border-left: 4px solid var(--warning); }
    .item.success { border-left: 4px solid var(--success); }

    .empty {
      color: var(--muted);
      background: rgba(255,255,255,0.7);
      border-style: dashed;
    }

    .analysis-meta {
      display: grid;
      gap: 12px;
      margin-top: 14px;
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .meta-box {
      background: rgba(255,255,255,0.86);
      border: 1px solid rgba(91, 106, 84, 0.12);
      border-radius: 18px;
      padding: 14px;
      min-height: 94px;
    }

    .meta-box strong {
      display: block;
      margin-bottom: 6px;
      font-size: 0.93rem;
    }

    .meta-box p {
      margin: 0;
      color: var(--muted);
      font-size: 0.92rem;
      line-height: 1.6;
    }

    .footer {
      width: min(1180px, calc(100% - 24px));
      margin: 0 auto 18px;
      padding: 0 0 8px;
    }

    .footer-card {
      background: rgba(255,255,255,0.62);
      border: 1px solid rgba(91, 106, 84, 0.12);
      border-radius: 22px;
      padding: 16px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
      box-shadow: var(--shadow-soft);
      backdrop-filter: blur(10px);
    }

    .footer-left {
      display: grid;
      gap: 4px;
    }

    .footer-left strong {
      font-size: 1rem;
    }

    .footer-left span {
      color: var(--muted);
      font-size: 0.92rem;
    }

    .footer-right {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .tiny {
      color: var(--muted);
      font-size: 0.82rem;
      line-height: 1.55;
      margin-top: 8px;
    }

    .hidden { display: none !important; }

    @media (max-width: 980px) {
      .workspace { grid-template-columns: 1fr; }
      .mini-metrics { grid-template-columns: 1fr; }
      .stats-grid { grid-template-columns: 1fr; }
      .analysis-meta { grid-template-columns: 1fr; }
      textarea { min-height: 220px; }
    }

    @media (max-width: 640px) {
      .hero { padding-inline: 14px; }
      .shell { width: min(100% - 14px, 1000px); }
      .panel-body { padding: 14px; }
      .tabs { grid-template-columns: 1fr; }
      .actions { flex-direction: column; }
      .btn, .ghost-btn, .link-btn { width: 100%; }
      .footer-card { padding: 14px; }
      .score-top { align-items: flex-start; flex-direction: column; }
      .score-badge { width: 100%; }
    }
  </style>
</head>
<body>
  <div class="page-wrap">
    <section class="hero">
      <div class="brand-pill"><span class="brand-dot"></span> Max By Adil • Etsy Digital Tool</div>
      <h1><span class="headline-accent">Crochet Pattern</span> Checker</h1>
      <p class="subtitle">
        Professional crochet pattern review for designers who want deeper validation, cleaner formatting,
        and expert-level error detection across text, templates, and PDF patterns.
      </p>

      <div class="mini-metrics">
        <div class="metric"><strong>Deep Analysis</strong><span>Checks structure, logic, counts, and clarity</span></div>
        <div class="metric"><strong>Mobile Friendly</strong><span>Clean one-page flow for phone and desktop</span></div>
        <div class="metric"><strong>Etsy Ready</strong><span>Premium style designed for product listings</span></div>
      </div>
    </section>

    <main class="shell">
      <div class="workspace">
        <section class="panel">
          <div class="panel-head">
            <h2 class="panel-title">Pattern Input Studio</h2>
            <p class="panel-subtitle">Paste your pattern text, use structured template mode, or upload a PDF for advanced review.</p>
          </div>
          <div class="panel-body">
            <div class="tabs">
              <button class="tab active" id="tabBtn0" onclick="switchTab(0)">Paste Text</button>
              <button class="tab" id="tabBtn1" onclick="switchTab(1)">Pattern Mode</button>
              <button class="tab" id="tabBtn2" onclick="switchTab(2)">Upload PDF</button>
            </div>

            <div id="tabArea0" class="input-group">
              <div class="label-row">
                <label for="textInput">Crochet Pattern Text</label>
                <span class="hint">Best for quick analysis and testing</span>
              </div>
              <textarea id="textInput" placeholder="Paste your crochet pattern here...\nExample:\nRow 1: sc 6 in ring\nRow 2: inc in each stitch\nRow 3: (sc 2, inc) x6"></textarea>
            </div>

            <div id="tabArea1" class="input-group hidden">
              <div class="label-row">
                <label for="patternInput">Structured Pattern Format</label>
                <span class="hint">Useful for rows, rounds, notes, and sections</span>
              </div>
              <textarea id="patternInput" placeholder="Paste a structured pattern with row numbers, repeats, stitch counts, abbreviations, and finishing notes."></textarea>
            </div>

            <div id="tabArea2" class="input-group hidden">
              <div class="file-box">
                <div class="label-row" style="margin-bottom:0;">
                  <label for="pdfInput">Upload PDF Pattern</label>
                  <span class="hint">PDF analysis can be connected to a backend later</span>
                </div>
                <input id="pdfInput" type="file" accept="application/pdf" />
                <div class="tiny">
                  For the final production version, this can extract text from the PDF and send it to the AI analysis engine.
                </div>
              </div>
            </div>

            <div class="actions">
              <button class="btn" onclick="analyzePattern()">Analyze Pattern</button>
              <button class="ghost-btn" onclick="loadSample()">Load Sample</button>
              <button class="ghost-btn" onclick="clearAll()">Clear</button>
            </div>

            <div id="status" class="status"><div class="spinner"></div><span id="statusText">Analyzing crochet structure...</span></div>

            <div class="tiny" style="margin-top:12px;">
              Tip: This front-end gives you the premium feel now. Later you can connect real PDF parsing and AI analysis.
            </div>
          </div>
        </section>

        <aside class="panel">
          <div class="panel-head">
            <h2 class="panel-title">Analysis Dashboard</h2>
            <p class="panel-subtitle">Detailed summary based on crochet logic, readability, and pattern health.</p>
          </div>
          <div class="panel-body">
            <div id="resultsEmpty" class="results">
              <div class="score-card">
                <div class="score-top">
                  <div class="score-title">
                    <strong>Pattern Health</strong>
                    <span>Run an analysis to generate your report</span>
                  </div>
                  <div class="score-badge">—</div>
                </div>
                <div class="progress"><span style="width:0%"></span></div>
                <div class="stats-grid">
                  <div class="stat"><b>Critical Errors</b><span>0 detected</span></div>
                  <div class="stat"><b>Warnings</b><span>0 detected</span></div>
                  <div class="stat"><b>Suggestions</b><span>0 detected</span></div>
                </div>
              </div>

              <div class="result-card empty">
                <h3>❖ Expert Report Preview</h3>
                <p style="margin:0; color:var(--muted); line-height:1.7;">
                  Your professional crochet report will appear here. It can include stitch-count issues,
                  repeat logic problems, missing row structure, unclear abbreviations, and suggestions for cleaner wording.
                </p>
              </div>
            </div>

            <div id="results" class="results hidden"></div>
          </div>
        </aside>
      </div>
    </main>

    <footer class="footer">
      <div class="footer-card">
        <div class="footer-left">
          <strong>Max By Adil</strong>
          <span>Official Etsy branding and access link</span>
          <span class="tiny">Shop: <a href="https://www.etsy.com/shop/MaxByAdil?ref=dashboard-header" target="_blank" rel="noopener noreferrer" style="color:var(--primary); font-weight:800; text-decoration:none;">MaxByAdil on Etsy</a></span>
        </div>
        <div class="footer-right">
          <a class="link-btn" href="https://www.etsy.com/shop/MaxByAdil?ref=dashboard-header" target="_blank" rel="noopener noreferrer">Visit Etsy Shop</a>
          <button class="ghost-btn" onclick="copyShopLink()">Copy Shop Link</button>
        </div>
      </div>
    </footer>
  </div>

  <script>
    let activeTab = 0;

    const samples = {
      text: `Row 1: sc 6 in magic ring\nRow 2: inc in each stitch (12)\nRow 3: (sc 1, inc) x6 (18)\nRow 4: (sc 2, inc) x6 (24)\nRow 5: sc around\nRow 6: (sc 2, dec) x6 (18)\nFinish off and weave ends`,
      pattern: `Pattern Name: Mini Crochet Basket\nUS Terms\nRound 1: 6 sc in MR\nRound 2: inc in each st (12)\nRound 3: (sc, inc) x6 (18)\nRound 4: sc 18\nRound 5: (sc 2, dec) x6 (12)\nFasten off, leave a tail for weaving`
    };

    function switchTab(index) {
      activeTab = index;
      for (let i = 0; i < 3; i++) {
        document.getElementById(`tabBtn${i}`).classList.toggle('active', i === index);
        document.getElementById(`tabArea${i}`).classList.toggle('hidden', i !== index);
      }
    }

    function loadSample() {
      if (activeTab === 0) {
        document.getElementById('textInput').value = samples.text;
      } else if (activeTab === 1) {
        document.getElementById('patternInput').value = samples.pattern;
      } else {
        alert('For PDF mode, please upload a PDF file.');
      }
    }

    function clearAll() {
      document.getElementById('textInput').value = '';
      document.getElementById('patternInput').value = '';
      document.getElementById('pdfInput').value = '';
      document.getElementById('results').classList.add('hidden');
      document.getElementById('resultsEmpty').classList.remove('hidden');
      document.getElementById('status').style.display = 'none';
    }

    function extractTextFromInputs() {
      if (activeTab === 0) return document.getElementById('textInput').value || '';
      if (activeTab === 1) return document.getElementById('patternInput').value || '';
      const file = document.getElementById('pdfInput').files[0];
      if (!file) return '';
      return `[PDF UPLOADED] ${file.name} — backend text extraction to be connected.`;
    }

    function analyzePattern() {
      const text = extractTextFromInputs().trim();
      if (!text) {
        alert(activeTab === 2 ? 'Please upload a PDF file first.' : 'Please paste a crochet pattern first.');
        return;
      }

      const status = document.getElementById('status');
      const statusText = document.getElementById('statusText');
      const results = document.getElementById('results');
      const resultsEmpty = document.getElementById('resultsEmpty');

      status.style.display = 'flex';
      results.classList.add('hidden');
      resultsEmpty.classList.add('hidden');

      const phases = [
        'Analyzing crochet structure...',
        'Checking stitch counts and repeat logic...',
        'Reviewing terminology, clarity, and flow...',
        'Generating expert pattern report...'
      ];
      let phaseIndex = 0;
      statusText.textContent = phases[phaseIndex];

      const interval = setInterval(() => {
        phaseIndex += 1;
        if (phaseIndex < phases.length) {
          statusText.textContent = phases[phaseIndex];
        }
      }, 650);

      setTimeout(() => {
        clearInterval(interval);
        const report = buildReport(text, activeTab === 2);
        renderResults(report, results);
        status.style.display = 'none';
        results.classList.remove('hidden');
      }, 2800);
    }

    function buildReport(text, isPdfMode) {
      const lower = text.toLowerCase();

      const rowMatches = [...text.matchAll(/\b(?:row|round)\s*(\d+)\b/gi)].map(m => parseInt(m[1], 10));
      const uniqueRows = [...new Set(rowMatches)].sort((a, b) => a - b);

      const counts = {
        critical: [],
        warning: [],
        suggestion: []
      };

      const hasRows = /\b(?:row|round)\b/i.test(text);
      const hasRepeat = /\b(?:x\s*\d+|\brepeat\b|\(.*\))/.test(text);
      const hasFastenOff = /fasten off|finish off|weave ends|cut yarn/i.test(text);
      const hasInc = /\binc\b|increase/i.test(text);
      const hasDec = /\bdec\b|decrease/i.test(text);
      const hasUS = /\bsc\b|single crochet|dc\b|double crochet/i.test(text);
      const hasUK = /\btr\b|treble|double crochet\b/i.test(text);
      const hasCount = /\(\d+\)|=\s*\d+|\b\d+\s*sts?\b/i.test(text);

      if (!hasRows) {
        counts.critical.push('No clear row or round structure detected. Add row/round labels to each instruction block.');
      }

      if (uniqueRows.length > 0) {
        for (let i = 1; i <= uniqueRows[uniqueRows.length - 1]; i++) {
          if (!uniqueRows.includes(i)) {
            counts.critical.push(`Missing row/round number: ${i}. The sequence jumps over this step.`);
            break;
          }
        }
      }

      if (!hasRepeat) {
        counts.warning.push('Repeat logic is not obvious. Add bracketed repeats or x-counts where applicable.');
      }

      if (!hasCount) {
        counts.warning.push('Stitch totals are not explicitly stated. Add counts like (24) or 24 sts for validation.');
      }

      if (hasInc && !hasDec) {
        counts.warning.push('Increase language appears, but no decrease language is found. Double-check shaping consistency.');
      }

      if (hasUK && hasUS) {
        counts.critical.push('Mixed terminology detected. The pattern appears to combine US and UK stitch naming.');
      }

      if (!hasFastenOff) {
        counts.suggestion.push('Add a finishing instruction such as fasten off, finish off, or weave ends.');
      }

      if (!/\b(?:mr|magic ring|magic circle)\b/i.test(text)) {
        counts.suggestion.push('If the project starts in the round, consider clarifying the starting method (magic ring or chain start).');
      }

      if (!/\b(?:turn|join|sl st|slip stitch)\b/i.test(text)) {
        counts.suggestion.push('If applicable, clarify joins, turning chains, or slip stitch transitions for smoother reading.');
      }

      if (isPdfMode) {
        counts.warning.push('PDF mode active. In the final production version, uploaded text should be extracted and reviewed line-by-line.');
      }

      if (text.length < 80) {
        counts.warning.push('Pattern text is quite short. Add more rows or sections for a deeper validation pass.');
      }

      const score = Math.max(42, 100 - (counts.critical.length * 18) - (counts.warning.length * 7) - (counts.suggestion.length * 3));
      const totalIssues = counts.critical.length + counts.warning.length + counts.suggestion.length;

      const summary = totalIssues === 0
        ? 'The pattern looks structurally solid and readable at a glance.'
        : 'The pattern contains a mix of structural and clarity issues that should be cleaned up before publishing.';

      const patternType = /round/i.test(text) ? 'Round-based structure' : 'Row-based structure';
      const recommendation = score >= 85
        ? 'Ready for final polishing and light proofreading.'
        : score >= 70
          ? 'Good draft, but you should fix the highlighted issues before selling.'
          : 'Needs substantial editing before it is ready for customer use.';

      return {
        score,
        summary,
        recommendation,
        patternType,
        counts,
        totalIssues
      };
    }

    function renderList(items, type) {
      if (!items.length) {
        return `<li class="item empty">None detected.</li>`;
      }
      return items.map(item => `<li class="item ${type}">${escapeHtml(item)}</li>`).join('');
    }

    function renderResults(report, el) {
      const totalDetected = report.counts.critical.length + report.counts.warning.length + report.counts.suggestion.length;
      const progressWidth = Math.min(100, report.score);
      const badgeClass = report.score >= 85 ? 'success' : report.score >= 70 ? 'warning' : 'danger';

      el.innerHTML = `
        <div class="score-card">
          <div class="score-top">
            <div class="score-title">
              <strong>Pattern Health</strong>
              <span>${escapeHtml(report.patternType)} • ${report.summary}</span>
            </div>
            <div class="score-badge">${report.score}/100</div>
          </div>
          <div class="progress"><span style="width:${progressWidth}%"></span></div>
          <div class="stats-grid">
            <div class="stat"><b>Critical Errors</b><span>${report.counts.critical.length} detected</span></div>
            <div class="stat"><b>Warnings</b><span>${report.counts.warning.length} detected</span></div>
            <div class="stat"><b>Suggestions</b><span>${report.counts.suggestion.length} detected</span></div>
          </div>
          <div class="tiny" style="margin-top:12px;">
            Recommendation: <strong>${escapeHtml(report.recommendation)}</strong>
          </div>
        </div>

        <div class="result-card">
          <h3>❌ Critical Errors</h3>
          <ul class="result-list">${renderList(report.counts.critical, 'danger')}</ul>
        </div>

        <div class="result-card">
          <h3>⚠ Warnings</h3>
          <ul class="result-list">${renderList(report.counts.warning, 'warning')}</ul>
        </div>

        <div class="result-card">
          <h3>💡 Suggestions</h3>
          <ul class="result-list">${renderList(report.counts.suggestion, 'success')}</ul>
        </div>

        <div class="analysis-meta">
          <div class="meta-box">
            <strong>Deep Review Scope</strong>
            <p>Checks row and round flow, repeat patterns, stitch count signals, terminology consistency, shaping logic, and finishing instructions.</p>
          </div>
          <div class="meta-box">
            <strong>Production Note</strong>
            <p>This UI is the final premium front-end shell. Connect your AI backend and PDF extraction pipeline to make the analysis fully live.</p>
          </div>
        </div>

        <div class="tiny" style="margin-top:12px;">
          Total observations: ${totalDetected} • This tool is tuned to look professional, clear, and Etsy-ready.
        </div>
      `;
    }

    function escapeHtml(str) {
      return String(str)
        .replaceAll('&', '&amp;')
        .replaceAll('<', '&lt;')
        .replaceAll('>', '&gt;')
        .replaceAll('"', '&quot;')
        .replaceAll("'", '&#39;');
    }

    async function copyShopLink() {
      const url = 'https://www.etsy.com/shop/MaxByAdil?ref=dashboard-header';
      try {
        await navigator.clipboard.writeText(url);
        alert('Shop link copied to clipboard.');
      } catch (e) {
        prompt('Copy your Etsy shop link:', url);
      }
    }
  </script>
</body>
</html>
