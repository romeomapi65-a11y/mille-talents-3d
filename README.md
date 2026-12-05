# mille-talents-3d
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Your Talent Is Mine - Prototype 3D</title>
    <style>
        * { box-sizing: border-box; user-select: none; -webkit-user-select: none; margin: 0; padding: 0; }
        body, html { width: 100%; height: 100%; overflow: hidden; background: #1a261d; font-family: sans-serif; color: white; }
        #game-canvas { width: 100%; height: 100%; display: block; }
        
        /* Avertissement mode portrait */
        #portrait-warning {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(10, 15, 12, 0.95); z-index: 9999; flex-direction: column;
            justify-content: center; align-items: center; text-align: center; padding: 20px;
        }
        @media screen and (orientation: portrait) {
            #portrait-warning { display: flex; }
        }

        /* HUD Haut */
        #hud-top {
            position: fixed; top: 10px; left: 15px; right: 15px; display: flex;
            justify-content: space-between; pointer-events: none; z-index: 10;
        }
        .panel { background: rgba(0, 0, 0, 0.6); border: 1px solid rgba(255,255,255,0.2); border-radius: 8px; padding: 8px 12px; }
        .bar-bg { width: 150px; height: 10px; background: #333; border-radius: 5px; overflow: hidden; margin-top: 4px; }
        #hp-bar { width: 100%; height: 100%; background: #2ecc71; transition: width 0.2s; }
        #fusion-bar { width: 0%; height: 100%; background: #f1c40f; }

        /* Journal et Cible */
        #log-box {
            position: fixed; top: 75px; left: 15px; max-width: 320px;
            background: rgba(0, 0, 0, 0.65); padding: 8px 12px; border-radius: 8px;
            font-size: 13px; color: #ffd700; pointer-events: none; z-index: 10;
        }
        #target-panel {
            position: fixed; top: 10px; left: 50%; transform: translateX(-50%);
            background: rgba(20, 20, 30, 0.8); border: 1px solid #3498db;
            padding: 8px 16px; border-radius: 8px; text-align: center; display: none; z-index: 10;
        }

        /* Zones Tactiles */
        #joystick-zone { position: fixed; bottom: 0; left: 0; width: 45%; height: 70%; z-index: 5; }
        #camera-zone { position: fixed; top: 0; right: 0; width: 55%; height: 100%; z-index: 4; }
        #joystick-base {
            position: fixed; width: 100px; height: 100px; border-radius: 50%;
            background: rgba(255, 255, 255, 0.15); border: 2px solid rgba(255, 255, 255, 0.4);
            display: none; pointer-events: none; transform: translate(-50%, -50%); z-index: 6;
        }
        #joystick-stick {
            position: absolute; top: 50%; left: 50%; width: 40px; height: 40px; border-radius: 50%;
            background: rgba(255, 255, 255, 0.7); transform: translate(-50%, -50%);
        }

        /* Boutons d'Action à droite */
        #action-buttons {
            position: fixed; bottom: 15px; right: 15px; display: grid;
            grid-template-columns: repeat(4, 62px); gap: 8px; z-index: 20;
        }
        .btn {
            height: 55px; border-radius: 12px; border: 2px solid rgba(255,255,255,0.4);
            background: rgba(30, 35, 45, 0.85); color: white; font-weight: bold; font-size: 11px;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
            cursor: pointer; touch-action: manipulation;
        }
        .btn:active { transform: scale(0.92); background: rgba(80, 90, 110, 0.9); }
        .btn-atk { background: rgba(192, 57, 43, 0.85); grid-column: span 2; font-size: 14px; }
        .btn-copy { background: rgba(142, 68, 173, 0.85); }
        .btn-auto.active { background: #27ae60; border-color: #fff; }
        .btn:disabled { opacity: 0.35; pointer-events: none; }
    </style>
    <script src="https://cloudflare.com"></script>
</head>
<body>

<div id="portrait-warning">
    <h2>📱 Tournez votre téléphone</h2>
    <p style="margin-top:10px; color:#ccc;">Ce jeu fonctionne uniquement en mode paysage.</p>
</div>

<div id="hud-top">
    <div class="panel">
        <div><strong>Ye Tian</strong> (PV: <span id="hp-text">100</span>/100)</div>
        <div class="bar-bg"><div id="hp-bar"></div></div>
        <div style="font-size:11px; margin-top:4px; color:#aaa;">Recharge Copie: <span id="cd-text">Prêt</span></div>
    </div>
    <div class="panel" style="text-align:right;">
        <div>Talent Actif: <strong id="active-talent" style="color:#3498db;">Aucun</strong></div>
        <div style="font-size:11px; color:#f1c40f;" id="fusion-text">Fusion: Inactive</div>
        <div class="bar-bg" style="margin-left:auto;"><div id="fusion-bar"></div></div>
    </div>
</div>

<div id="target-panel">
    <div id="target-name" style="font-weight:bold; font-size:14px;">Cible</div>
    <div id="target-info" style="font-size:12px; color:#ccc;">Approchez pour analyser</div>
</div>

<div id="log-box">Bienvenue dans la forêt de Linhai. Approchez un personnage ou une bête.</div>

<div id="joystick-zone"></div>
<div id="camera-zone"></div>
<div id="joystick-base"><div id="joystick-stick"></div></div>

<div id="action-buttons">
    <button class="btn" id="btn-analyze">🔍<br>Analyser</button>
    <button class="btn btn-copy" id="btn-copy">✨<br>Copier</button>
    <button class="btn" id="btn-fuse">⚡<br>Fusion</button>
    <button class="btn" id="btn-switch">🔄<br>Talent</button>
    <button class="btn" id="btn-dodge">💨<br>Esquive</button>
    <button class="btn" id="btn-auto">🤖<br>Auto</button>
    <button class="btn btn-atk" id="btn-attack">⚔️ ATTAQUER</button>
</div>

<canvas id="game-canvas"></canvas>

<script>
// --- INITIALISATION SCÈNE 3D (STYLE ANIME / CEL-SHADING LÉGER) ---
const canvas = document.getElementById('game-canvas');
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb);
scene.fog = new THREE.FogExp2(0x87ceeb, 0.015);

