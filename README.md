
Generated Code
import os
os.makedirs('output', exist_ok=True)
html = r'''<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Be My Valentine</title>
  <style>
    :root { --bg1:#ffdee9; --bg2:#b5fffc; --card:rgba(255,255,255,0.78); --text:#5a2143; --yes:#ff5da2; --no:#6b7280; }
    * { box-sizing:border-box; }
    body { margin:0; min-height:100vh; display:grid; place-items:center; font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif; background:linear-gradient(135deg,var(--bg1),var(--bg2)); overflow:hidden; color:var(--text); }
    .card { width:min(92vw,520px); padding:28px 22px; border-radius:28px; background:var(--card); backdrop-filter:blur(10px); box-shadow:0 20px 60px rgba(0,0,0,0.12); text-align:center; position:relative; z-index:2; }
    h1 { margin:0 0 10px; font-size:clamp(2rem,6vw,3.2rem); }
    p { margin:0 0 20px; font-size:1.1rem; }
    .emoji { font-size:clamp(3rem,10vw,5rem); line-height:1; min-height:1.2em; margin:10px 0 18px; transition:transform .2s ease; }
    .buttons { display:flex; gap:14px; justify-content:center; flex-wrap:wrap; }
    button { border:none; padding:14px 28px; border-radius:999px; font-size:1rem; font-weight:700; cursor:pointer; transition:transform .15s ease, box-shadow .15s ease, opacity .15s ease; }
    button:active { transform:scale(0.96); }
    #yesBtn { background:var(--yes); color:white; box-shadow:0 10px 20px rgba(255,93,162,.35); }
    #noBtn { background:#edf0f5; color:var(--no); }
    .hidden { display:none; }
    .float { position:fixed; left:50%; top:50%; font-size:2rem; pointer-events:none; animation:pop 1.6s ease-out forwards; z-index:1; }
    @keyframes pop { 0% { transform:translate(-50%,-50%) scale(.5); opacity:0; } 15% { opacity:1; } 100% { transform:translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1.6); opacity:0; } }
    .message { font-size:clamp(1.5rem,4vw,2.2rem); font-weight:800; color:#d81b60; margin-top:8px; }
    .tiny { font-size:.95rem; opacity:.85; margin-top:10px; }
  </style>
</head>
<body>
  <div class="card" id="card">
    <h1>Will you be my Valentine?</h1>
    <div class="emoji" id="emoji">🥺</div>
    <p id="prompt">Tap a button below.</p>
    <div class="buttons">
      <button id="yesBtn">Yes 💖</button>
      <button id="noBtn">No 🙈</button>
    </div>
    <div class="message hidden" id="thanks">Thankyou ❤️</div>
    <div class="tiny" id="countText"></div>
  </div>
  <script>
    const emoji=document.getElementById('emoji'), prompt=document.getElementById('prompt'), yesBtn=document.getElementById('yesBtn'), noBtn=document.getElementById('noBtn'), thanks=document.getElementById('thanks'), countText=document.getElementById('countText');
    let noCount=0;
    function cry(){ noCount++; emoji.textContent='😭'; prompt.textContent=noCount<3?'Oh no, please say yes...':'Just one more tap...'; countText.textContent=`No taps: ${noCount}/3`; emoji.style.transform='scale(1.08)'; setTimeout(()=>emoji.style.transform='scale(1)',180); }
    function showerLove(){ document.querySelector('h1').textContent='Yayyy!'; emoji.textContent='😍'; prompt.textContent='Thankyou for saying yes!'; thanks.classList.remove('hidden'); yesBtn.classList.add('hidden'); noBtn.classList.add('hidden'); countText.textContent=''; for(let i=0;i<30;i++){ const el=document.createElement('div'); el.className='float'; el.textContent=['💖','💘','💞','💕','❤️','🌹'][Math.floor(Math.random()*6)]; el.style.setProperty('--dx',(Math.random()*500-250)+'px'); el.style.setProperty('--dy',(Math.random()*500-320)+'px'); el.style.fontSize=(1.2+Math.random()*1.8)+'rem'; document.body.appendChild(el); setTimeout(()=>el.remove(),1700);} }
    noBtn.addEventListener('click', cry); yesBtn.addEventListener('click', showerLove);
  </script>
</body>
</html>'''
path = 'output/valentine_page.html'
with open(path, 'w', encoding='utf-8') as f:
    f.write(html)
print(path)
