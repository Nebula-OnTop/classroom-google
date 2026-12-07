<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JS Control Center</title>
<style>
:root{color-scheme:dark;--bg:#090a12;--panel:#141625;--line:#292d43;--muted:#9aa0b5;--purple:#8b5cf6;--text:#f4f4fb}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at top,#19132d 0,#090a12 48%);color:var(--text);font:15px/1.5 system-ui,Segoe UI,Arial,sans-serif;min-height:100vh;padding:28px}
main{max-width:1100px;margin:auto}
header{display:flex;align-items:center;justify-content:space-between;gap:16px;margin-bottom:22px}
h1{font-size:27px;margin:0;letter-spacing:-.5px}
.sub{color:var(--muted);font-size:13px;margin-top:3px}
.pill{border:1px solid var(--line);border-radius:99px;padding:6px 11px;color:#c4b5fd;font-size:12px}
.grid{display:grid;grid-template-columns:1.05fr .95fr;gap:16px}
.panel{background:rgba(20,22,37,.96);border:1px solid var(--line);border-radius:14px;padding:18px;box-shadow:0 14px 40px #0003}
h2{font-size:15px;margin:0 0 13px}
label{display:block;color:#c2c5d5;font-size:12px;margin:13px 0 6px}
input,textarea{width:100%;border:1px solid #343950;background:#0b0d17;color:var(--text);border-radius:8px;padding:11px 12px;font:14px system-ui;outline:none}
input:focus,textarea:focus{border-color:var(--purple);box-shadow:0 0 0 2px #8b5cf633}
textarea{height:300px;resize:vertical;font:13px/1.55 ui-monospace,SFMono-Regular,Consolas,monospace;tab-size:2}
button{border:0;border-radius:8px;padding:10px 13px;background:var(--purple);color:white;font-weight:650;cursor:pointer}
button:hover{filter:brightness(1.12)}
button.secondary{background:#292d43;color:#e4e4f2}
.actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:11px}
.actions button{flex:1}
.note{color:var(--muted);font-size:12px;margin:10px 0 0}
.preview-wrap{margin-top:16px}
iframe{width:100%;height:350px;border:1px solid var(--line);border-radius:9px;background:white}
.console{height:145px;overflow:auto;white-space:pre-wrap;background:#090b13;border:1px solid var(--line);border-radius:8px;padding:11px;font:12px/1.5 ui-monospace,monospace;color:#cbd5e1}
.warning{border:1px solid #6b4e23;background:#241b10;color:#f5d9a8;padding:12px;border-radius:9px;font-size:12px;margin-top:16px}
.good{color:#86efac}
@media(max-width:760px){body{padding:15px}.grid{grid-template-columns:1fr}header{align-items:flex-start;flex-direction:column}textarea{height:230px}}
</style>
</head>
<body>
<main>
<header>
  <div><h1>JS Control Center</h1><div class="sub">A local JavaScript editor and website preview</div></div>
  <div class="pill">Standalone HTML · No extension</div>
</header>

<div class="warning">
  <strong>Important browser limitation:</strong> This page cannot inspect other tabs or inject code into an unrelated website. Chrome blocks that for security. The editor below runs code only in this tool's own preview frame. A site may also refuse to load in the preview because of its embedding policy.
</div>

<div class="grid" style="margin-top:16px">
  <section class="panel">
    <h2>1. Website preview</h2>
    <label for="url">Website URL</label>
    <input id="url" type="url" placeholder="https://example.com">
    <div class="actions">
      <button id="load">Load in preview</button>
      <button class="secondary" id="open">Open in new tab</button>
    </div>
    <p class="note">If the website refuses to appear here, use “Open in new tab.” The editor will not be able to control that separate tab.</p>
    <div class="preview-wrap">
      <iframe id="preview" title="Website preview" sandbox="allow-scripts allow-forms allow-same-origin"></iframe>
    </div>
  </section>

  <section class="panel">
    <h2>2. JavaScript editor</h2>
    <label for="code">Code to run in the built-in preview</label>
    <textarea id="code" spellcheck="false" placeholder="console.log('Hello from JS Control Center!');"></textarea>
    <div class="actions">
      <button id="run">Run in preview</button>
      <button class="secondary" id="clear">Clear code</button>
    </div>
    <p class="note">This executes in a separate preview document created by this tool, not in the website opened in another tab.</p>
    <label>Output</label>
    <div id="output" class="console">Ready. Run some JavaScript to see output here.</div>
    <div class="actions">
      <button class="secondary" id="clearOutput">Clear output</button>
      <button class="secondary" id="copy">Copy JavaScript</button>
    </div>
  </section>
</div>
</main>

<script>
const $ = id => document.getElementById(id);
const preview = $('preview');
const output = $('output');

function log(message) {
  if (output.textContent.startsWith('Ready.')) output.textContent = '';
  output.textContent += String(message) + '\\n';
  output.scrollTop = output.scrollHeight;
}

function validUrl() {
  try {
    const u = new URL($('url').value.trim());
    if (u.protocol !== 'https:' && u.protocol !== 'http:') throw new Error();
    return u.href;
  } catch {
    log('Enter a valid http:// or https:// URL.');
    return null;
  }
}

$('load').addEventListener('click', () => {
  const url = validUrl();
  if (url) {
    preview.src = url;
    log('Loading preview: ' + url);
  }
});

$('open').addEventListener('click', () => {
  const url = validUrl();
  if (url) window.open(url, '_blank', 'noopener');
});

$('run').addEventListener('click', () => {
  const code = $('code').value;
  const escaped = code.replace(/<\/script/gi, '<\\/script');
  const safeCode = `
    <div style="font:14px system-ui;padding:16px;color:#222">
      <h3>JavaScript preview sandbox</h3>
      <p>Code is running in this isolated preview document.</p>
    </div>
    <script>
      const send = value => parent.postMessage({type:'js-control-output', value:String(value)}, '*');
      console.log = (...args) => send(args.join(' '));
      console.info = (...args) => send('[info] ' + args.join(' '));
      console.warn = (...args) => send('[warning] ' + args.join(' '));
      console.error = (...args) => send('[error] ' + args.join(' '));
      window.addEventListener('error', e => send('[error] ' + e.message));
      try {
        (async () => {
          ${escaped}
        })().catch(e => send('[error] ' + e.message));
      } catch(e) { send('[error] ' + e.message); }
    <\/script>`;
  preview.srcdoc = safeCode;
  output.textContent = 'Running code in the built-in sandbox...\\n';
});

window.addEventListener('message', event => {
  if (event.source !== preview.contentWindow || !event.data || event.data.type !== 'js-control-output') return;
  log(event.data.value);
});

$('clear').addEventListener('click', () => $('code').value = '');
$('clearOutput').addEventListener('click', () => output.textContent = '');
$('copy').addEventListener('click', async () => {
  try {
    await navigator.clipboard.writeText($('code').value);
    log('JavaScript copied to clipboard.');
  } catch {
    $('code').focus();
    $('code').select();
    log('Clipboard permission unavailable. Code selected; press Ctrl+C.');
  }
});
</script>
</body>
</html>
