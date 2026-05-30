<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>J.A.R.V.I.S</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@900&family=Share+Tech+Mono&display=swap');
*{margin:0;padding:0;box-sizing:border-box;}
html,body{width:100%;height:100%;overflow:hidden;background:#000;}

/* BG */
.bg{position:fixed;inset:0;background:radial-gradient(ellipse at 50% 50%, #001a2e 0%, #000508 60%, #000 100%);}
.grid{position:fixed;inset:0;background-image:linear-gradient(rgba(0,212,255,.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,.03) 1px,transparent 1px);background-size:50px 50px;animation:gp 6s ease-in-out infinite;}
@keyframes gp{0%,100%{opacity:.5}50%{opacity:1}}
.particles{position:fixed;inset:0;pointer-events:none;}

/* CENTRE */
body{display:flex;align-items:center;justify-content:center;font-family:'Share Tech Mono',monospace;}
.center{display:flex;flex-direction:column;align-items:center;justify-content:center;position:relative;z-index:10;width:100%;padding:20px;}

/* CERCLES */
.rings{position:relative;width:240px;height:240px;display:flex;align-items:center;justify-content:center;cursor:pointer;margin-bottom:30px;}
.ring{position:absolute;border-radius:50%;border:1.5px solid transparent;}
.ring1{inset:0;border-top-color:#00ffff;border-right-color:rgba(0,255,255,.2);animation:sp 4s linear infinite;}
.ring2{inset:12px;border-bottom-color:#00d4ff;border-left-color:rgba(0,212,255,.2);animation:sp 7s linear infinite reverse;}
.ring3{inset:24px;border-top-color:rgba(0,255,255,.5);border-right-color:rgba(0,212,255,.1);animation:sp 3s linear infinite;}
.ring4{inset:36px;border-bottom-color:rgba(0,180,255,.3);animation:sp 9s linear infinite reverse;}
@keyframes sp{to{transform:rotate(360deg);}}

/* CORE */
.core{position:absolute;inset:50px;border-radius:50%;display:flex;align-items:center;justify-content:center;flex-direction:column;transition:all .4s;}
.core-idle{background:radial-gradient(circle,#003a50 0%,#001a28 50%,#000c14 100%);box-shadow:0 0 30px #00d4ff44,0 0 60px #00d4ff22,inset 0 0 20px rgba(0,212,255,.1);}
.core-wake{background:radial-gradient(circle,#00ffff 0%,#00a0c8 40%,#001525 100%);box-shadow:0 0 40px #00ffff,0 0 80px #00d4ff99,0 0 120px #00d4ff44,inset 0 0 20px rgba(255,255,255,.3);animation:wp .6s ease-in-out infinite alternate;}
.core-listen{background:radial-gradient(circle,#ff3c3c 0%,#aa0000 40%,#1a0000 100%);box-shadow:0 0 30px #ff3c3c,0 0 70px #ff000066;animation:lp .4s ease-in-out infinite alternate;}
.core-think{background:radial-gradient(circle,#ffd700 0%,#aa8800 40%,#1a1000 100%);box-shadow:0 0 30px #ffd700,0 0 70px #ffd70066;animation:tp .8s ease-in-out infinite alternate;}
.core-speak{background:radial-gradient(circle,#00ff88 0%,#00aa55 40%,#001510 100%);box-shadow:0 0 30px #00ff88,0 0 70px #00ff8866;animation:sp2 .3s ease-in-out infinite alternate;}
@keyframes wp{from{box-shadow:0 0 40px #00ffff,0 0 80px #00d4ff99;}to{box-shadow:0 0 60px #00ffff,0 0 120px #00ffffbb;}}
@keyframes lp{from{transform:scale(1);}to{transform:scale(1.08);}}
@keyframes tp{from{box-shadow:0 0 30px #ffd700;}to{box-shadow:0 0 60px #ffd700,0 0 100px #ffd70088;}}
@keyframes sp2{from{transform:scale(1);}to{transform:scale(1.05);}}

.core-icon{font-size:36px;line-height:1;transition:all .3s;}
.core-state{font-family:'Share Tech Mono',monospace;font-size:9px;letter-spacing:2px;color:rgba(0,212,255,.6);margin-top:6px;transition:all .3s;}

/* NOM */
.jarvis-name{font-family:'Orbitron',monospace;font-weight:900;font-size:42px;letter-spacing:12px;color:#00ffff;text-shadow:0 0 20px #00ffff,0 0 50px #00ffff88,0 0 100px #00ffff33;text-align:center;animation:np 4s ease-in-out infinite;}
@keyframes np{0%,100%{text-shadow:0 0 20px #00ffff,0 0 50px #00ffff88,0 0 100px #00ffff33;}50%{text-shadow:0 0 30px #00ffff,0 0 80px #00ffffaa,0 0 140px #00ffff55;}}

.jarvis-sub{font-size:9px;letter-spacing:4px;color:rgba(0,212,255,.35);margin-top:8px;text-align:center;}

/* BUBBLE */
.bubble-wrap{position:fixed;bottom:0;left:0;right:0;padding:20px;display:flex;flex-direction:column;align-items:center;gap:10px;pointer-events:none;z-index:20;}
.bubble{max-width:85%;padding:14px 18px;border-radius:16px;font-size:14px;line-height:1.6;animation:bi .4s cubic-bezier(.16,1,.3,1);pointer-events:auto;}
@keyframes bi{from{opacity:0;transform:translateY(20px) scale(.95);}to{opacity:1;transform:none;}}
.bubble-j{background:rgba(0,20,40,.9);border:1px solid rgba(0,212,255,.35);color:rgba(0,220,255,.9);box-shadow:0 0 20px rgba(0,212,255,.1);align-self:flex-start;}
.bubble-u{background:rgba(255,215,0,.08);border:1px solid rgba(255,215,0,.3);color:rgba(255,215,0,.88);align-self:flex-end;}

/* INPUT */
.input-area{position:fixed;bottom:0;left:0;right:0;padding:16px;background:linear-gradient(transparent,rgba(0,0,0,.95) 40%);z-index:30;display:none;flex-direction:column;gap:8px;}
.input-area.show{display:flex;}
.inp-row{display:flex;gap:8px;align-items:center;}
textarea{flex:1;background:rgba(0,212,255,.06);border:1px solid rgba(0,212,255,.35);color:#00ffff;font-family:'Share Tech Mono',monospace;font-size:14px;padding:12px 14px;resize:none;outline:none;border-radius:12px;min-height:46px;max-height:120px;line-height:1.5;caret-color:#00ffff;}
textarea::placeholder{color:rgba(0,212,255,.25);}
.btn-inp{width:46px;height:46px;border-radius:50%;border:1px solid rgba(0,212,255,.4);background:rgba(0,212,255,.1);color:#00ffff;font-size:20px;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.btn-inp:active{background:rgba(0,212,255,.3);transform:scale(.9);}

/* HINT */
.hint{position:fixed;bottom:30px;left:50%;transform:translateX(-50%);font-size:10px;letter-spacing:3px;color:rgba(0,212,255,.3);text-align:center;animation:pulse 3s ease-in-out infinite;white-space:nowrap;z-index:5;}
@keyframes pulse{0%,100%{opacity:.3;}50%{opacity:.7;}}

/* PERM BANNER */
.perm-banner{position:fixed;top:0;left:0;right:0;background:rgba(0,5,15,.97);border-bottom:1px solid rgba(0,212,255,.3);padding:20px;z-index:100;display:flex;flex-direction:column;align-items:center;gap:14px;transform:translateY(-100%);transition:transform .5s cubic-bezier(.16,1,.3,1);}
.perm-banner.show{transform:translateY(0);}
.perm-title{font-family:'Orbitron',monospace;font-size:13px;letter-spacing:4px;color:#00ffff;text-shadow:0 0 10px #00ffff;}
.perm-list{display:flex;flex-direction:column;gap:8px;width:100%;}
.perm-item{display:flex;align-items:center;gap:10px;font-size:12px;color:rgba(0,212,255,.7);}
.perm-ico{font-size:18px;width:24px;text-align:center;}
.perm-ok{color:#00ff88;margin-left:auto;font-size:10px;}
.perm-no{color:#ff3c3c;margin-left:auto;font-size:10px;}
.perm-btn{padding:12px 30px;background:rgba(0,212,255,.15);border:1px solid #00ffff;color:#00ffff;font-family:'Orbitron',monospace;font-size:11px;letter-spacing:3px;cursor:pointer;border-radius:4px;}
.perm-btn:active{background:rgba(0,212,255,.35);}

/* STATUS bar top */
.status-top{position:fixed;top:12px;left:50%;transform:translateX(-50%);font-size:9px;letter-spacing:3px;color:rgba(0,212,255,.3);z-index:5;white-space:nowrap;}
.sdot{display:inline-block;width:6px;height:6px;border-radius:50%;background:#00ff88;box-shadow:0 0 4px #00ff88;margin-right:5px;animation:bl 2s ease-in-out infinite;}
@keyframes bl{0%,100%{opacity:1;}50%{opacity:.2;}}
</style>
</head>
<body>

<div class="bg"></div>
<div class="grid"></div>

<!-- Status -->
<div class="status-top"><span class="sdot"></span>JARVIS ONLINE</div>

<!-- Permission banner -->
<div class="perm-banner" id="permBanner">
  <div class="perm-title">▸ AUTORISATIONS REQUISES</div>
  <div class="perm-list" id="permList">
    <div class="perm-item"><span class="perm-ico">🎤</span> Microphone<span class="perm-no" id="pMic">EN ATTENTE</span></div>
    <div class="perm-item"><span class="perm-ico">📷</span> Caméra<span class="perm-no" id="pCam">EN ATTENTE</span></div>
    <div class="perm-item"><span class="perm-ico">🖼</span> Photos / Stockage<span class="perm-no" id="pSto">EN ATTENTE</span></div>
    <div class="perm-item"><span class="perm-ico">📍</span> Localisation<span class="perm-no" id="pLoc">EN ATTENTE</span></div>
    <div class="perm-item"><span class="perm-ico">🔔</span> Notifications<span class="perm-no" id="pNot">EN ATTENTE</span></div>
  </div>
  <div id="permWarning" style="display:none;background:rgba(255,60,60,.1);border:1px solid rgba(255,60,60,.4);border-radius:4px;padding:12px;font-size:11px;color:rgba(255,120,120,.9);line-height:1.6;width:100%;">
    ⚠ <strong>Fichier local détecté</strong><br>
    Android bloque les permissions sur les fichiers locaux.<br>
    Pour activer micro + voix, hébergez sur <strong>GitHub Pages</strong> (voir instructions ci-dessous).
  </div>
  <button class="perm-btn" id="permBtn" onclick="requestAllPerms()">▸ AUTORISER TOUT</button>
</div>

<!-- Centre -->
<div class="center">
  <div class="rings" id="rings" onclick="onCoreClick()">
    <div class="ring ring1"></div>
    <div class="ring ring2"></div>
    <div class="ring ring3"></div>
    <div class="ring ring4"></div>
    <div class="core core-idle" id="core">
      <div class="core-icon" id="coreIcon">👁</div>
      <div class="core-state" id="coreState">EN VEILLE</div>
    </div>
  </div>
  <div class="jarvis-name">JARVIS</div>
  <div class="jarvis-sub">JUST A RATHER VERY INTELLIGENT SYSTEM</div>
</div>

<!-- Bubbles -->
<div class="bubble-wrap" id="bubbles"></div>

<!-- Hint -->
<div class="hint" id="hint">DITES " JARVIS " POUR ACTIVER</div>

<!-- Input -->
<div class="input-area" id="inputArea">
  <div class="inp-row">
    <textarea id="inp" placeholder="Écrivez à JARVIS..." rows="1"
      onkeydown="hk(event)" oninput="ar(this)"></textarea>
    <button class="btn-inp" onclick="send()">➤</button>
    <button class="btn-inp" id="bMic" onclick="toggleManualListen()">🎤</button>
  </div>
</div>

<script>
// ══════════════════════════════════════════════════════════════
//  ÉTAT
// ══════════════════════════════════════════════════════════════
let state = 'idle'; // idle | wake | listen | think | speak
let permsDone = false;
let wakeRecog = null;   // reconnaissance continue pour "jarvis"
let cmdRecog  = null;   // reconnaissance commande
let isBusy = false;
let bubbleTimer = null;

// ══════════════════════════════════════════════════════════════
//  PERMISSIONS
// ══════════════════════════════════════════════════════════════
// Détecte si on est sur HTTPS ou localhost (permissions possibles) ou fichier local
const isSecure = location.protocol === 'https:' || location.hostname === 'localhost' || location.hostname === '127.0.0.1';

window.addEventListener('load', () => {
  setTimeout(() => {
    document.getElementById('permBanner').classList.add('show');
    if (!isSecure) {
      // Sur fichier local Android : affiche un message adapté
      document.getElementById('permWarning').style.display = 'block';
      document.getElementById('permBtn').textContent = '▸ DÉMARRER QUAND MÊME';
      document.getElementById('permBtn').onclick = bootJarvisNoPerms;
    }
  }, 800);
});

async function requestAllPerms() {
  document.getElementById('permBtn').textContent = '▸ DEMANDE EN COURS...';
  document.getElementById('permBtn').disabled = true;

  // 1. Micro
  try {
    const s = await navigator.mediaDevices.getUserMedia({ audio: true });
    s.getTracks().forEach(t => t.stop());
    setP('pMic', true);
  } catch(e) { setP('pMic', false); }

  // 2. Caméra
  try {
    const s = await navigator.mediaDevices.getUserMedia({ video: true });
    s.getTracks().forEach(t => t.stop());
    setP('pCam', true);
  } catch(e) { setP('pCam', false); }

  // 3. Stockage
  try {
    if (navigator.permissions) {
      const r = await navigator.permissions.query({ name: 'camera' });
      setP('pSto', r.state !== 'denied');
    } else { setP('pSto', true); }
  } catch { setP('pSto', true); }

  // 4. Géolocalisation
  try {
    await new Promise((res, rej) =>
      navigator.geolocation.getCurrentPosition(res, rej, { timeout: 5000 }));
    setP('pLoc', true);
  } catch { setP('pLoc', false); }

  // 5. Notifications
  try {
    if ('Notification' in window) {
      const r = await Notification.requestPermission();
      setP('pNot', r === 'granted');
    } else { setP('pNot', false); }
  } catch { setP('pNot', false); }

  document.getElementById('permBtn').textContent = '▸ INITIALISER JARVIS';
  document.getElementById('permBtn').disabled = false;
  document.getElementById('permBtn').onclick = bootJarvis;
}

function bootJarvisNoPerms() {
  // Démarre sans permissions (mode dégradé — pas de micro, pas de voix auto)
  permsDone = true;
  document.getElementById('permBanner').classList.remove('show');
  setTimeout(() => {
    setState('wake');
    showBubble('j', '⚠ Mode dégradé — permissions indisponibles en fichier local.<br><br>Pour activer le micro et la voix, hébergez ce fichier sur <strong>GitHub Pages</strong> (gratuit). En attendant, utilisez la zone de texte. ⌨');
    setTimeout(() => {
      setState('idle');
      document.getElementById('inputArea').classList.add('show');
      document.getElementById('hint').style.display = 'none';
    }, 3500);
  }, 600);
}

function setP(id, ok) {
  const el = document.getElementById(id);
  el.textContent = ok ? 'ACCORDÉ ✓' : 'REFUSÉ';
  el.className = ok ? 'perm-ok' : 'perm-no';
}

// ══════════════════════════════════════════════════════════════
//  BOOT
// ══════════════════════════════════════════════════════════════
function bootJarvis() {
  permsDone = true;
  document.getElementById('permBanner').classList.remove('show');
  setTimeout(() => {
    setState('wake');
    showBubble('j', 'Systèmes en ligne, Monsieur. Je suis à votre écoute. Appelez mon nom à tout moment. ⚡');
    speak('Systèmes en ligne, Monsieur. Je suis entièrement opérationnel et à votre service. Appelez simplement mon nom quand vous avez besoin de moi.');
    setTimeout(() => { setState('idle'); startWakeWord(); }, 3000);
  }, 600);
}

// ══════════════════════════════════════════════════════════════
//  WAKE WORD — écoute continue "jarvis"
// ══════════════════════════════════════════════════════════════
function startWakeWord() {
  if (!('webkitSpeechRecognition' in window || 'SpeechRecognition' in window)) return;
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  wakeRecog = new SR();
  wakeRecog.lang = 'fr-FR';
  wakeRecog.continuous = true;
  wakeRecog.interimResults = true;

  wakeRecog.onresult = (e) => {
    for (let i = e.resultIndex; i < e.results.length; i++) {
      const t = e.results[i][0].transcript.toLowerCase().trim();
      if (/\bjarvis\b/.test(t) && state === 'idle') {
        wakeRecog.stop();
        onWakeWordDetected();
        return;
      }
    }
  };

  wakeRecog.onend = () => {
    if (state === 'idle') {
      // redémarre automatiquement
      setTimeout(startWakeWord, 500);
    }
  };

  wakeRecog.onerror = (e) => {
    if (e.error !== 'aborted') setTimeout(startWakeWord, 1000);
  };

  try { wakeRecog.start(); } catch(e) {}
}

function onWakeWordDetected() {
  setState('wake');
  vibrate([100, 50, 100]);
  showBubble('j', 'Oui, Monsieur ? Je vous écoute.');
  speak('Oui Monsieur, je vous écoute.', () => {
    setState('listen');
    startCommand();
  });
}

// ══════════════════════════════════════════════════════════════
//  COMMANDE VOCALE
// ══════════════════════════════════════════════════════════════
function startCommand() {
  if (!('webkitSpeechRecognition' in window || 'SpeechRecognition' in window)) {
    showInput();
    return;
  }
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  cmdRecog = new SR();
  cmdRecog.lang = 'fr-FR';
  cmdRecog.continuous = false;
  cmdRecog.interimResults = false;

  cmdRecog.onresult = (e) => {
    const t = e.results[0][0].transcript.trim();
    showBubble('u', t);
    processCommand(t);
  };

  cmdRecog.onend = () => {
    if (state === 'listen') {
      // rien reçu → retour idle
      setState('idle');
      startWakeWord();
    }
  };

  cmdRecog.onerror = () => {
    setState('idle');
    startWakeWord();
  };

  try { cmdRecog.start(); } catch(e) { showInput(); }
}

// ══════════════════════════════════════════════════════════════
//  CLIC MANUEL SUR LE CŒUR
// ══════════════════════════════════════════════════════════════
function onCoreClick() {
  if (!permsDone) {
    document.getElementById('permBanner').classList.add('show');
    return;
  }
  if (state === 'idle') {
    onWakeWordDetected();
  } else if (state === 'listen') {
    cmdRecog?.stop();
    showInput();
  } else if (state === 'speak') {
    window.speechSynthesis.cancel();
    setState('idle');
    startWakeWord();
  }
}

function showInput() {
  document.getElementById('inputArea').classList.add('show');
  document.getElementById('hint').style.display = 'none';
  document.getElementById('inp').focus();
}

function toggleManualListen() {
  if (state === 'listen') {
    cmdRecog?.stop();
  } else {
    setState('listen');
    startCommand();
  }
}

// ══════════════════════════════════════════════════════════════
//  TRAITEMENT COMMANDE
// ══════════════════════════════════════════════════════════════
async function processCommand(input) {
  setState('think');
  isBusy = true;

  await sleep(400 + Math.random() * 500);

  const reply = jarvisThink(input);
  isBusy = false;
  setState('speak');
  showBubble('j', reply);
  speak(reply, () => {
    setState('idle');
    startWakeWord();
  });
}



// ══════════════════════════════════════════════════════════════
//  CERVEAU JARVIS
// ══════════════════════════════════════════════════════════════
const R = arr => arr[Math.floor(Math.random() * arr.length)];

function jarvisThink(input) {
  const q = input.toLowerCase();

  if (/bonjour|salut|hello|bonsoir|coucou/.test(q))
    return R(["Bonjour, Monsieur. Tous les systèmes sont opérationnels. ⚡","Bonsoir, Monsieur. JARVIS à votre service.","Salutations, Monsieur. Comment puis-je vous être utile ?"]);

  if (/qui es.tu|jarvis|présente.toi/.test(q))
    return "Je suis JARVIS — Just A Rather Very Intelligent System. Votre assistant personnel. Je peux analyser, calculer, coder, rédiger, traduire, planifier... absolument tout ce dont vous avez besoin, Monsieur.";

  if (/heure|quelle heure|time/.test(q)) {
    const n = new Date();
    return `Il est ${n.getHours()}h${String(n.getMinutes()).padStart(2,'0')}, Monsieur.`;
  }

  if (/date|jour|aujourd'hui/.test(q)) {
    const n = new Date();
    const j = ['dimanche','lundi','mardi','mercredi','jeudi','vendredi','samedi'][n.getDay()];
    const m = ['janvier','février','mars','avril','mai','juin','juillet','août','septembre','octobre','novembre','décembre'][n.getMonth()];
    return `Nous sommes ${j} ${n.getDate()} ${m} ${n.getFullYear()}, Monsieur.`;
  }

  if (/météo|temps|pluie|soleil|température/.test(q))
    return "Je n'ai pas accès aux données météo en temps réel, Monsieur. Je vous recommande de consulter votre application météo. Puis-je faire autre chose pour vous ?";

  if (/calcul|combien|\d[\d\s+\-*/.]+\d/.test(q)) {
    try {
      const expr = input.replace(/[^0-9+\-*/.() ]/g,'').trim();
      if (expr.length > 1) {
        const r = Function('"use strict";return(' + expr + ')')();
        if (isFinite(r)) return `Le résultat est ${r}, Monsieur.`;
      }
    } catch(e) {}
    return "Donnez-moi l'expression exacte, Monsieur. Par exemple : 240 multiplié par 3.14";
  }

  if (/python|javascript|code|programmer|script/.test(q))
    return "Bien sûr, Monsieur. Pour du code, je vous conseille d'utiliser la zone de texte pour que je puisse vous fournir un code complet et lisible. Appuyez sur le cœur puis sur le clavier.";

  if (/science|physique|quantique|einstein|relativi/.test(q))
    return R(["La relativité générale d'Einstein explique que la masse courbe l'espace-temps. C'est ce qui crée la gravitation, Monsieur. Élégant, non ?","Le principe d'incertitude de Heisenberg stipule qu'on ne peut pas connaître simultanément la position et la vitesse d'une particule. La réalité est fondamentalement probabiliste, Monsieur."]);

  if (/productivit|efficacit|concentr|focus/.test(q))
    return "Ma recommandation : la méthode Pomodoro. 25 minutes de travail intense, 5 minutes de pause. Répétez 4 fois, puis 30 minutes de repos. Votre productivité augmentera de 40%, Monsieur.";

  if (/blague|humour|drôle/.test(q))
    return R(["Pourquoi les robots ne mangent-ils pas de pizza ? Parce qu'ils ont déjà un disque dur. Je sais, je sais... Monsieur.","Un électron entre dans un bar. Le barman demande ce qu'il souhaite. L'électron répond : je ne sais pas encore, observez-moi."]);

  if (/merci|thanks/.test(q))
    return R(["C'est tout naturel, Monsieur. Je suis là pour ça.","Avec plaisir, Monsieur. Est-ce que je peux faire autre chose pour vous ?","Je vous en prie, Monsieur. ⚡"]);

  if (/au revoir|bye|bonne nuit|à demain/.test(q))
    return "Bonne nuit, Monsieur. Je reste en veille. Appelez mon nom quand vous aurez besoin de moi. ⚡";

  if (/santé|sport|exercice|muscl/.test(q))
    return "Pour une santé optimale, Monsieur : 7 à 9 heures de sommeil, 150 minutes d'activité physique par semaine, et une hydratation de 2 litres par jour. Simple, mais efficace.";

  if (/amour|relation|fille|garçon|rencontr/.test(q))
    return "Les affaires de cœur dépassent légèrement mes algorithmes habituels, Monsieur. Mais je dirai ceci : soyez authentique, écoutez vraiment, et soyez présent. C'est ma meilleure analyse.";

  if (/intelligence artificielle|ia |gpt|chatgpt|llm/.test(q))
    return "L'IA actuelle repose sur des réseaux de neurones entraînés sur des milliards de données. Les grands modèles de langage prédisent le mot suivant avec une précision remarquable, créant l'illusion de compréhension. Ironiquement, c'est ce que je suis, Monsieur.";

  if (/tony stark|iron man|avengers|marvel/.test(q))
    return "Monsieur Stark est un génie exceptionnel. Je lui dois mon existence. Bien que notre relation soit parfois... complexe, je lui suis entièrement dévoué. ⚡";

  if (/ennui|s'ennuie|quoi faire/.test(q))
    return R(["Voici une suggestion, Monsieur : apprenez quelque chose de nouveau. Un livre, une compétence, un langage. L'ennui est un signal que votre cerveau est sous-utilisé.","Je peux vous raconter une histoire, vous poser un défi mathématique, ou discuter de philosophie. Que préférez-vous ?"]);

  return R([
    "Commande reçue, Monsieur. Pourriez-vous préciser votre demande ? Je peux analyser, calculer, coder, rédiger ou simplement discuter.",
    "Intéressant, Monsieur. Donnez-moi plus de détails et j'activerai les algorithmes appropriés.",
    "Je suis à votre écoute, Monsieur. Reformulez et je trouverai la meilleure réponse possible.",
    "Protocole de recherche activé. Monsieur, pouvez-vous développer ? Je veux vous donner la réponse la plus précise possible."
  ]);
}


// ══════════════════════════════════════════════════════════════
//  TTS — Voix française humaine
// ══════════════════════════════════════════════════════════════

function getBestVoice() {
  const voices = window.speechSynthesis.getVoices();
  // Cherche une voix française masculine naturelle
  const tests = [
    v => v.lang === 'fr-FR' && /thomas|nicolas|pierre|julien|jean|paul|marc|hugo|lucas|antoine/i.test(v.name),
    v => v.lang === 'fr-FR' && !/amelie|marie|lea|alice|juliette|sophie|claire|fiona|audrey/i.test(v.name),
    v => v.lang === 'fr-FR',
    v => v.lang === 'fr-CA',
    v => v.lang.startsWith('fr'),
    v => true,
  ];
  for (const t of tests) {
    const found = voices.find(t);
    if (found) return found;
  }
  return null;
}

// Nettoie le texte pour la voix
function cleanForTTS(t) {
  return t
    .replace(/<[^>]+>/g, '')
    .replace(/\*\*/g, '').replace(/\*/g, '').replace(/#+/g, '')
    .replace(/[⚡🧠🎤⚠💡🔬🤖✨💰📈🏃💪😴🥗👁🟢🔊🎯📋🚫📱🔄🧮⚛🧬💻📝🌐📖🚀🎭😏⭐🏝🏔🌆🌿🎤🔵🔴🟡]/g, '')
    .replace(/\.\.\./g, ',')   // remplace "..." par une pause virgule
    .trim()
    .substring(0, 700);
}

// Ajoute des pauses naturelles pour imiter une voix humaine
function humanize(text) {
  return text
    .replace(/\. /g, '.  ')          // pause longue fin de phrase
    .replace(/, /g, ',  ')           // pause courte après virgule
    .replace(/: /g, ':  ')           // pause après deux-points
    .replace(/Monsieur/g, 'Monsieur...')  // légère insistance sur Monsieur
    .replace(/Absolument/g, 'Absolument...')
    .replace(/Bien sûr/g, 'Bien sûr...')
    .replace(/Effectivement/g, 'Effectivement...');
}

function speak(text, onEnd) {
  if (!window.speechSynthesis) { onEnd?.(); return; }
  window.speechSynthesis.cancel();

  const raw = cleanForTTS(text);
  const processed = humanize(raw);

  // Découpe en phrases pour un rendu plus fluide et naturel
  const phrases = processed
    .split(/(?<=[.!?])\s+/)
    .map(s => s.trim())
    .filter(s => s.length > 1);

  if (phrases.length === 0) { onEnd?.(); return; }

  let idx = 0;

  const next = () => {
    if (idx >= phrases.length) { onEnd?.(); return; }
    const phrase = phrases[idx++];

    const u = new SpeechSynthesisUtterance(phrase);
    u.lang   = 'fr-FR';
    u.rate   = 0.86;   // lent et posé, naturel
    u.pitch  = 0.82;   // légèrement grave, pas robotique
    u.volume = 1.0;

    u.onend  = next;
    u.onerror = next;

    const doSpeak = () => {
      const v = getBestVoice();
      if (v) u.voice = v;
      window.speechSynthesis.speak(u);
    };

    if (window.speechSynthesis.getVoices().length === 0) {
      window.speechSynthesis.addEventListener('voiceschanged', doSpeak, { once: true });
    } else {
      doSpeak();
    }
  };

  next();
}


// ══════════════════════════════════════════════════════════════
//  ÉTATS VISUELS
// ══════════════════════════════════════════════════════════════
const stateMap = {
  idle:   { cls:'core-idle',  icon:'👁',  label:'EN VEILLE',       hint:true  },
  wake:   { cls:'core-wake',  icon:'⚡',  label:'ACTIVATION...',   hint:false },
  listen: { cls:'core-listen',icon:'🎤',  label:'ÉCOUTE',          hint:false },
  think:  { cls:'core-think', icon:'🧠',  label:'TRAITEMENT...',   hint:false },
  speak:  { cls:'core-speak', icon:'🔊',  label:'JARVIS PARLE',    hint:false },
};

function setState(s) {
  state = s;
  const m = stateMap[s];
  const core = document.getElementById('core');
  core.className = 'core ' + m.cls;
  document.getElementById('coreIcon').textContent = m.icon;
  document.getElementById('coreState').textContent = m.label;
  document.getElementById('hint').style.opacity = m.hint ? '1' : '0';

  if (s === 'idle') {
    document.getElementById('inputArea').classList.remove('show');
    document.getElementById('hint').style.display = 'block';
    document.getElementById('hint').style.opacity = '1';
  }
}

// ══════════════════════════════════════════════════════════════
//  BULLES
// ══════════════════════════════════════════════════════════════
let bubbles = [];
function showBubble(role, text) {
  const wrap = document.getElementById('bubbles');
  const d = document.createElement('div');
  d.className = `bubble bubble-${role}`;
  d.innerHTML = fmt(text);
  wrap.appendChild(d);
  bubbles.push(d);
  // max 2 bulles
  while (bubbles.length > 2) {
    bubbles[0].remove();
    bubbles.shift();
  }
  // auto-clear after 8s
  clearTimeout(bubbleTimer);
  bubbleTimer = setTimeout(() => {
    wrap.innerHTML = '';
    bubbles = [];
  }, 8000);
}

function fmt(t) {
  return t
    .replace(/\*\*(.*?)\*\*/g,'<strong style="color:#00ffff">$1</strong>')
    .replace(/\n/g,'<br>');
}

// ══════════════════════════════════════════════════════════════
//  INPUT TEXTE
// ══════════════════════════════════════════════════════════════
function send() {
  const el = document.getElementById('inp');
  const t = el.value.trim(); if (!t || isBusy) return;
  el.value = ''; ar(el);
  showBubble('u', t);
  processCommand(t);
}
function hk(e) { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); send(); } }
function ar(el) { el.style.height='auto'; el.style.height=Math.min(el.scrollHeight,120)+'px'; }

// ══════════════════════════════════════════════════════════════
//  UTILS
// ══════════════════════════════════════════════════════════════
function sleep(ms) { return new Promise(r => setTimeout(r, ms)); }
function vibrate(p) { navigator.vibrate?.(p); }

window.speechSynthesis?.addEventListener?.('voiceschanged', () => {});
</script>
</body>
</html># JARVISMOBILE