const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 200);
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

// Lumières
const hemiLight = new THREE.HemisphereLight(0xffffff, 0x2d5a27, 0.8);
scene.add(hemiLight);
const dirLight = new THREE.DirectionalLight(0xfff5e4, 0.9);
dirLight.position.set(20, 40, 20);
scene.add(dirLight);

// Sol de la forêt
const groundGeo = new THREE.PlaneGeometry(160, 160);
const groundMat = new THREE.MeshToonMaterial({ color: 0x3b7a3e });
const ground = new THREE.Mesh(groundGeo, groundMat);
ground.rotation.x = -Math.PI / 2;
scene.add(ground);

// Arbres stylisés
function createTree(x, z) {
    const group = new THREE.Group();
    const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.4, 0.6, 3, 6), new THREE.MeshToonMaterial({ color: 0x5c4033 }));
    trunk.position.y = 1.5;
    const leaves = new THREE.Mesh(new THREE.ConeGeometry(2.2, 5, 7), new THREE.MeshToonMaterial({ color: 0x1e5631 }));
    leaves.position.y = 4.5;
    group.add(trunk, leaves);
    group.position.set(x, 0, z);
    scene.add(group);
}
for (let i = 0; i < 45; i++) {
    const x = (Math.random() - 0.5) * 130;
    const z = (Math.random() - 0.5) * 130;
    if (Math.hypot(x, z) > 8) createTree(x, z);
}

// --- JOUEUR (YE TIAN) ---
const player = {
    mesh: new THREE.Group(),
    hp: 100, maxHp: 100,
    speed: 7,
    talents: [],
    activeTalentIndex: -1,
    isFusing: false,
    fusionTimer: 0,
    copyCooldown: 0,
    comboStep: 0,
    comboTimer: 0,
    autoMode: false,
    dodgeTimer: 0
};

const bodyMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.4, 0.4, 1.4, 8), new THREE.MeshToonMaterial({ color: 0x2980b9 }));
bodyMesh.position.y = 0.7;
const headMesh = new THREE.Mesh(new THREE.SphereGeometry(0.38, 12, 12), new THREE.MeshToonMaterial({ color: 0xfad7a0 }));
headMesh.position.y = 1.65;
const swordMesh = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.1, 1.4), new THREE.MeshToonMaterial({ color: 0xecf0f1 }));
swordMesh.position.set(0.5, 1.0, 0.6);
player.mesh.add(bodyMesh, headMesh, swordMesh);
scene.add(player.mesh);

