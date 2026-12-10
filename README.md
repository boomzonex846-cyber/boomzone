<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BOOMZONE</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
    body { background: radial-gradient(circle at top, #2d0707, #08080a 75%); color: #fff; min-height: 100vh; display: flex; justify-content: center; align-items: center; padding: 20px; overflow-x: hidden; perspective: 1000px; }
    #particles { position: fixed; inset: 0; z-index: 0; pointer-events: none; }
    #cursor-glow { position: fixed; width: 260px; height: 260px; background: radial-gradient(circle, rgba(255,40,40,0.18), transparent 70%); border-radius: 50%; pointer-events: none; transform: translate(-50%,-50%); z-index: 0; }
    #enter-screen { position: fixed; inset: 0; background: rgba(8,8,10,0.98); display: flex; flex-direction: column; justify-content: center; align-items: center; gap: 10px; z-index: 9999; cursor: pointer; }
    .enter-title { font-size: 1.5rem; letter-spacing: 4px; color: #ff3b3b; font-weight: bold; text-shadow: 0 0 18px #ff3b3b; animation: pulse 1.4s infinite alternate; }
    .enter-sub { font-size: 12px; color: #777; letter-spacing: 2px; }
    @keyframes pulse { from { opacity: 0.5; transform: scale(0.97); } to { opacity: 1; transform: scale(1.04); } }
    .card { position: relative; z-index: 1; width: 100%; max-width: 580px; background: rgba(16,16,20,0.88); backdrop-filter: blur(12px); border: 1px solid #4d1414; border-radius: 18px; overflow: hidden; box-shadow: 0 0 45px rgba(255,30,30,0.22); transition: transform 0.15s ease-out; }
    .banner { position: relative; height: 190px; overflow: hidden; padding: 15px; display: flex; flex-direction: column; gap: 8px; }
    .banner-video { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; z-index: 0; }
    .banner-overlay { position: absolute; inset: 0; background: linear-gradient(to bottom, rgba(0,0,0,0.15), #101014); z-index: 1; }
    .tab { position: relative; z-index: 2; width: fit-content; padding: 6px 14px; background: rgba(18,18,24,0.85); border: 1px solid rgba(255,255,255,0.08); border-radius: 6px; font-size: 13px; color: #ccc; cursor: pointer; transition: 0.25s; }
    .tab.active, .tab:hover { background: #e62e2e; color: #fff; font-weight: bold; box-shadow: 0 0 14px rgba(230,46,46,0.8); }
    .content { position: relative; z-index: 2; padding: 0 25px 25px; margin-top: -48px; }
    .avatar-wrap { position: relative; width: 98px; height: 98px; }
    .avatar { width: 98px; height: 98px; border-radius: 50%; border: 3px solid #ff3b3b; object-fit: cover; background: #1a1a1f; animation: glow 2.2s infinite alternate; }
    .status-dot { position: absolute; bottom: 5px; right: 5px; width: 18px; height: 18px; border-radius: 50%; background: #23a55a; border: 3px solid #101014; box-shadow: 0 0 10px #23a55a; }
    @keyframes glow { from { box-shadow: 0 0 12px rgba(255,59,59,0.45); } to { box-shadow: 0 0 28px rgba(255,59,59,0.95); } }
    h1 { color: #ff3b3b; margin-top: 12px; font-size: 27px; letter-spacing: 2.5px; text-shadow: 0 0 12px rgba(255,59,59,0.6); }
    .tagline { font-family: monospace; color: #bbb; font-size: 13px; margin: 6px 0 18px; min-height: 18px; }
    .cursor { display: inline-block; width: 8px; background: #ff3b3b; animation: blink 0.8s infinite; }
    @keyframes blink { 50% { opacity: 0; } }
    .tab-panel { display: none; }
    .tab-panel.active { display: block; animation: fade 0.35s ease; }
    @keyframes fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }
    .section-title { color: #ff3b3b; font-size: 12px; font-weight: bold; letter-spacing: 1.5px; margin: 18px 0 10px; border-top: 1px solid #2b1616; padding-top: 14px; }
    .about-text { color: #ccc; font-size: 14px; line-height: 1.6; }
    .skills { display: flex; flex-wrap: wrap; gap: 10px; }
    .skill-badge { background: #1b1b22; border: 1px solid #2c2c35; padding: 8px 13px; border-radius: 8px; font-size: 13px; transition: 0.25s; }
    .skill-badge:hover { border-color: #ff3b3b; background: #2d1114; transform: translateY(-2px); }
    .connections { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .conn-card { background: #18181f; border: 1px solid #292933; padding: 14px; border-radius: 10px; text-decoration: none; color: #fff; transition: 0.25s; }
    .conn-card:hover { border-color: #ff3b3b; transform: translateY(-3px); }
    .conn-card small { display: block; color: #888; font-size: 12px; margin-top: 3px; }
    .stats-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 10px; margin-top: 10px; }
    .stat-box { background: #18181f; border: 1px solid #2c1c1c; padding: 14px 10px; border-radius: 10px; text-align: center; }
    .stat-box h3 { color: #ff3b3b; font-size: 20px; }
    .stat-box p { color: #999; font-size: 12px; margin-top: 4px; }
    .gallery-img { width: 100%; height: 150px; object-fit: cover; border-radius: 10px; border: 1px solid #331818; margin-top: 10px; }
    .music-btn { position: fixed; bottom: 20px; right: 20px; z-index: 10; background: #e62e2e; color: #fff; border: none; padding: 10px 18px; border-radius: 30px; cursor: pointer; font-weight: bold; box-shadow: 0 0 18px rgba(230,46,46,0.65); }
  </style>
</head>
<body>
  <div id="cursor-glow"></div>
  <canvas id="particles"></canvas>

  <div id="enter-screen">
    <div class="enter-title">[ CLICK TO ENTER ]</div>
    <div class="enter-sub">EXPERIENCE BOOMZONE</div>
  </div>

  <audio id="bg-music" loop>
    <source src="NEFFEX - Fight Back (Barren Gates Remix) [Copyright Free].mp3" type="audio/mpeg" />
  </audio>

  <div class="card" id="profile-card">
    <div class="banner">
      <video class="banner-video" autoplay loop muted playsinline poster="1324832.png">
        <source src="banner.mp4" type="video/mp4" />
      </video>
      <div class="banner-overlay"></div>
      <div class="tab active" data-tab="explore">Explore</div>
      <div class="tab" data-tab="stats">Stats</div>
      <div class="tab" data-tab="gallery">Gallery</div>
    </div>

    <div class="content">
      <div class="avatar-wrap">
        <img src="1324832.png" alt="Profile" class="avatar" />
        <span class="status-dot"></span>
      </div>
      <h1>BOOMZONE</h1>
      <p class="tagline"><span id="typed-text"></span><span class="cursor">&nbsp;</span></p>

      <div id="explore" class="tab-panel active">
        <div class="section-title">ABOUT ME</div>
        <p class="about-text">I'm BOOMZONE. A passionate developer and gamer focused on Web Development, Discord Bot Development, and unique gaming tools.</p>
        <div class="section-title">SKILLS</div>
        <div class="skills">
          <span class="skill-badge">HTML5</span>
          <span class="skill-badge">CSS3</span>
          <span class="skill-badge">JavaScript</span>
          <span class="skill-badge">Python</span>
          <span class="skill-badge">Gaming</span>
        </div>
        <div class="section-title">CONNECTIONS</div>
        <div class="connections">
          <a href="https://discord.com" target="_blank" class="conn-card"><strong>Discord</strong><small>@boomzone</small></a>
          <a href="https://github.com" target="_blank" class="conn-card"><strong>GitHub</strong><small>boomzonex846-cyber</small></a>
        </div>
      </div>

      <div id="stats" class="tab-panel">
        <div class="section-title">ACTIVITY STATS</div>
        <div class="stats-grid">
          <div class="stat-box"><h3>15+</h3><p>Projects</p></div>
          <div class="stat-box"><h3>99%</h3><p>Uptime</p></div>
          <div class="stat-box"><h3>24/7</h3><p>Active</p></div>
        </div>
      </div>

      <div id="gallery" class="tab-panel">
        <div class="section-title">SHOWCASE</div>
        <img src="1324832.png" alt="Showcase" class="gallery-img" />
      </div>
    </div>
  </div>

  <button class="music-btn" id="music-btn">🔊 Music: ON</button>

  <script>
    const enterScreen = document.getElementById('enter-screen');
    const music = document.getElementById('bg-music');
    const musicBtn = document.getElementById('music-btn');

    enterScreen.addEventListener('click', () => {
      enterScreen.style.display = 'none';
      music.volume = 0.5;
      music.play().catch(() => {});
      typeWriter();
    });

    musicBtn.addEventListener('click', () => {
      if (music.paused) {
        music.play();
        musicBtn.textContent = '🔊 Music: ON';
      } else {
        music.pause();
        musicBtn.textContent = '🔇 Music: OFF';
      }
    });

    document.querySelectorAll('.tab').forEach(tab => {
      tab.addEventListener('click', () => {
        document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
        document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
        tab.classList.add('active');
        document.getElementById(tab.dataset.tab).classList.add('active');
      });
    });

    const text = "BE THE BEST YOU NEED THE BEST";
    let i = 0;
    function typeWriter() {
      if (i < text.length) {
        document.getElementById('typed-text').textContent += text.charAt(i);
        i++;
        setTimeout(typeWriter, 65);
      }
    }

    const glow = document.getElementById('cursor-glow');
    const card = document.getElementById('profile-card');
    document.addEventListener('mousemove', e => {
      glow.style.left = e.clientX + 'px';
      glow.style.top = e.clientY + 'px';
      card.style.transform = `rotateY(${(window.innerWidth/2 - e.pageX)/45}deg) rotateX(${(window.innerHeight/2 - e.pageY)/45}deg)`;
    });

    const canvas = document.getElementById('particles');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
    const dots = Array.from({length: 45}, () => ({
