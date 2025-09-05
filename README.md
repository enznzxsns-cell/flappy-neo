<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
  <title>Flappy Neo — Clouds, Grass, Round Bird + Scoreboard</title>
  <style>
    html,body{height:100%;margin:0}
    body{font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial; background:#030610; color:#eaf2ff;}
    .wrap{display:flex;flex-direction:column;height:100%}
    header{padding:10px 14px; display:flex; align-items:center; justify-content:space-between; background:linear-gradient(180deg, rgba(3,6,16,.7), rgba(3,6,16,.25)); backdrop-filter: blur(6px); position:sticky; top:0; z-index:2}
    .title{font-weight:800; letter-spacing:.2px}
    .btn{border:0; border-radius:999px; padding:8px 12px; background:rgba(255,255,255,.06); color:#eaf2ff; cursor:pointer}
    .btn:active{transform:scale(.98)}
    #game{flex:1; display:grid; place-items:center; background:radial-gradient(1200px 600px at 50% 10%, #0b1b3a 0%, #070f26 40%, #060a18 100%)}
    canvas{display:block; width:100%; height:100%; touch-action:manipulation}
    .hud{position:fixed; left:0; right:0; bottom:10px; display:flex; justify-content:center; gap:10px; z-index:3}
    .hud .btn{background:linear-gradient(180deg, rgba(255,255,255,.12), rgba(255,255,255,.06)); box-shadow:0 6px 18px rgba(0,0,0,.35)}
    .toast{position:fixed; top:64px; left:50%; transform:translateX(-50%); background:rgba(0,0,0,.35); border:1px solid rgba(255,255,255,.1); color:#fff; padding:8px 12px; border-radius:999px; font-size:13px; z-index:4}
    /* Scoreboard badge */
    .scorebox{position:fixed; top:64px; right:12px; z-index:4; background:rgba(0,0,0,.35); border:1px solid rgba(255,255,255,.1); padding:8px 10px; border-radius:12px; font-size:12px; line-height:1.2}
    .scorebox b{font-size:13px}
    @media (max-width:480px){
      .scorebox{top:56px}
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="title">🐦 Flappy Neo — High Graphics</div>
      <div>
        <button class="btn" id="pauseBtn" aria-label="Pause or resume">Pause</button>
        <button class="btn" id="restartBtn" aria-label="Restart">Restart</button>
      </div>
    </header>
    <div id="game">
      <canvas id="c"></canvas>
    </div>
    <div class="hud">
      <button class="btn" id="tapBtn" aria-label="Tap to flap">Tap / Flap</button>
    </div>
    <div class="toast" id="hint">Tap anywhere • Space/↑ to flap</div>
    <div class="scorebox" id="scorebox">
      <div><b>Best:</b> <span id="bestVal">0</span></div>
      <div><b>Last:</b> <span id="lastVal">0</span></div>
      <div><b>Now:</b> <span id="nowVal">0</span></div>
      <div id="deltaLine" style="opacity:.9"></div>
    </div>
  </div>

  <script>
  (function(){
    const canvas = document.getElementById('c');
    const ctx = canvas.getContext('2d');
    const tapBtn = document.getElementById('tapBtn');
    const pauseBtn = document.getElementById('pauseBtn');
    const restartBtn = document.getElementById('restartBtn');
    const hint = document.getElementById('hint');

    const bestVal = document.getElementById('bestVal');
    const lastVal = document.getElementById('lastVal');
    const nowVal  = document.getElementById('nowVal');
    const deltaLine = document.getElementById('deltaLine');

    // persistent scores
    const LS_KEYS = { best:'flappy_best', last:'flappy_last' };
    function getLS(k, d=0){ try{ return parseInt(localStorage.getItem(k) || d, 10); }catch(e){ return d; } }
    function setLS(k, v){ try{ localStorage.setItem(k, String(v)); }catch(e){} }
    function updateScorebox(now){
      bestVal.textContent = game.best;
      lastVal.textContent = getLS(LS_KEYS.last, 0);
      nowVal.textContent  = now;
      const last = getLS(LS_KEYS.last, 0);
      const diff = now - last;
      if(now === 0){ deltaLine.textContent = ''; return; }
      if(diff > 0) { deltaLine.textContent = `▲ +${diff} vs last game`; deltaLine.style.color = '#4ade80'; }
      else if(diff < 0) { deltaLine.textContent = `▼ ${diff} vs last game`; deltaLine.style.color = '#f87171'; }
      else { deltaLine.textContent = `＝ same as last game`; deltaLine.style.color = '#93c5fd'; }
    }

    // --- Resize & DPR handling ---
    const state = { w:0, h:0, dpr:Math.max(1, Math.min(2, window.devicePixelRatio || 1)) };
    function resize(){
      const w = canvas.clientWidth || window.innerWidth;
      const h = canvas.clientHeight || (window.innerHeight - 80);
      state.w = w; state.h = h;
      canvas.width = Math.floor(w * state.dpr);
      canvas.height = Math.floor(h * state.dpr);
      ctx.setTransform(state.dpr,0,0,state.dpr,0,0);
      buildGradients();
    }
    window.addEventListener('resize', resize, {passive:true});

    // --- Game data ---
    const game = {
      running: true,
      started: false,
      score: 0, best: getLS(LS_KEYS.best, 0),
      t: 0,
      bird: { x: 120, y: 240, r: 16, vy: 0, rot: 0 },
      pipes: [],
      stars: [],
      hills: [],
      clouds: [],
      grass: []
    };

    // --- Graphics helpers ---
    let skyGrad, pipeGradTop, pipeGradBot, turfGrad;
    function buildGradients(){
      skyGrad = ctx.createLinearGradient(0,0,0,state.h);
      skyGrad.addColorStop(0,'#0d2148');
      skyGrad.addColorStop(.5,'#0a1530');
      skyGrad.addColorStop(1,'#060a18');

      pipeGradTop = ctx.createLinearGradient(0,0,0,180);
      pipeGradTop.addColorStop(0,'#1bd9a2');
      pipeGradTop.addColorStop(1,'#0aa37b');

      pipeGradBot = ctx.createLinearGradient(0,0,0,180);
      pipeGradBot.addColorStop(0,'#19c48f');
      pipeGradBot.addColorStop(1,'#0a8a66');

      turfGrad = ctx.createLinearGradient(0,0,0,90);
      turfGrad.addColorStop(0,'#0c3d1e');
      turfGrad.addColorStop(.5,'#0c2f1a');
      turfGrad.addColorStop(1,'#0a2315');
    }

    function drawGlowRect(x,y,w,h,fill,color){
      ctx.save();
      ctx.shadowColor = color || 'rgba(0,200,255,.35)';
      ctx.shadowBlur = 18;
      ctx.fillStyle = fill; ctx.fillRect(x,y,w,h);
      ctx.restore();
    }

    // --- World setup ---
    function reset(){
      game.score = 0; game.t = 0; game.started = false; game.running = true;
      game.bird = { x: Math.max(96, state.w*0.25), y: state.h*0.45, r: 18, vy: 0, rot: 0 };
      game.pipes.length = 0; game.stars.length = 0; game.hills.length = 0; game.clouds.length=0; game.grass.length=0;

      // stars (subtle twinkle)
      for(let i=0;i<80;i++) game.stars.push({x:Math.random()*state.w, y:Math.random()*state.h*0.4, r:Math.random()*1.6, s:Math.random()*0.6+0.2});

      // clouds (large & small)
      for(let i=0;i<10;i++){
        const big = Math.random() < 0.5;
        game.clouds.push({
          x: Math.random()*state.w,
          y: 30 + Math.random()*state.h*0.35,
          w: big? 160+Math.random()*200 : 90+Math.random()*120,
          h: big? 60+Math.random()*40  : 40+Math.random()*30,
          s: big? 0.15+Math.random()*0.1 : 0.25+Math.random()*0.15,
          a: 0.12 + Math.random()*0.1
        });
      }

      // parallax hills
      for(let i=0;i<6;i++) game.hills.push({z: i<3?1:2, off: Math.random()*2000});

      // grass blades (near the ground)
      const groundY = state.h-80;
      for(let i=0;i<220;i++){
        game.grass.push({
          x: Math.random()*state.w,
          baseY: groundY + 6 + Math.random()*10,
          h: 10 + Math.random()*20,
          sway: Math.random()*Math.PI*2,
          spd: 0.02 + Math.random()*0.02
        });
      }

      updateScorebox(0);
    }

    // --- Controls ---
    function flap(){ if(!game.running){ reset(); } game.started = true; game.bird.vy = -8.8; }
    window.addEventListener('keydown', (e)=>{ if(e.key===' '|| e.key==='ArrowUp'){ flap(); e.preventDefault(); } if(e.key==='p') togglePause(); });
    canvas.addEventListener('pointerdown', flap, {passive:true}); tapBtn.addEventListener('click', flap, {passive:true});
    restartBtn.addEventListener('click', ()=>{ reset(); });
    function togglePause(){ game.running = !game.running; pauseBtn.textContent = game.running? 'Pause':'Resume'; }
    pauseBtn.addEventListener('click', togglePause);

    // --- Pipe spawn ---
    function spawnPipe(){
      const gap = Math.max(150, Math.min(230, 230 - Math.floor(game.score*0.7))); // adaptive gap
      const minTop = 80, maxTop = state.h - gap - 140;
      const top = minTop + Math.random()*(maxTop - minTop);
      const speed = 2.6 + Math.min(2.2, game.score*0.02);
      game.pipes.push({ x: state.w+60, top: top, gap: gap, w: 74, passed:false, speed });
    }

    // --- Physics & Update ---
    let lastTime = 0; const STEP = 1000/60; let acc = 0;
    function update(dt){
      if(!game.running){ return; }
      game.t += dt;
      if(game.started){
        // gravity
        game.bird.vy += 0.42;
        game.bird.y += game.bird.vy;
        game.bird.rot = Math.atan2(game.bird.vy, 10) * 0.6;

        // pipes
        if(game.pipes.length===0 || (game.pipes[game.pipes.length-1].x < state.w*0.55)) spawnPipe();
        for(const p of game.pipes){ p.x -= p.speed; }
        while(game.pipes.length && game.pipes[0].x + game.pipes[0].w < -10) game.pipes.shift();

        // scoring & collision
        for(const p of game.pipes){
          if(!p.passed && p.x + p.w < game.bird.x){ p.passed = true; game.score++; pulse(); updateScorebox(game.score); }
          if(collidePipe(p)){ gameOver(); break; }
        }

        // world objects
        for(const c of game.clouds){ c.x -= c.s; if(c.x + c.w < -10){ c.x = state.w + 40; c.y = 30 + Math.random()*state.h*0.35; } }
        for(const g of game.grass){ g.sway += g.spd; }

        // ground / ceiling
        const groundY = state.h - 80;
        if(game.bird.y + game.bird.r > groundY){ gameOver(); }
        if(game.bird.y - game.bird.r < 0){ game.bird.y = game.bird.r; game.bird.vy = 0; }
      }
    }

    function collidePipe(p){
      // Circle vs AABB (bird is circle now)
      const bx = game.bird.x, by = game.bird.y, br = game.bird.r-2;
      const px1 = p.x, px2 = p.x + p.w;
      const topY = p.top; const botY = p.top + p.gap;

      // clamp circle center to rect bounds
      // test top rect
      const cx1 = Math.max(px1, Math.min(bx, px2));
      const cy1 = Math.max(0, Math.min(by, topY));
      const dx1 = bx - cx1, dy1 = by - cy1;
      if(dx1*dx1 + dy1*dy1 < br*br) return true;

      // test bottom rect
      const cx2 = Math.max(px1, Math.min(bx, px2));
      const cy2 = Math.max(botY, Math.min(by, state.h));
      const dx2 = bx - cx2, dy2 = by - cy2;
      if(dx2*dx2 + dy2*dy2 < br*br) return true;

      return false;
    }

    // --- Pretty HUD pulse ---
    let pulseT = 0; function pulse(){ pulseT = 1; }

    // --- Draw ---
    function draw(){
      // sky
      ctx.fillStyle = skyGrad; ctx.fillRect(0,0,state.w,state.h);

      // distant stars (subtle)
      for(const s of game.stars){
        ctx.globalAlpha = 0.45 + 0.55*Math.sin((game.t*0.002 + s.s*5));
        ctx.beginPath(); ctx.arc(s.x, s.y, s.r, 0, Math.PI*2); ctx.fillStyle = '#cfe7ff'; ctx.fill();
      }
      ctx.globalAlpha = 1;

      // parallax hills
      drawHills(0.18, 90, '#0b1430');
      drawHills(0.34, 60, '#09102a');

      // clouds
      for(const c of game.clouds){ drawCloud(c); }

      // pipes
      for(const p of game.pipes){
        drawPipe(p.x, 0, p.w, p.top, pipeGradTop);
        drawPipe(p.x, p.top + p.gap, p.w, state.h, pipeGradBot);
      }

      // ground turf + grass
      const groundY = state.h - 80;
      drawGlowRect(-10, groundY, state.w+20, 110, '#061520', 'rgba(0,0,0,.6)');
      // turf
      ctx.fillStyle = turfGrad; ctx.fillRect(0, groundY, state.w, 80);
      // grass blades
      for(const g of game.grass){
        const sway = Math.sin(g.sway)*4;
        drawBlade(g.x, g.baseY, g.h, sway);
      }

      // round bird
      drawBird();

      // HUD score (center big)
      ctx.save();
      ctx.textAlign='center'; ctx.textBaseline='top';
      const sScale = 1 + pulseT*0.15; pulseT = Math.max(0, pulseT - 0.06);
      ctx.translate(state.w/2, 20); ctx.scale(sScale,sScale);
      ctx.shadowColor='rgba(0,0,0,.5)'; ctx.shadowBlur=10; ctx.fillStyle='#fff'; ctx.font='bold 36px system-ui, sans-serif';
      ctx.fillText(game.score.toString(), 0, 0);
      ctx.restore();

      // intro / game over text
      if(!game.started){ centerText('Tap to start', 'Space/↑ or Tap'); }
      if(!game.running && game.started){
        const last = getLS(LS_KEYS.last, 0);
        const headline = (game.score > game.best) ? '🏆 New High Score!' : 'Game Over';
        centerText(headline, `Score: ${game.score}  •  Last: ${last}  •  Best: ${game.best}`);
      }
    }

    function drawCloud(c){
      ctx.save();
      ctx.globalAlpha = c.a;
      const grad = ctx.createLinearGradient(c.x, c.y-c.h*0.6, c.x, c.y+c.h*0.6);
      grad.addColorStop(0,'#e6f3ff'); grad.addColorStop(1,'#bcd5f5');
      ctx.fillStyle = grad;
      blobbyCloud(c.x, c.y, c.w, c.h);
      ctx.restore();
    }

    function blobbyCloud(x,y,w,h){
      ctx.beginPath();
      // three overlapping circles to form a soft cloud
      ctx.arc(x - w*0.25, y, h*0.55, 0, Math.PI*2);
      ctx.arc(x, y - h*0.2, h*0.7, 0, Math.PI*2);
      ctx.arc(x + w*0.25, y, h*0.6, 0, Math.PI*2);
      ctx.closePath(); ctx.fill();
      // soft base
      ctx.fillRect(x - w*0.35, y + h*0.2, w*0.7, h*0.3);
    }

    function drawBlade(x, baseY, h, sway){
      ctx.save();
      ctx.translate(x, baseY);
      ctx.beginPath();
      ctx.moveTo(0,0);
      ctx.quadraticCurveTo(sway*0.4, -h*0.6, sway, -h);
      ctx.quadraticCurveTo(sway*0.6, -h*0.6, 0, 0);
      ctx.fillStyle = '#1faa59';
      ctx.globalAlpha = 0.85;
      ctx.fill();
      ctx.restore();
    }

    function drawPipe(x, y, w, h, grad){
      ctx.save();
      ctx.fillStyle = grad; ctx.strokeStyle = 'rgba(0,0,0,.28)'; ctx.lineWidth = 2;
      ctx.beginPath(); ctx.rect(x, y, w, h); ctx.fill(); ctx.stroke();
      // glossy highlight
      const gx = x + w*0.12; ctx.fillStyle = 'rgba(255,255,255,.12)'; ctx.fillRect(gx, y, 6, h);
      // cap shadow
      ctx.fillStyle = 'rgba(0,0,0,.18)'; ctx.fillRect(x-6, y+h-10, w+12, 10);
      ctx.restore();
    }

    function drawBird(){
      const b = game.bird;
      ctx.save();
      ctx.translate(b.x, b.y);
      ctx.rotate(b.rot);

      // body (round gradient)
      const g = ctx.createRadialGradient(-4,-6,4, 0,0, b.r+6);
      g.addColorStop(0,'#ffe6bf');
      g.addColorStop(0.65,'#ffc57a');
      g.addColorStop(1,'#ff9f5a');
      ctx.fillStyle = g;
      ctx.beginPath(); ctx.arc(0,0,b.r,0,Math.PI*2); ctx.fill();

      // wing (soft)
      ctx.globalAlpha = 0.85;
      ctx.fillStyle = 'rgba(255,255,255,.85)';
      ctx.beginPath(); ctx.ellipse(-4,2, b.r*0.7, b.r*0.5, -0.6, 0, Math.PI*2); ctx.fill();
      ctx.globalAlpha = 1;

      // eye
      ctx.beginPath(); ctx.arc(6, -6, 4, 0, Math.PI*2); ctx.fillStyle='#fff'; ctx.fill();
      ctx.beginPath(); ctx.arc(7, -6, 2, 0, Math.PI*2); ctx.fillStyle='#1b1b1b'; ctx.fill();

      // beak (tri)
      ctx.beginPath(); ctx.moveTo(b.r-2, 0); ctx.lineTo(b.r+10, 4); ctx.lineTo(b.r-2, 8); ctx.closePath(); ctx.fillStyle='#ffc557'; ctx.fill();

      ctx.restore();
    }

    function roundRect(x,y,w,h,r){ ctx.beginPath(); ctx.moveTo(x+r,y); ctx.arcTo(x+w,y,x+w,y+h,r); ctx.arcTo(x+w,y+h,x,y+h,r); ctx.arcTo(x,y+h,x,y,r); ctx.arcTo(x,y,x+w,y,r); }

    function centerText(a,b){
      ctx.save();
      ctx.textAlign='center'; ctx.textBaseline='middle';
      ctx.shadowColor='rgba(0,0,0,.6)'; ctx.shadowBlur=18; ctx.fillStyle='#fff';
      ctx.font='600 28px system-ui, sans-serif'; ctx.fillText(a, state.w/2, state.h*0.35);
      ctx.font='14px system-ui, sans-serif'; ctx.fillStyle='rgba(255,255,255,.9)'; ctx.fillText(b, state.w/2, state.h*0.35+34);
      ctx.restore();
    }

    function drawHills(speed, height, color){
      const t = (game.t*speed*0.02);
      ctx.fillStyle = color;
      ctx.beginPath();
      const baseY = state.h - 100; ctx.moveTo(0, baseY);
      for(let x=0;x<=state.w;x+=8){
        const y = baseY - Math.sin((x+t)*0.01) * height - Math.cos((x*0.5 + t*0.8)*0.01)*height*0.25;
        ctx.lineTo(x,y);
      }
      ctx.lineTo(state.w, state.h); ctx.lineTo(0, state.h); ctx.closePath(); ctx.fill();
    }

    function gameOver(){
      game.running = false;
      // update persistent scores
      const prevBest = game.best;
      const prevLast = getLS(LS_KEYS.last, 0);
      setLS(LS_KEYS.last, game.score);
      if(game.score > game.best){ game.best = game.score; setLS(LS_KEYS.best, game.best); }
      // refresh scoreboard box
      updateScorebox(game.score);
    }

    // --- Main loop (fixed timestep) ---
    function frame(ts){
      if(!lastTime) lastTime = ts; let delta = ts - lastTime; lastTime = ts; if(delta>100) delta=100;
      acc += delta;
      while(acc >= STEP){ update(STEP); acc -= STEP; }
      draw();
      requestAnimationFrame(frame);
    }

    // --- Start ---
    resize(); reset(); requestAnimationFrame(frame);

    // Hide hint after a moment
    setTimeout(()=>{ hint.style.display='none'; }, 4000);
  })();
  </script>
</body>
</html>