// --- ENTITÉS DU PROTOTYPE ---
const entities = [];

function spawnEntity(config) {
    const group = new THREE.Group();
    const isBeast = config.type === 'beast';
    const geo = isBeast ? new THREE.BoxGeometry(config.scale || 1.2, config.scale || 1.0, (config.scale || 1.2) * 1.4) : new THREE.CylinderGeometry(0.4, 0.4, 1.6, 8);
    const mat = new THREE.MeshToonMaterial({ color: config.color });
    const mesh = new THREE.Mesh(geo, mat);
    mesh.position.y = isBeast ? (config.scale || 1.0) / 2 : 0.8;
    group.add(mesh);

    if (!isBeast) {
        const head = new THREE.Mesh(new THREE.SphereGeometry(0.38, 10, 10), new THREE.MeshToonMaterial({ color: 0xfad7a0 }));
        head.position.y = 1.8;
        group.add(head);
    }

    group.position.set(config.x, 0, config.z);
    scene.add(group);

    entities.push({
        ...config,
        mesh: group,
        bodyMat: mat,
        maxHp: config.hp || 100,
        dead: false,
        analyzed: false,
        copied: false,
        attackTimer: Math.random() * 2,
        telegraphing: false
    });
}

// Personnages humains
spawnEntity({ id: 'chendong', name: 'Chen Dong', type: 'npc', x: -5, z: -6, color: 0x27ae60, talent: 'Cultivation Moyen', awakened: true });
spawnEntity({ id: 'yeyu', name: 'Ye Yu', type: 'npc', x: 5, z: -5, color: 0x85c1e9, talent: 'Glace (Non éveillé)', awakened: false });
spawnEntity({ id: 'liyunxing', name: 'Li Yunxing', type: 'npc', x: -8, z: 7, color: 0xe67e22, talent: 'Maîtrise du Couteau', awakened: true });

