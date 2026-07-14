# code-alpha-task
interlingua an Ai Language Translator and Concierge a Chatbot
!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Interlingua — AI Translator</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#12211D;
    --surface:#182922;
    --surface-2:#1F352C;
    --border:#2C4A3F;
    --text:#EDE7D8;
    --text-muted:#8FA79B;
    --accent:#E3A857;
    --accent-dim:#B98842;
    --accent-2:#6FBFAE;
    --danger:#D9695F;
    --radius:14px;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:'IBM Plex Sans', sans-serif;
    min-height:100vh;
    padding:40px 20px 60px;
  }
  .wrap{max-width:1000px;margin:0 auto;}

  /* Header */
  header{
    display:flex;
    align-items:flex-end;
    justify-content:space-between;
    gap:20px;
    margin-bottom:34px;
    flex-wrap:wrap;
  }
  .brand-mark{
    display:flex;
    align-items:center;
    gap:14px;
  }
  .brand-glyph{
    width:44px;height:44px;
    border-radius:10px;
    background:linear-gradient(155deg, var(--accent), var(--accent-2));
    display:flex;align-items:center;justify-content:center;
    font-family:'Fraunces', serif;
    font-size:22px;
    color:#12211D;
    flex-shrink:0;
  }
  h1{
    font-family:'Fraunces', serif;
    font-weight:500;
    font-size:32px;
    letter-spacing:0.2px;
    margin:0;
  }
  .tagline{
    font-size:13px;
    color:var(--text-muted);
    margin-top:2px;
    font-family:'IBM Plex Mono', monospace;
  }
  .status-pill{
    font-family:'IBM Plex Mono', monospace;
    font-size:11.5px;
    color:var(--text-muted);
    border:1px solid var(--border);
    padding:6px 12px;
    border-radius:100px;
    display:flex;
    align-items:center;
    gap:7px;
    white-space:nowrap;
  }
  .status-dot{width:6px;height:6px;border-radius:50%;background:var(--accent-2);}
  .status-dot.busy{background:var(--accent);animation:pulse 1s infinite ease-in-out;}
  .status-dot.err{background:var(--danger);}
  @keyframes pulse{0%,100%{opacity:1;}50%{opacity:0.25;}}

  /* Language bar */
  .lang-bar{
    display:flex;
    align-items:center;
    gap:14px;
    margin-bottom:18px;
    flex-wrap:wrap;
  }
  .lang-picker-wrap{position:relative;flex:1;min-width:180px;}
  .lang-btn{
    width:100%;
    background:var(--surface);
    border:1px solid var(--border);
    color:var(--text);
    padding:11px 14px;
    border-radius:10px;
    font-family:'IBM Plex Sans', sans-serif;
    font-size:14.5px;
    display:flex;
    align-items:center;
    gap:10px;
    cursor:pointer;
    transition:border-color 0.15s ease, background 0.15s ease;
    text-align:left;
  }
  .lang-btn:hover{border-color:var(--accent-dim);}
  .lang-btn:focus-visible{outline:2px solid var(--accent); outline-offset:1px;}
  .lang-dot{width:9px;height:9px;border-radius:50%;flex-shrink:0;}
  .lang-btn .caret{margin-left:auto;color:var(--text-muted);font-size:11px;}

  .swap-btn{
    width:40px;height:40px;
    border-radius:50%;
    border:1px solid var(--border);
    background:var(--surface);
    color:var(--accent);
    cursor:pointer;
    display:flex;align-items:center;justify-content:center;
    flex-shrink:0;
    transition:transform 0.35s cubic-bezier(.34,1.56,.64,1), border-color 0.15s ease;
    font-size:16px;
  }
  .swap-btn:hover{border-color:var(--accent);}
  .swap-btn.spin{transform:rotate(180deg);}
  .swap-btn:disabled{opacity:0.35;cursor:not-allowed;}

  .lang-panel{
    position:absolute;
    top:calc(100% + 8px);
    left:0;
    width:280px;
    max-height:340px;
    overflow-y:auto;
    background:var(--surface-2);
    border:1px solid var(--border);
    border-radius:12px;
    padding:8px;
    z-index:20;
    box-shadow:0 18px 40px rgba(0,0,0,0.45);
  }
  .lang-panel.hidden{display:none;}
  .lang-search{
    width:100%;
    background:var(--bg);
    border:1px solid var(--border);
    color:var(--text);
    padding:8px 10px;
    border-radius:8px;
    font-size:13.5px;
    margin-bottom:6px;
    font-family:'IBM Plex Sans', sans-serif;
  }
  .lang-option{
    display:flex;
    align-items:center;
    gap:10px;
    padding:8px 9px;
    border-radius:7px;
    cursor:pointer;
    font-size:13.5px;
  }
  .lang-option:hover{background:var(--surface);}
  .lang-option .fam{margin-left:auto;font-size:10.5px;color:var(--text-muted);font-family:'IBM Plex Mono', monospace;}

  /* Panels */
  .panels{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:16px;
  }
  @media (max-width:720px){.panels{grid-template-columns:1fr;}}

  .panel{
    background:var(--surface);
    border:1px solid var(--border);
    border-radius:var(--radius);
    padding:18px 18px 14px;
    display:flex;
    flex-direction:column;
    min-height:260px;
  }
  .panel-label{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    color:var(--text-muted);
    text-transform:uppercase;
    letter-spacing:0.08em;
    margin-bottom:10px;
    display:flex;
    justify-content:space-between;
  }
  textarea{
    background:transparent;
    border:none;
    outline:none;
    resize:none;
    color:var(--text);
    font-family:'IBM Plex Sans', sans-serif;
    font-size:17px;
    line-height:1.55;
    flex:1;
    min-height:170px;
  }
  textarea::placeholder{color:#4C6459;}
  .output-text{
    flex:1;
    font-size:17px;
    line-height:1.55;
    min-height:170px;
    white-space:pre-wrap;
  }
  .output-text.placeholder{color:#4C6459;}
  .panel-footer{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-top:10px;
    padding-top:10px;
    border-top:1px solid var(--border);
  }
  .char-count{font-family:'IBM Plex Mono', monospace;font-size:11px;color:var(--text-muted);}
  .icon-btn{
    background:none;
    border:1px solid var(--border);
    color:var(--text-muted);
    border-radius:8px;
    padding:6px 11px;
    font-size:12px;
    font-family:'IBM Plex Sans', sans-serif;
    cursor:pointer;
    display:flex;align-items:center;gap:6px;
    transition:color 0.15s ease, border-color 0.15s ease;
  }
  .icon-btn:hover{color:var(--text);border-color:var(--accent-dim);}
  .icon-btn:disabled{opacity:0.35;cursor:not-allowed;}

  .detect-tag{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    color:var(--accent-2);
  }

  .notes{
    margin-top:14px;
    font-size:12.5px;
    color:var(--text-muted);
    border-left:2px solid var(--accent-dim);
    padding-left:10px;
    line-height:1.5;
  }

  .translate-row{
    margin-top:20px;
    display:flex;
    justify-content:center;
  }
  .translate-btn{
    background:var(--accent);
    color:#12211D;
    border:none;
    font-family:'IBM Plex Sans', sans-serif;
    font-weight:600;
    font-size:14.5px;
    padding:13px 34px;
    border-radius:100px;
    cursor:pointer;
    transition:transform 0.12s ease, background 0.15s ease;
  }
  .translate-btn:hover{background:#EEB86B;}
  .translate-btn:active{transform:scale(0.97);}
  .translate-btn:disabled{opacity:0.5;cursor:not-allowed;}

  .auto-toggle{
    display:flex;
    align-items:center;
    gap:8px;
    justify-content:center;
    margin-top:10px;
    font-size:12px;
    color:var(--text-muted);
    font-family:'IBM Plex Mono', monospace;
  }
  .auto-toggle input{accent-color:var(--accent);}

  .error-banner{
    margin-top:16px;
    background:rgba(217,105,95,0.1);
    border:1px solid rgba(217,105,95,0.4);
    color:#F0A79E;
    padding:10px 14px;
    border-radius:10px;
    font-size:13px;
  }

  ::-webkit-scrollbar{width:8px;}
  ::-webkit-scrollbar-thumb{background:var(--border);border-radius:8px;}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <div class="brand-mark">
      <div class="brand-glyph">ил</div>
      <div>
        <h1>Interlingua</h1>
        <div class="tagline">type in one tongue, read in another</div>
      </div>
    </div>
    <div class="status-pill"><span class="status-dot" id="statusDot"></span><span id="statusText">ready</span></div>
  </header>

  <div class="lang-bar">
    <div class="lang-picker-wrap" id="fromWrap">
      <button class="lang-btn" id="fromBtn" type="button">
        <span class="lang-dot" id="fromDot" style="background:#8FA79B;"></span>
        <span id="fromLabel">Auto-detect</span>
        <span class="caret">▾</span>
      </button>
      <div class="lang-panel hidden" id="fromPanel"></div>
    </div>

    <button class="swap-btn" id="swapBtn" type="button" title="Swap languages">⇌</button>

    <div class="lang-picker-wrap" id="toWrap">
      <button class="lang-btn" id="toBtn" type="button">
        <span class="lang-dot" id="toDot" style="background:#4A7FE0;"></span>
        <span id="toLabel">Spanish</span>
        <span class="caret">▾</span>
      </button>
      <div class="lang-panel hidden" id="toPanel"></div>
    </div>
  </div>

  <div class="panels">
    <div class="panel">
      <div class="panel-label">
        <span id="sourcePanelLabel">Source</span>
        <span class="detect-tag" id="detectTag"></span>
      </div>
      <textarea id="sourceText" placeholder="Start typing…"></textarea>
      <div class="panel-footer">
        <span class="char-count" id="sourceCount">0 characters</span>
        <button class="icon-btn" id="clearBtn" type="button">clear</button>
      </div>
    </div>

    <div class="panel">
      <div class="panel-label">
        <span>Translation</span>
      </div>
      <div class="output-text placeholder" id="outputText">Your translation will appear here.</div>
      <div class="panel-footer">
        <span class="char-count" id="outputCount"></span>
        <button class="icon-btn" id="copyBtn" type="button" disabled>copy</button>
      </div>
      <div class="notes hidden" id="notesBox"></div>
    </div>
  </div>

  <div class="translate-row">
    <button class="translate-btn" id="translateBtn" type="button">Translate</button>
  </div>
  <div class="auto-toggle">
    <input type="checkbox" id="autoToggle" checked>
    <label for="autoToggle">translate automatically as I type</label>
  </div>

  <div class="error-banner hidden" id="errorBanner"></div>

</div>

<script>
(function(){
  // ---- Language taxonomy (family colors are the visual signature) ----
  const FAMILIES = {
    romance:  {name:'Romance',   color:'#E15554'},
    germanic: {name:'Germanic',  color:'#4A7FE0'},
    slavic:   {name:'Slavic',    color:'#9B59B6'},
    eastasian:{name:'East Asian',color:'#2E9E6D'},
    semitic:  {name:'Semitic',   color:'#D4A017'},
    indic:    {name:'Indic',     color:'#D81B60'},
    other:    {name:'Other',     color:'#17A085'}
  };

  const LANGUAGES = [
    {code:'en', name:'English', fam:'germanic'},
    {code:'es', name:'Spanish', fam:'romance'},
    {code:'fr', name:'French', fam:'romance'},
    {code:'it', name:'Italian', fam:'romance'},
    {code:'pt', name:'Portuguese', fam:'romance'},
    {code:'ro', name:'Romanian', fam:'romance'},
    {code:'de', name:'German', fam:'germanic'},
    {code:'nl', name:'Dutch', fam:'germanic'},
    {code:'sv', name:'Swedish', fam:'germanic'},
    {code:'no', name:'Norwegian', fam:'germanic'},
    {code:'da', name:'Danish', fam:'germanic'},
    {code:'ru', name:'Russian', fam:'slavic'},
    {code:'pl', name:'Polish', fam:'slavic'},
    {code:'uk', name:'Ukrainian', fam:'slavic'},
    {code:'cs', name:'Czech', fam:'slavic'},
    {code:'zh', name:'Chinese (Mandarin)', fam:'eastasian'},
    {code:'ja', name:'Japanese', fam:'eastasian'},
    {code:'ko', name:'Korean', fam:'eastasian'},
    {code:'ar', name:'Arabic', fam:'semitic'},
    {code:'he', name:'Hebrew', fam:'semitic'},
    {code:'hi', name:'Hindi', fam:'indic'},
    {code:'bn', name:'Bengali', fam:'indic'},
    {code:'ur', name:'Urdu', fam:'indic'},
    {code:'ta', name:'Tamil', fam:'indic'},
    {code:'tr', name:'Turkish', fam:'other'},
    {code:'vi', name:'Vietnamese', fam:'other'},
    {code:'th', name:'Thai', fam:'other'},
    {code:'id', name:'Indonesian', fam:'other'},
    {code:'el', name:'Greek', fam:'other'},
    {code:'fi', name:'Finnish', fam:'other'},
    {code:'sw', name:'Swahili', fam:'other'}
  ];

  const state = {
    from: 'auto',
    to: 'es',
    detected: null,
    lastTranslated: '',
    debounce: null
  };

  const el = id => document.getElementById(id);
  const fromBtn = el('fromBtn'), toBtn = el('toBtn');
  const fromPanel = el('fromPanel'), toPanel = el('toPanel');
  const fromLabel = el('fromLabel'), toLabel = el('toLabel');
  const fromDot = el('fromDot'), toDot = el('toDot');
  const sourceText = el('sourceText');
  const outputText = el('outputText');
  const sourceCount = el('sourceCount');
  const outputCount = el('outputCount');
  const detectTag = el('detectTag');
  const statusDot = el('statusDot');
  const statusText = el('statusText');
  const errorBanner = el('errorBanner');
  const notesBox = el('notesBox');
  const copyBtn = el('copyBtn');
  const clearBtn = el('clearBtn');
  const translateBtn = el('translateBtn');
  const swapBtn = el('swapBtn');
  const autoToggle = el('autoToggle');

  function langByCode(code){ return LANGUAGES.find(l => l.code === code); }

  function buildPanel(panel, includeAuto, onPick){
    panel.innerHTML = '';
    const search = document.createElement('input');
    search.className = 'lang-search';
    search.placeholder = 'Search languages…';
    panel.appendChild(search);

    const list = document.createElement('div');
    panel.appendChild(list);

    function render(filter){
      list.innerHTML = '';
      const f = (filter || '').toLowerCase();
      if (includeAuto && 'auto-detect'.includes(f)) {
        const opt = document.createElement('div');
        opt.className = 'lang-option';
        opt.innerHTML = '<span class="lang-dot" style="background:#8FA79B;"></span><span>Auto-detect</span>';
        opt.onclick = () => onPick('auto');
        list.appendChild(opt);
      }
      LANGUAGES.filter(l => l.name.toLowerCase().includes(f)).forEach(l => {
        const opt = document.createElement('div');
        opt.className = 'lang-option';
        const fam = FAMILIES[l.fam];
        opt.innerHTML = `<span class="lang-dot" style="background:${fam.color};"></span><span>${l.name}</span><span class="fam">${fam.name}</span>`;
        opt.onclick = () => onPick(l.code);
        list.appendChild(opt);
      });
    }
    render('');
    search.oninput = () => render(search.value);
    search.onclick = e => e.stopPropagation();
  }

  function closeAllPanels(){
    fromPanel.classList.add('hidden');
    toPanel.classList.add('hidden');
  }

  buildPanel(fromPanel, true, code => {
    state.from = code;
    updateLangDisplay();
    closeAllPanels();
    maybeAutoTranslate(true);
  });
  buildPanel(toPanel, false, code => {
    state.to = code;
    updateLangDisplay();
    closeAllPanels();
    maybeAutoTranslate(true);
  });

  fromBtn.onclick = e => { e.stopPropagation(); toPanel.classList.add('hidden'); fromPanel.classList.toggle('hidden'); };
  toBtn.onclick = e => { e.stopPropagation(); fromPanel.classList.add('hidden'); toPanel.classList.toggle('hidden'); };
  document.addEventListener('click', closeAllPanels);

  function updateLangDisplay(){
    if (state.from === 'auto') {
      fromLabel.textContent = 'Auto-detect';
      fromDot.style.background = '#8FA79B';
    } else {
      const l = langByCode(state.from);
      fromLabel.textContent = l.name;
      fromDot.style.background = FAMILIES[l.fam].color;
    }
    const t = langByCode(state.to);
    toLabel.textContent = t.name;
    toDot.style.background = FAMILIES[t.fam].color;
  }
  updateLangDisplay();

  swapBtn.onclick = () => {
    if (state.from === 'auto' && !state.detected) return;
    const newFrom = state.from === 'auto' ? state.detected : state.from;
    const newTo = state.from === 'auto' ? state.from === 'auto' ? (langByCode(newFrom) ? newFrom : 'en') : state.from : state.from;
    const prevTo = state.to;
    state.from = newTo === state.from ? state.to : (state.from === 'auto' ? state.detected : state.from);
    state.from = state.from === 'auto' ? state.detected : state.from;
    // simplified, robust swap:
    const oldFrom = (state.from === 'auto' ? state.detected : state.from) || 'en';
    state.from = prevTo;
    state.to = oldFrom;
    updateLangDisplay();
    swapBtn.classList.add('spin');
    setTimeout(() => swapBtn.classList.remove('spin'), 350);
    const srcVal = sourceText.value;
    const outVal = outputText.classList.contains('placeholder') ? '' : outputText.textContent;
    sourceText.value = outVal;
    updateSourceCount();
    maybeAutoTranslate(true);
  };

  function updateSourceCount(){
    sourceCount.textContent = sourceText.value.length + ' characters';
  }
  sourceText.addEventListener('input', () => {
    updateSourceCount();
    maybeAutoTranslate(false);
  });
  updateSourceCount();

  clearBtn.onclick = () => {
    sourceText.value = '';
    updateSourceCount();
    resetOutput();
  };

  function resetOutput(){
    outputText.textContent = 'Your translation will appear here.';
    outputText.classList.add('placeholder');
    outputCount.textContent = '';
    copyBtn.disabled = true;
    notesBox.classList.add('hidden');
    detectTag.textContent = '';
    hideError();
  }

  function setStatus(mode, label){
    statusDot.className = 'status-dot' + (mode === 'busy' ? ' busy' : mode === 'err' ? ' err' : '');
    statusText.textContent = label;
  }

  function showError(msg){
    errorBanner.textContent = msg;
    errorBanner.classList.remove('hidden');
    setStatus('err', 'error');
  }
  function hideError(){
    errorBanner.classList.add('hidden');
  }

  copyBtn.onclick = () => {
    navigator.clipboard.writeText(outputText.textContent).then(() => {
      const old = copyBtn.textContent;
      copyBtn.textContent = 'copied';
      setTimeout(() => copyBtn.textContent = old, 1200);
    });
  };

  function maybeAutoTranslate(immediate){
    if (!autoToggle.checked) return;
    clearTimeout(state.debounce);
    if (immediate) { runTranslate(); return; }
    state.debounce = setTimeout(runTranslate, 700);
  }

  translateBtn.onclick = () => runTranslate();

  async function runTranslate(){
    const text = sourceText.value.trim();
    if (!text) { resetOutput(); return; }
    if (text === state.lastTranslated) return;

    hideError();
    setStatus('busy', 'translating…');
    translateBtn.disabled = true;

    const targetLang = langByCode(state.to).name;
    const sourceLangInstruction = state.from === 'auto'
      ? 'Detect the source language automatically.'
      : `The source language is ${langByCode(state.from).name}.`;

    const systemPrompt = `You are a precise translation engine embedded in an app. ${sourceLangInstruction}
Translate the user's text into ${targetLang}.
Respond with ONLY a single JSON object, no markdown fences, no preamble, no explanation outside the JSON. Shape exactly:
{"translation": "the translated text", "detected_language": "name of the detected/source language", "notes": "one short sentence on tone, idiom, or ambiguity worth flagging, or empty string if nothing notable"}`;

    try {
      const response = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-6",
          max_tokens: 1000,
          system: systemPrompt,
          messages: [{ role: "user", content: text }]
        })
      });

      if (!response.ok) throw new Error('Request failed (' + response.status + ')');
      const data = await response.json();
      const raw = (data.content || []).map(b => b.text || '').join('').trim();
      const cleaned = raw.replace(/^```json/i, '').replace(/^```/,'').replace(/```$/,'').trim();
      let parsed;
      try {
        parsed = JSON.parse(cleaned);
      } catch (e) {
        const match = cleaned.match(/\{[\s\S]*\}/);
        if (match) parsed = JSON.parse(match[0]);
        else throw new Error('Could not parse response');
      }

      outputText.textContent = parsed.translation || '';
      outputText.classList.remove('placeholder');
      outputCount.textContent = (parsed.translation || '').length + ' characters';
      copyBtn.disabled = !parsed.translation;

      if (parsed.detected_language) {
        state.detected = guessCodeFromName(parsed.detected_language) || state.detected;
        if (state.from === 'auto') detectTag.textContent = 'detected: ' + parsed.detected_language;
      }

      if (parsed.notes && parsed.notes.trim()) {
        notesBox.textContent = parsed.notes;
        notesBox.classList.remove('hidden');
      } else {
        notesBox.classList.add('hidden');
      }

      state.lastTranslated = text;
      setStatus('ready', 'ready');
    } catch (err) {
      showError('Translation failed — ' + err.message + '. Try again.');
    } finally {
      translateBtn.disabled = false;
    }
  }

  function guessCodeFromName(name){
    const n = name.toLowerCase();
    const found = LANGUAGES.find(l => n.includes(l.name.toLowerCase().split(' ')[0].toLowerCase()));
    return found ? found.code : null;
  }
})();
</script>
</body>
</html>
