<!doctype html>

<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Message for Tannistho</title>
  <style>
    :root{--bg:#0f172a;--card:#0b1220;--accent:#ef4444;--muted:#9ca3af;}
    html,body{height:100%;margin:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Noto Sans', 'Helvetica Neue', Arial; background:linear-gradient(180deg,#071024 0%, #081026 60%);color:#e6eef8}
    .wrap{min-height:100%;display:flex;align-items:center;justify-content:center;padding:24px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));border:1px solid rgba(255,255,255,0.04);backdrop-filter:blur(6px);width:100%;max-width:720px;border-radius:12px;padding:28px;box-shadow:0 8px 30px rgba(2,6,23,0.6)}
    header{display:flex;align-items:center;gap:14px}
    .avatar{width:56px;height:56px;border-radius:10px;background:linear-gradient(135deg,#6366f1,#06b6d4);display:flex;align-items:center;justify-content:center;font-weight:700;color:white}
    h1{font-size:20px;margin:0}
    p.lead{margin:8px 0 18px;color:var(--muted)}
    .message{background:#021127;border-radius:10px;padding:18px;font-size:18px;line-height:1.5;border:1px solid rgba(255,255,255,0.03)}
    .actions{display:flex;gap:10px;margin-top:16px}
    button{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:10px 14px;border-radius:8px;color:inherit;cursor:pointer}
    button.primary{background:linear-gradient(90deg,#10b981,#06b6d4);border:0;color:#032; font-weight:600}
    small{display:block;margin-top:12px;color:var(--muted)}
    .note{margin-top:14px;color:var(--muted);font-size:13px}
    .toast{position:fixed;right:18px;bottom:18px;background:#091028;padding:10px 14px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);box-shadow:0 6px 20px rgba(2,6,23,0.6);display:none}
    @media (max-width:520px){.message{font-size:16px;padding:14px}}
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card" role="main">
      <header>
        <div class="avatar">BR</div>
        <div>
          <h1>Message preview — Tannistho</h1>
          <p class="lead">A short, brotherly message styled for share. Use the copy button to paste it in chat or messenger.</p>
        </div>
      </header><div class="message" id="msgBox" tabindex="0">sorry, bro ajke ami taratari chole esechi toke fele sorry bruh , jani kichu mone korisni . Ar koris o na</div>

  <div class="actions">
    <button class="primary" id="copyBtn">Copy message</button>
    <button id="editBtn">Edit text</button>
  </div>

  <div class="note">Tip: Press the green button to copy. Click edit to change the words, then copy again.</div>
</div>

  </div>  <div class="toast" id="toast">Copied to clipboard</div>  <script>
    const copyBtn = document.getElementById('copyBtn');
    const editBtn = document.getElementById('editBtn');
    const msgBox = document.getElementById('msgBox');
    const toast = document.getElementById('toast');

    copyBtn.addEventListener('click', async () => {
      const text = msgBox.textContent.trim();
      try{
        await navigator.clipboard.writeText(text);
        showToast('Copied to clipboard');
      }catch(e){
        showToast('Unable to copy — select and copy manually');
      }
    });

    editBtn.addEventListener('click', () => {
      const current = msgBox.textContent;
      const edited = prompt('Edit the message:', current);
      if(edited !== null){ msgBox.textContent = edited; }
    });

    function showToast(t){
      toast.textContent = t; toast.style.display = 'block';
      setTimeout(()=>{ toast.style.display='none'; },1500);
    }

    // Make message focusable for keyboard users
    msgBox.addEventListener('keydown', (e)=>{
      if(e.key === 'Enter') copyBtn.click();
    });
  </script></body>
</html>