// Bêtes
spawnEntity({ id: 'martre', name: "Martre de la Lune d'Argent", type: 'beast', x: 10, z: 8, color: 0xbdc3c7, hp: 90, dmg: 12, scale: 1.0, talent: 'Vitesse x2', awakened: true });
spawnEntity({ id: 'serpent', name: 'Serpent Tacheté', type: 'beast', x: 14, z: -10, color: 0x8e44ad, hp: 110, dmg: 15, scale: 1.1, talent: 'Venin Mineur', awakened: true });
spawnEntity({ id: 'loup1', name: 'Loup Gris (Meute)', type: 'beast', x: -14, z: -12, color: 0x566573, hp: 70, dmg: 10, scale: 1.1, talent: null });
spawnEntity({ id: 'loup2', name: 'Loup Gris (Meute)', type: 'beast', x: -16, z: -10, color: 0x566573, hp: 70, dmg: 10, scale: 1.1, talent: null });
// --- CONTRÔLES TACTILES & CAMÉRA ---
let camYaw = 0, camPitch = 0.4;
let moveInput = { x: 0, y: 0 };
// Joystick gauche
const joyZone = document.getElementById('joystick-zone');
const joyBase = document.getElementById('joystick-base');
const joyStick = document.getElementById('joystick-stick');
let joyTouchId = null, joyStart = { x: 0, y: 0 };
joyZone.addEventListener('touchstart', e => {
e.preventDefault();
const t = e.changedTouches[0];
joyTouchId = t.identifier;
joyStart = { x: t.clientX, y: t.clientY };
joyBase.style.display = 'block';
joyBase.style.left = t.clientX + 'px';
joyBase.style.top = t.clientY + 'px';
});
joyZone.addEventListener('touchmove', e => {
e.preventDefault();
for (let t of e.changedTouches) {
if (t.identifier === joyTouchId) {
const dx = t.clientX - joyStart.x;
const dy = t.clientY - joyStart.y;
const dist = Math.min(Math.hypot(dx, dy), 40);
const angle = Math.atan2(dy, dx);
joyStick.style.transform = translate(calc(-50% + ${Math.cos(angle)*dist}px), calc(-50% + ${Math.sin(angle)*dist}px));
moveInput.x = (Math.cos(angle) * dist) / 40;
moveInput.y = (Math.sin(angle) * dist) / 40;
}
}
});
const resetJoy = e => {
for (let t of e.changedTouches) {
if (t.identifier === joyTouchId) {
joyTouchId = null;
joyBase.style.display = 'none';
joyStick.style.transform = 'translate(-50%, -50%)';
moveInput = { x: 0, y: 0 };
}
}
};
joyZone.addEventListener('touchend', resetJoy);
joyZone.addEventListener('touchcancel', resetJoy);
// Caméra droite
const camZone = document.getElementById('camera-zone');
let camTouchId = null, lastCamPos = { x: 0, y: 0 };
camZone.addEventListener('touchstart', e => {
const t = e.changedTouches[0];
camTouchId = t.identifier;
lastCamPos = { x: t.clientX, y: t.clientY };
});
camZone.addEventListener('touchmove', e => {
for (let t of e.changedTouches) {
if (t.identifier === camTouchId) {
camYaw -= (t.clientX - lastCamPos.x) * 0.007;
camPitch = Math.max(0.15, Math.min(1.1, camPitch + (t.clientY - lastCamPos.y) * 0.005));
lastCamPos = { x: t.clientX, y: t.clientY };
}
}
});
camZone.addEventListener('touchend', e => {
for (let t of e.changedTouches) if (t.identifier === camTouchId) camTouchId = null;
});
// --- MÉCANIQUES DE JEU ---
const logBox = document.getElementById('log-box');
function log(msg) { logBox.textContent = msg; }
let currentTarget = null;
function getClosestEntity() {
let closest = null, minDist = 6.5;
for (let ent of entities) {
const d = player.mesh.position.distanceTo(ent.mesh.position);
if (d < minDist) { minDist = d; closest = ent; }
}
return closest;
}
// Bouton Analyser
document.getElementById('btn-analyze').onclick = () => {
if (!currentTarget) return log("Aucune cible à proximité.");
currentTarget.analyzed = true;
const status = currentTarget.dead ? " (Cadavre)" : "";
const talentStr = currentTarget.talent ? Talent: ${currentTarget.talent} : "Aucun talent détecté";
log(Analyse de ${currentTarget.name}${status} : ${talentStr});
};
// Bouton Copier (Recharge 240s = 30 jours * 8s)
document.getElementById('btn-copy').onclick = () => {
if (player.copyCooldown > 0) return log(Copie en recharge (${Math.ceil(player.copyCooldown)}s).);
if (!currentTarget) return log("Approchez-vous d'une cible pour copier.");
if (!currentTarget.analyzed) return log("Analysez d'abord la cible !");
if (currentTarget.copied) return log("Vous avez déjà copié ce talent.");
if (!currentTarget.talent) return log("Cette cible n'a aucun talent à copier.");
if (!currentTarget.awakened) return log(Échec : Le talent de ${currentTarget.name} n'est pas éveillé !);
if (currentTarget.type === 'beast' && !currentTarget.dead) return log("Vainquez d'abord la bête pour copier sur son cadavre !");
player.talents.push(currentTarget.talent);
player.activeTalentIndex = player.talents.length - 1;
currentTarget.copied = true;
player.copyCooldown = 240; // 30 jours * 8s
log(✨ Talent copié avec succès : ${currentTarget.talent} !);
};
// Bouton Fusion (10 secondes)
document.getElementById('btn-fuse').onclick = () => {
if (player.talents.length === 0) return log("Aucun talent copié à fusionner.");
if (player.isFusing) return log("Fusion déjà en cours.");
player.isFusing = true;
player.fusionTimer = 10;
log(⚡ Fusion de "${player.talents[player.activeTalentIndex]}" commencée (10s)...);
};
// Bouton Changer de talent
document.getElementById('btn-switch').onclick = () => {
if (player.talents.length === 0) return log("Aucun talent disponible.");
player.activeTalentIndex = (player.activeTalentIndex + 1) % player.talents.length;
log(Talent sélectionné : ${player.talents[player.activeTalentIndex]});
};
// Bouton Esquive
document.getElementById('btn-dodge').onclick = () => {
if (player.dodgeTimer > 0) return;
player.dodgeTimer = 0.4;
log("💨 Esquive !");
};
// Bouton Mode Auto
const btnAuto = document.getElementById('btn-auto');
btnAuto.onclick = () => {
player.autoMode = !player.autoMode;
btnAuto.classList.toggle('active', player.autoMode);
log(player.autoMode ? "🤖 Mode Auto activé." : "Mode Auto désactivé.");
};
// Attaque (Combo 3 coups + Frappe de précision si talent Couteau)
function performAttack() {
player.comboStep = (player.comboStep % 3) + 1;
player.comboTimer = 1.0;
swordMesh.rotation.x = player.comboStep === 1 ? 1.2 : (player.comboStep === 2 ? -1.2 : 2.0);
const activeTal = player.talents[player.activeTalentIndex] || "";
const hasKnife = activeTal.includes("Couteau");
let dmg = 15 + (player.comboStep * 5);
if (hasKnife && player.comboStep === 3) {
dmg += 20;
log("🗡️ Frappe de précision (Talent Couteau) !");
}
if (currentTarget && currentTarget.type === 'beast' && !currentTarget.dead) {
if (player.mesh.position.distanceTo(currentTarget.mesh.position) < 3.5) {
currentTarget.hp = Math.max(0, currentTarget.hp - dmg);
currentTarget.bodyMat.emissive.setHex(0xff0000);
setTimeout(() => { if(currentTarget) currentTarget.bodyMat.emissive.setHex(0x000000); }, 150);
if (currentTarget.hp === 0) {
currentTarget.dead = true;
currentTarget.mesh.rotation.z = Math.PI / 2;
log(💀 ${currentTarget.name} vaincu ! Vous pouvez analyser/copier son cadavre.);
}
}
}
}
document.getElementById('btn-attack').onclick = performAttack;
// --- BOUCLE PRINCIPALE ---
const clock = new THREE.Clock();
function animate() {
requestAnimationFrame(animate);
const dt = clock.getDelta();
// Timers
if (player.copyCooldown > 0) player.copyCooldown = Math.max(0, player.copyCooldown - dt);
if (player.dodgeTimer > 0) player.dodgeTimer = Math.max(0, player.dodgeTimer - dt);
if (player.comboTimer > 0) {
player.comboTimer -= dt;
if (player.comboTimer <= 0) { player.comboStep = 0; swordMesh.rotation.x = 0; }
}
if (player.isFusing) {
player.fusionTimer -= dt;
if (player.fusionTimer <= 0) {
player.isFusing = false;
log(✅ Fusion terminée : ${player.talents[player.activeTalentIndex]} est maintenant permanent !);
}
}
// Vitesse (x2 si talent Vitesse actif)
const activeTal = player.talents[player.activeTalentIndex] || "";
let currentSpeed = activeTal.includes("Vitesse") ? player.speed * 2 : player.speed;
if (player.dodgeTimer > 0) currentSpeed *= 2.5;
// Déplacement joueur ou Mode Auto
if (player.autoMode) {
const nearestBeast = entities.find(e => e.type === 'beast' && !e.dead);
if (nearestBeast) {
const dir = new THREE.Vector3().subVectors(nearestBeast.mesh.position, player.mesh.position);
if (dir.length() > 2.5) {
dir.normalize();
player.mesh.position.addScaledVector(dir, currentSpeed * dt);
player.mesh.rotation.y = Math.atan2(dir.x, dir.z);
} else if (player.comboTimer <= 0.3) {
performAttack();
}
}
} else if (moveInput.x !== 0 || moveInput.y !== 0) {
const forward = new THREE.Vector3(Math.sin(camYaw), 0, Math.cos(camYaw));
const right = new THREE.Vector3(Math.cos(camYaw), 0, -Math.sin(camYaw));
const moveDir = new THREE.Vector3()
.addScaledVector(forward, -moveInput.y)
.addScaledVector(right, moveInput.x)
.normalize();
player.mesh.position.addScaledVector(moveDir, currentSpeed * dt);
player.mesh.rotation.y = Math.atan2(moveDir.x, moveDir.z);
}
// IA des bêtes (Télégraphie + Attaque)
for (let ent of entities) {
if (ent.type === 'beast' && !ent.dead) {
const dist = ent.mesh.position.distanceTo(player.mesh.position);
if (dist < 12 && dist > 2.2) {
const dir = new THREE.Vector3().subVectors(player.mesh.position, ent.mesh.position).normalize();
ent.mesh.position.addScaledVector(dir, 3.5 * dt);
ent.mesh.rotation.y = Math.atan2(dir.x, dir.z);
} else if (dist <= 2.2) {
ent.attackTimer += dt;
if (ent.attackTimer > 1.5 && !ent.telegraphing) {
ent.telegraphing = true;
ent.bodyMat.emissive.setHex(0xffaa00); // Télégraphie orange avant coup
}
if (ent.attackTimer > 2.2) {
ent.attackTimer = 0;
ent.telegraphing = false;
ent.bodyMat.emissive.setHex(0x000000);
if (player.dodgeTimer <= 0) {
player.hp = Math.max(0, player.hp - ent.dmg);
if (player.hp === 0) { player.hp = 100; player.mesh.position.set(0,0,0); log("Vous avez été vaincu ! Réapparition au camp."); }
}
}
}
}
}
// Mise à jour Cible & HUD
currentTarget = getClosestEntity();
const targetPanel = document.getElementById('target-panel');
if (currentTarget) {
targetPanel.style.display = 'block';
document.getElementById('target-name').textContent = currentTarget.name + (currentTarget.dead ? " [Cadavre]" : "");
document.getElementById('target-info').textContent = currentTarget.type === 'beast' && !currentTarget.dead
? PV: ${currentTarget.hp}/${currentTarget.maxHp}
: (currentTarget.analyzed ? (currentTarget.talent || "Aucun talent") : "Non analysé");
} else {
targetPanel.style.display = 'none';
}
document.getElementById('hp-text').textContent = player.hp;
document.getElementById('hp-bar').style.width = (player.hp / player.maxHp * 100) + '%';
document.getElementById('cd-text').textContent = player.copyCooldown > 0 ? Math.ceil(player.copyCooldown) + 's' : 'Prêt';
document.getElementById('active-talent').textContent = activeTal || 'Aucun';
document.getElementById('fusion-text').textContent = player.isFusing ? Fusion: ${Math.ceil(player.fusionTimer)}s : 'Fusion: Inactive';
document.getElementById('fusion-bar').style.width = player.isFusing ? ((10 - player.fusionTimer) / 10 * 100) + '%' : '0%';
// Caméra troisième personne
const camDist = 8;
camera.position.x = player.mesh.position.x + camDist * Math.sin(camYaw) * Math.cos(camPitch);
camera.position.y = player.mesh.position.y + camDist * Math.sin(camPitch) + 1.5;
camera.position.z = player.mesh.position.z + camDist * Math.cos(camYaw) * Math.cos(camPitch);
camera.lookAt(player.mesh.position.x, player.mesh.position.y + 1.2, player.mesh.position.z);
renderer.render(scene, camera);
}
window.addEventListener('resize', () => {
camera.aspect = window.innerWidth / window.innerHeight;
camera.updateProjectionMatrix();
renderer.setSize(window.innerWidth, window.innerHeight);
});
animate();



### Ce qui est inclus dans cette version jouable
* **Commandes tactiles :** Glissez le pouce à gauche pour le joystick virtuel, glissez à droite pour orienter la caméra autour de Ye Tian.
* **Interactions fidèles :** Approchez-vous de **Chen Dong**, **Ye Yu**, **Li Yunxing** ou des bêtes, appuyez sur **Analyser**, puis **Copier** et **Fusion** (10 secondes).
* **Combat :** Battez la **Martre de la Lune d'Argent** (les bêtes brillent en orange juste avant d'attaquer pour vous laisser esquiver), puis copiez son talent de vitesse sur son cadavre pour courir deux fois plus vite.

<FollowUp>
Une fois que vous aurez testé ce fichier sur GitHub Pages, dites-moi si vous souhaitez :
* **Améliorer les graphismes 3D** (ajouter des modèles anime plus détaillés, des effets d'aura et des particules)
* **Ajouter le Chapitre 1 complet** avec les dialogues, les missions et la sauvegarde automatique
* **Ajuster les commandes tactiles** ou la vitesse de caméra selon votre confort sur téléphone
</FollowUp>
