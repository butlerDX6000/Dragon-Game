<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dragon Evolution 3D: Ultimate Tiers & Soundscapes</title>
    <!-- Stable, reliable Three.js CDN -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        body, html { 
            margin: 0; 
            padding: 0; 
            width: 100%; 
            height: 100%; 
            overflow: hidden; 
            background-color: #050510; 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            user-select: none; 
            -webkit-user-select: none;
        }

        #canvas-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }

        #start-screen {
            position: absolute; 
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%;
            background: rgba(8, 18, 30, 0.85);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            display: flex; 
            flex-direction: column;
            justify-content: center; 
            align-items: center; 
            z-index: 1000; 
            color: white;
            text-align: center; 
            padding: 20px; 
            box-sizing: border-box;
        }

        #ui-layer {
            position: absolute; 
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%;
            pointer-events: none; 
            color: white;
            z-index: 10; 
            display: none; 
            flex-direction: column;
            justify-content: space-between;
            padding: 15px;
            box-sizing: border-box;
        }

        .panel { 
            background: rgba(10, 15, 30, 0.85); 
            padding: 15px; 
            border-radius: 16px; 
            pointer-events: auto; 
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 2px solid rgba(255, 255, 255, 0.15);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
        }

        #hud-top {
            display: flex;
            justify-content: space-between;
            width: 100%;
            pointer-events: none;
        }

        #hud-top-left {
            pointer-events: auto;
            width: 250px;
            z-index: 20;
        }

        #hud-top-right {
            pointer-events: auto;
            width: 240px;
            z-index: 20;
            text-align: right;
        }

        .stat-bar-container {
            display: flex; 
            align-items: center; 
            gap: 10px; 
            margin-top: 6px;
        }
        .bar-bg { 
            width: 110px; 
            height: 12px; 
            background: rgba(255, 255, 255, 0.15); 
            border-radius: 6px; 
            overflow: hidden; 
            border: 1px solid rgba(255, 255, 255, 0.3);
        }
        .stamina-fill { 
            height: 100%; 
            width: 100%; 
            background: linear-gradient(90deg, #00f2fe 0%, #4facfe 100%); 
            transition: width 0.1s ease-out; 
        }

        .btn {
            background: #27ae60; 
            color: white; 
            border: none; 
            padding: 12px 18px;
            border-radius: 10px; 
            cursor: pointer; 
            font-weight: bold; 
            margin-top: 10px;
            transition: all 0.2s; 
            font-size: 13px;
            box-shadow: 0 4px 0 #1e8449; 
            text-transform: uppercase;
            width: 100%;
        }
        .btn:active { transform: translateY(2px); box-shadow: 0 2px 0 #1e8449; }
        .btn:hover { background: #2ecc71; }

        /* Collision Warning Banner */
        #collision-banner {
            position: fixed;
            top: 25%;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(192, 57, 43, 0.9);
            color: white;
            font-weight: 900;
            font-size: 24px;
            padding: 10px 30px;
            border-radius: 10px;
            border: 3px solid #ff5555;
            box-shadow: 0 0 25px rgba(255,0,0,0.5);
            display: none;
            z-index: 100;
            pointer-events: none;
            animation: bounce 0.1s infinite alternate;
        }

        @keyframes bounce {
            from { transform: translate(-50%, -3px); }
            to { transform: translate(-50%, 3px); }
        }

        #world-title {
            font-size: 16px; 
            font-weight: bold; 
            color: #ffd700;
            margin-bottom: 5px;
        }

        .coord-display {
            font-size: 12px;
            color: #ccc;
            line-height: 1.6;
        }

        #controls-info {
            position: absolute; 
            bottom: 25px; 
            left: 50%; 
            transform: translateX(-50%);
            color: white; 
            text-align: center; 
            text-shadow: 1px 1px 3px black;
            font-size: 13px; 
            pointer-events: none; 
            background: rgba(0, 0, 0, 0.6);
            padding: 8px 25px; 
            border-radius: 20px; 
            z-index: 5;
            border: 1px solid rgba(255,255,255,0.1);
        }

        #debug-panel {
            position: absolute;
            bottom: 10px;
            left: 10px;
            background: rgba(255, 0, 0, 0.85);
            color: white;
            padding: 15px;
            border-radius: 10px;
            font-family: monospace;
            font-size: 12px;
            z-index: 9999;
            display: none;
            pointer-events: auto;
            max-width: 400px;
        }
    </style>
</head>
<body>

<div id="canvas-container"></div>

<div id="start-screen">
    <h1 style="font-size: 48px; margin-bottom: 5px; text-shadow: 0 4px 10px black; letter-spacing: 2px;">DRAGON EMPIRE 3D</h1>
    <p style="font-size: 16px; margin-bottom: 25px; opacity: 0.9; max-width: 600px;">
        Explore 1,000 seamless realms across a massive 20x50 world grid with 10,000 targets, physical blockades, dynamic procedural audio, and 100,000 custom tiers!
    </p>
    <button class="btn" style="font-size: 22px; padding: 18px 38px; width: auto;" onclick="startGame()">ENTER THE REALMS</button>
</div>

<div id="collision-banner">COLLISION! 💥</div>

<div id="ui-layer">
    <div id="hud-top">
        <div id="hud-top-left" class="panel">
            <div style="font-size: 18px; margin-bottom: 3px; font-weight: bold;">💰 Gold: <span id="gold">0</span></div>
            <div style="font-size: 14px; opacity: 0.9;">🔥 Power: <span id="power">10</span></div>
            <div class="stat-bar-container">
                <span style="font-size: 12px; font-weight: bold;">⚡ Stamina:</span>
                <div class="bar-bg"><div id="stamina-fill" class="stamina-fill"></div></div>
            </div>
            <div style="color: #ffd700; font-weight: bold; margin: 6px 0; font-size: 14px;">
                🐲 Tier: <span id="tier-num">0</span> / 100,000
            </div>
            <div id="tier-name" style="color: #00f2fe; font-weight: bold; font-size: 12px; margin-bottom: 6px; text-transform: uppercase;">Forest Hatchling</div>
            <button id="evolve-btn" class="btn" onclick="evolve()">Evolve (Cost: <span id="cost">50</span>)</button>
        </div>

        <div id="hud-top-right" class="panel">
            <div id="world-title">📍 LOADING REALM...</div>
            <div class="coord-display">
                <div>Region X: <span id="realm-x" style="color: #ffd700;">1</span> / 20</div>
                <div>Region Z: <span id="realm-z" style="color: #ffd700;">1</span> / 50</div>
                <div style="margin-top: 4px; font-size: 11px; opacity: 0.8;">
                    Coords: X: <span id="coord-x" style="color:#fff;">0</span> | Z: <span id="coord-z" style="color:#fff;">0</span>
                </div>
            </div>
        </div>
    </div>
</div>

<div id="controls-info"><b>W/S</b> Fly Forward/Backward | <b>A/D</b> Steer Left/Right | <b>SPACE</b> Ascend | <b>Click Screen / F</b> to spit fireballs</div>

<div id="debug-panel">
    <div style="font-weight:bold; margin-bottom:5px;">⚠️ RUNTIME EXCEPTION DETECTED:</div>
    <div id="debug-msg"></div>
</div>

<script>
// --- Global Declarations ---
const speciesPrefix = ["Forest", "Sky", "Glow", "Tectonic", "Abyssal", "Searing", "Starlight", "Crystalline", "Void", "Crimson", "Eldritch", "Obsidian", "Phantom", "Golden", "Blizzard", "Thunder"];
const speciesClass = ["Whelp", "Drake", "Guardian", "Stalker", "Sentinel", "Reaper", "Leviathan", "Alpha", "Apex", "Mythos", "Overlord", "Behemoth", "God", "Emperor", "Entity", "Creator"];

const prefixes = ["Searing", "Frozen", "Whispering", "Crimson", "Nebula", "Shadow", "Emerald", "Celestial", "Abyssal", "Radiant", "Eldritch", "Stormy", "Golden", "Void", "Obsidian"];
const cores = ["Ash", "Mana", "Crystal", "Magma", "Starlight", "Mist", "Prism", "Aura", "Glow", "Echo", "Plague", "Breeze", "Rift", "Dread", "Aether"];
const suffixes = ["Peaks", "Fields", "Sanctuary", "Abyss", "Void", "Hills", "Crater", "Plain", "Plateau", "Wilds", "Garden", "Canyon", "Dunes", "Ruins", "Spire"];

const gridCols = 20;
const gridRows = 50;
const realmWidth = 6000; 
const halfWorldSizeX = (gridCols * realmWidth) / 2;
const halfWorldSizeZ = (gridRows * realmWidth) / 2;
const totalTargetsCount = 10000;

let scene, camera, renderer, dragon, groundPlane, ambientLight, dirLight;
let gold = 0;
let tierIdx = 0; 
let strength = 10;
let upgradeCost = 50;
let gameStarted = false;

let stamina = 100, maxStamina = 100;
let lastShotTime = 0;
const shotCooldown = 150; 

let targetSkyColor = 0x87ceeb;
let targetFogColor = 0x87ceeb;
let targetGroundColor = 0x3d9941;
let targetAmbientColor = 0xffffff;

let instancedOrbsMesh = null;
const orbsData = []; 
const collisionObstacles = []; 
const decorationObjs = []; 
const fireballs = []; 
const keys = {};
let currentWorldCol = -1, currentWorldRow = -1;

const tailSegments = [];
const tailSegmentsCount = 6; 

let dummyTransform = null;

// --- Web Audio Synth Engine (Dynamic Procedural Audio) ---
let audioCtx = null;
let noiseBuffer = null;
let flightWindSource = null;
let flightWindGain = null;
let flightWindFilter = null;

function initAudio() {
    try {
        if (audioCtx) return;
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        
        // Generate a 2-second looping white noise block for aerodynamic hums
        const bufferSize = audioCtx.sampleRate * 2;
        noiseBuffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
        const data = noiseBuffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
            data[i] = Math.random() * 2 - 1;
        }

        // Setup the aerodynamic speed-hum source
        flightWindSource = audioCtx.createBufferSource();
        flightWindSource.buffer = noiseBuffer;
        flightWindSource.loop = true;

        flightWindFilter = audioCtx.createBiquadFilter();
        flightWindFilter.type = 'lowpass';
        flightWindFilter.frequency.setValueAtTime(250, audioCtx.currentTime);

        flightWindGain = audioCtx.createGain();
        flightWindGain.gain.setValueAtTime(0.01, audioCtx.currentTime); // start quiet

        flightWindSource.connect(flightWindFilter);
        flightWindFilter.connect(flightWindGain);
        flightWindGain.connect(audioCtx.destination);

        flightWindSource.start();
    } catch (e) {
        console.warn("Audio Context initialization failed: ", e);
    }
}

function playSound(type) {
    try {
        if (!audioCtx) initAudio();
        if (audioCtx.state === 'suspended') {
            audioCtx.resume();
        }

        const now = audioCtx.currentTime;

        if (type === 'shoot') {
            // High-fidelity fireball zoom & white noise friction
            const osc = audioCtx.createOscillator();
            const noise = audioCtx.createBufferSource();
            const filter = audioCtx.createBiquadFilter();
            const gain = audioCtx.createGain();

            osc.type = 'sawtooth';
            osc.frequency.setValueAtTime(280, now);
            osc.frequency.exponentialRampToValueAtTime(30, now + 0.3);

            noise.buffer = noiseBuffer;
            filter.type = 'bandpass';
            filter.frequency.setValueAtTime(800, now);
            filter.frequency.exponentialRampToValueAtTime(120, now + 0.3);

            gain.gain.setValueAtTime(0.2, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);

            osc.connect(gain);
            noise.connect(filter);
            filter.connect(gain);
            gain.connect(audioCtx.destination);

            osc.start(now);
            noise.start(now);
            osc.stop(now + 0.3);
            noise.stop(now + 0.3);

        } else if (type === 'collision') {
            // Low-frequency physical rumble impact
            const osc = audioCtx.createOscillator();
            const noise = audioCtx.createBufferSource();
            const filter = audioCtx.createBiquadFilter();
            const gain = audioCtx.createGain();

            osc.type = 'triangle';
            osc.frequency.setValueAtTime(90, now);
            osc.frequency.linearRampToValueAtTime(10, now + 0.55);

            noise.buffer = noiseBuffer;
            filter.type = 'lowpass';
            filter.frequency.setValueAtTime(160, now);
            filter.frequency.exponentialRampToValueAtTime(5, now + 0.55);

            gain.gain.setValueAtTime(0.65, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.55);

            osc.connect(gain);
            noise.connect(filter);
            filter.connect(gain);
            gain.connect(audioCtx.destination);

            osc.start(now);
            noise.start(now);
            osc.stop(now + 0.55);
            noise.stop(now + 0.55);

        } else if (type === 'evolve') {
            // Cinematic rising major-chord cascade
            const chord = [261.63, 329.63, 392.00, 523.25, 659.25, 783.99, 1046.50];
            chord.forEach((freq, idx) => {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();

                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, now + idx * 0.07);
                
                gain.gain.setValueAtTime(0.0, now);
                gain.gain.linearRampToValueAtTime(0.12, now + idx * 0.07 + 0.02);
                gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.07 + 0.45);

                osc.connect(gain);
                gain.connect(audioCtx.destination);

                osc.start(now + idx * 0.07);
                osc.stop(now + idx * 0.07 + 0.45);
            });
        }
    } catch(e) {}
}

// Modulate the continuous flight wind depending on throttle input and wing flapping
function updateFlightWindSound(isMoving, isFlapping) {
    try {
        if (!audioCtx || !flightWindGain || !flightWindFilter) return;

        let targetGain = 0.015;
        let targetFreq = 180;

        if (isMoving) {
            targetGain += 0.07;
            targetFreq += 220;
        }
        if (isFlapping) {
            // Flapping pulses the wind with rhythmic air-resistance pressure
            targetGain += Math.sin(Date.now() * 0.015) * 0.045 + 0.04;
            targetFreq += Math.sin(Date.now() * 0.015) * 120 + 80;
        }

        flightWindGain.gain.setTargetAtTime(targetGain, audioCtx.currentTime, 0.1);
        flightWindFilter.frequency.setTargetAtTime(targetFreq, audioCtx.currentTime, 0.15);
    } catch(e) {}
}

function logError(err) {
    console.error(err);
    const dbg = document.getElementById("debug-panel");
    const msg = document.getElementById("debug-msg");
    if (dbg && msg) {
        dbg.style.display = "block";
        msg.innerText += "\n" + err.toString() + (err.stack ? "\n" + err.stack : "");
    }
}

// --- Main initialization ---
function init() {
    try {
        if (typeof THREE === 'undefined') {
            throw new Error("Three.js library failed to load. Check CDN link.");
        }

        dummyTransform = new THREE.Object3D();

        scene = new THREE.Scene();
        scene.background = new THREE.Color(0x87ceeb);
        scene.fog = new THREE.Fog(0x87ceeb, 1, 3500);

        camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 20000);
        camera.position.set(0, 50, 120);

        renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5)); 
        renderer.setSize(window.innerWidth, window.innerHeight);
        
        const container = document.getElementById('canvas-container');
        if (!container) {
            throw new Error("Could not find container element in DOM.");
        }
        container.appendChild(renderer.domElement);

        ambientLight = new THREE.AmbientLight(0xffffff, 0.9);
        scene.add(ambientLight);

        dirLight = new THREE.DirectionalLight(0xffffff, 1.3);
        dirLight.position.set(200, 600, 200);
        scene.add(dirLight);

        // Ground Plane Setup
        groundPlane = new THREE.Mesh(
            new THREE.PlaneGeometry(gridCols * realmWidth, gridRows * realmWidth),
            new THREE.MeshStandardMaterial({ color: 0x3d9941, roughness: 0.9 })
        );
        groundPlane.rotation.x = -Math.PI / 2;
        scene.add(groundPlane);

        createDragon();
        spawn10000Orbs();

        window.addEventListener('keydown', e => keys[e.code] = true);
        window.addEventListener('keyup', e => keys[e.code] = false);
        
        window.addEventListener('pointerdown', (e) => {
            if (!gameStarted) return;
            if (e.target.closest('.panel') || e.target.closest('.btn')) {
                return;
            }
            shoot();
        });
        
        window.addEventListener('resize', onWindowResize);
        animate();
    } catch (e) {
        logError(e);
    }
}

function startGame() {
    try {
        initAudio();
        playSound('evolve');
        gameStarted = true;
        document.getElementById('start-screen').style.display = 'none';
        document.getElementById('ui-layer').style.display = 'flex'; 
        updateUI();
    } catch(e) {
        logError(e);
    }
}

// Procedural 100,000 Tiers metadata generator (Capped equations to prevent JavaScript overflow/black-screen crashes)
function getProceduralTierData(index) {
    const exponentLimit = Math.min(150, index);
    const linerAddition = Math.max(0, index - 150) * 12000;
    
    const calculatedStrength = Math.round(10 * Math.pow(1.12, exponentLimit) + linerAddition);
    const calculatedMaxStamina = Math.round(100 + index * 0.25);
    const calculatedUpgradeCost = Math.round(50 * Math.pow(1.14, Math.min(120, index)) + Math.max(0, index - 120) * 25000);

    const pre = speciesPrefix[index % speciesPrefix.length];
    const cls = speciesClass[Math.floor(index / speciesPrefix.length) % speciesClass.length];
    const suffixNum = index > 16 ? ` Class #${index}` : "";
    const tierName = `${pre} ${cls}${suffixNum}`;

    const tierHue = (index * 47) % 360;
    const modelColor = hslToHex(tierHue, 80, 50);

    const horns = Math.min(16, Math.floor(index / 10) + 1);
    const spikes = Math.min(30, 4 + Math.floor(index / 5));

    return {
        name: tierName,
        power: calculatedStrength,
        stamina: calculatedMaxStamina,
        cost: calculatedUpgradeCost,
        color: modelColor,
        hornsCount: horns,
        spikesCount: spikes
    };
}

// Generate procedurally calculated biome profiles
function getBiomeData(col, row) {
    const idx = row * gridCols + col;
    const p = prefixes[idx % prefixes.length];
    const c = cores[(idx + 4) % cores.length];
    const s = suffixes[(idx + 9) % suffixes.length];
    const worldName = `${p} ${c} ${s}`;

    const baseHue = (idx * 27) % 360;
    
    const sky = hslToHex(baseHue, 60, 45);
    const ground = hslToHex((baseHue + 120) % 360, 40, 25);
    const ambient = hslToHex((baseHue + 60) % 360, 70, 70);
    const pColor = hslToHex((baseHue + 180) % 360, 80, 50);

    const shapeTypes = ["cone", "cylinder", "dodecahedron", "octahedron", "torus"];
    const propType = shapeTypes[idx % shapeTypes.length];

    return {
        id: idx + 1,
        name: worldName,
        skyColor: sky,
        fogColor: sky,
        groundColor: ground,
        ambientColor: ambient,
        propType: propType,
        propColor: pColor
    };
}

function hslToHex(h, s, l) {
    l /= 100;
    const a = s * Math.min(l, 1 - l) / 100;
    const f = n => {
        const k = (n + h / 30) % 12;
        const color = l - a * Math.max(Math.min(k - 3, 9 - k, 1), -1);
        return Math.round(255 * color).toString(16).padStart(2, '0');
    };
    return parseInt(`0x${f(0)}${f(8)}${f(4)}`, 16);
}

function updateSeamlessEnvironment(x, z) {
    let col = Math.floor((x + halfWorldSizeX) / realmWidth);
    let row = Math.floor((z + halfWorldSizeZ) / realmWidth);
    
    col = Math.max(0, Math.min(gridCols - 1, col));
    row = Math.max(0, Math.min(gridRows - 1, row));

    if (col !== currentWorldCol || row !== currentWorldRow) {
        currentWorldCol = col;
        currentWorldRow = row;

        const b = getBiomeData(col, row);

        const titleEl = document.getElementById("world-title");
        if (titleEl) {
            titleEl.innerText = `📍 [${b.id}/1,000] ${b.name.toUpperCase()}`;
        }
        
        const rxEl = document.getElementById("realm-x");
        const rzEl = document.getElementById("realm-z");
        if (rxEl && rzEl) {
            rxEl.innerText = col + 1;
            rzEl.innerText = row + 1;
        }

        targetSkyColor = b.skyColor;
        targetFogColor = b.fogColor;
        targetGroundColor = b.groundColor;
        targetAmbientColor = b.ambientColor;

        generateWorldDecorations(col, row, b);
    }

    if (targetSkyColor !== undefined) {
        const lerpStep = 0.04;
        scene.background.lerp(new THREE.Color(targetSkyColor), lerpStep);
        scene.fog.color.lerp(new THREE.Color(targetFogColor), lerpStep);
        ambientLight.color.lerp(new THREE.Color(targetAmbientColor), lerpStep);
        groundPlane.material.color.lerp(new THREE.Color(targetGroundColor), lerpStep);
    }
}

function generateWorldDecorations(col, row, b) {
    decorationObjs.forEach(obj => scene.remove(obj));
    decorationObjs.length = 0;
    collisionObstacles.length = 0; 

    const chunkCenterX = (col * realmWidth) - halfWorldSizeX + (realmWidth / 2);
    const chunkCenterZ = (row * realmWidth) - halfWorldSizeZ + (realmWidth / 2);

    const totalObstacles = 150;
    for (let i = 0; i < totalObstacles; i++) {
        let geom;
        const height = 40 + Math.random() * 80; 
        const localX = chunkCenterX + (Math.random() - 0.5) * (realmWidth - 500);
        const localZ = chunkCenterZ + (Math.random() - 0.5) * (realmWidth - 500);
        
        let obstacleRadius = 15;

        if (b.propType === "cone") {
            geom = new THREE.ConeGeometry(22, height, 5);
            obstacleRadius = 18;
        } else if (b.propType === "cylinder") {
            geom = new THREE.CylinderGeometry(15, 18, height, 6);
            obstacleRadius = 16;
        } else if (b.propType === "dodecahedron") {
            geom = new THREE.DodecahedronGeometry(20);
            obstacleRadius = 20;
        } else if (b.propType === "octahedron") {
            geom = new THREE.OctahedronGeometry(22, 0);
            obstacleRadius = 22;
        } else {
            geom = new THREE.TorusGeometry(18, 5, 8, 24);
            obstacleRadius = 23;
        }

        const propMat = new THREE.MeshStandardMaterial({ 
            color: b.propColor, 
            roughness: 0.8,
            emissive: b.propColor,
            emissiveIntensity: b.propType === "octahedron" ? 0.4 : 0.1
        });

        const prop = new THREE.Mesh(geom, propMat);
        const obstacleY = b.propType === "dodecahedron" ? 50 + Math.random() * 80 : height / 2;
        prop.position.set(localX, obstacleY, localZ);
        
        scene.add(prop);
        decorationObjs.push(prop);

        collisionObstacles.push({
            position: new THREE.Vector3(localX, obstacleY, localZ),
            radius: obstacleRadius,
            height: height,
            type: b.propType
        });
    }
}

// 3D Collision check
function checkObstacleCollisions(futurePos) {
    const dragonScale = 1.0 + Math.min(10, tierIdx * 0.05); 
    const dragonRadius = 10 * dragonScale; 

    for (let i = 0; i < collisionObstacles.length; i++) {
        const obs = collisionObstacles[i];
        const bottomY = obs.type === "dodecahedron" ? obs.position.y - obs.radius : 0;
        const topY = obs.type === "dodecahedron" ? obs.position.y + obs.radius : obs.height;
        
        if (futurePos.y >= bottomY && futurePos.y <= (topY + 5)) {
            const dx = futurePos.x - obs.position.x;
            const dz = futurePos.z - obs.position.z;
            const horizontalDist = Math.sqrt(dx * dx + dz * dz);
            
            if (horizontalDist < (obs.radius + dragonRadius)) {
                return {
                    collided: true,
                    obstaclePos: obs.position,
                    obsRadius: obs.radius
                };
            }
        }
    }
    return { collided: false };
}

function createDragon() {
    if (dragon) scene.remove(dragon);
    dragon = new THREE.Group();
    tailSegments.length = 0; 
    
    const tierSpecs = getProceduralTierData(tierIdx);
    
    const mat = new THREE.MeshStandardMaterial({ 
        color: tierSpecs.color, 
        roughness: 0.6,
        metalness: 0.2
    });

    const hornMat = new THREE.MeshPhongMaterial({ color: 0xffd700, shininess: 80 });

    const scaleFactor = 1.0 + Math.min(10, tierIdx * 0.05);
    
    const body = new THREE.Mesh(new THREE.BoxGeometry(4.5 * scaleFactor, 3 * scaleFactor, 9 * scaleFactor), mat);
    dragon.add(body);
    
    const head = new THREE.Mesh(new THREE.BoxGeometry(2.6 * scaleFactor, 2.6 * scaleFactor, 4 * scaleFactor), mat);
    head.position.set(0, 1.8 * scaleFactor, -5.8 * scaleFactor);
    dragon.add(head);

    // Wings
    const wingL = new THREE.Mesh(new THREE.BoxGeometry(14 * scaleFactor, 0.2 * scaleFactor, 5 * scaleFactor), mat);
    wingL.position.set(8.5 * scaleFactor, 1 * scaleFactor, 0); 
    wingL.name = "wingL";
    dragon.add(wingL);
    
    const wingR = new THREE.Mesh(new THREE.BoxGeometry(14 * scaleFactor, 0.2 * scaleFactor, 5 * scaleFactor), mat);
    wingR.position.set(-8.5 * scaleFactor, 1 * scaleFactor, 0); 
    wingR.name = "wingR";
    dragon.add(wingR);

    // Procedural Jointed Tail system
    let lastSegment = body;
    const segmentGeo = new THREE.BoxGeometry(2.2 * scaleFactor, 2.2 * scaleFactor, 2.2 * scaleFactor);
    const spikeGeo = new THREE.ConeGeometry(0.3 * scaleFactor, 1 * scaleFactor, 8);

    for (let s = 0; s < tailSegmentsCount; s++) {
        const seg = new THREE.Mesh(segmentGeo, mat);
        seg.position.set(0, 0, 1.8 * scaleFactor);
        
        if (s === tailSegmentsCount - 1) {
            const endSpike = new THREE.Mesh(spikeGeo, hornMat);
            endSpike.position.set(0, 0, 1.5 * scaleFactor);
            endSpike.rotation.x = Math.PI / 2;
            seg.add(endSpike);
        }

        lastSegment.add(seg);
        tailSegments.push(seg);
        lastSegment = seg;
    }

    // Procedural horns
    for(let i = 0; i < tierSpecs.hornsCount; i++) {
        const h = new THREE.Mesh(new THREE.ConeGeometry(0.3 * scaleFactor, 2 * scaleFactor, 8), hornMat);
        const side = (i % 2 === 0) ? 1 : -1;
        h.position.set(0.6 * scaleFactor * side, 2.3 * scaleFactor, head.position.z - (0.5 * scaleFactor));
        h.rotation.x = -0.5;
        dragon.add(h);
    }

    // Procedural Back Spikes
    for(let i = 0; i < tierSpecs.spikesCount; i++) {
        const spike = new THREE.Mesh(new THREE.ConeGeometry(0.4 * scaleFactor, 1.5 * scaleFactor, 4), hornMat);
        const progress = (i / (tierSpecs.spikesCount - 1)) * 2 - 1;
        spike.position.set(0, 1.8 * scaleFactor, -progress * 4 * scaleFactor);
        dragon.add(spike);
    }

    dragon.position.set(0, 40, 0); 
    scene.add(dragon);
}

function getRandomOrbHeight() {
    return 15 + Math.random() * 230;
}

// Instanced Mesh Spawn System with safe standard fallback
function spawn10000Orbs() {
    try {
        const orbGeometry = new THREE.SphereGeometry(15, 8, 8);
        const orbMaterial = new THREE.MeshStandardMaterial({ roughness: 0.2, metalness: 0.1 });
        
        instancedOrbsMesh = new THREE.InstancedMesh(orbGeometry, orbMaterial, totalTargetsCount);
        
        for (let i = 0; i < totalTargetsCount; i++) {
            const x = (Math.random() - 0.5) * (realmWidth * gridCols - 2000);
            const z = (Math.random() - 0.5) * (realmWidth * gridRows - 2000);
            const y = getRandomOrbHeight();
            
            dummyTransform.position.set(x, y, z);
            dummyTransform.updateMatrix();
            instancedOrbsMesh.setMatrixAt(i, dummyTransform.matrix);
            
            let col = new THREE.Color(0xff3333);
            if (x >= 0 && z < 0) col.setHex(0xff8c00); 
            else if (x < 0 && z >= 0) col.setHex(0x8e44ad); 
            else if (x >= 0 && z >= 0) col.setHex(0x00f2fe);
            
            instancedOrbsMesh.setColorAt(i, col);
            orbsData.push({ x: x, y: y, z: z });
        }
        
        instancedOrbsMesh.instanceMatrix.needsUpdate = true;
        if (instancedOrbsMesh.instanceColor) instancedOrbsMesh.instanceColor.needsUpdate = true;
        scene.add(instancedOrbsMesh);
    } catch(err) {
        console.warn("GPU InstancedMesh failed. Falling back to direct rendering.", err);
        for (let i = 0; i < 200; i++) {
            const x = (Math.random() - 0.5) * (realmWidth * gridCols - 2000);
            const z = (Math.random() - 0.5) * (realmWidth * gridRows - 2000);
            const y = getRandomOrbHeight();
            const mesh = new THREE.Mesh(new THREE.SphereGeometry(15, 8, 8), new THREE.MeshStandardMaterial({color: 0xff3333}));
            mesh.position.set(x, y, z);
            scene.add(mesh);
            orbsData.push({ x: x, y: y, z: z, mesh: mesh });
        }
    }
}

function shoot() {
    if (!gameStarted) return;
    
    const now = Date.now();
    if (now - lastShotTime < shotCooldown) return;
    lastShotTime = now;

    // Trigger high-fidelity fireball sound
    playSound('shoot');

    const fb = new THREE.Mesh(new THREE.SphereGeometry(3, 8, 8), new THREE.MeshBasicMaterial({color: 0xffaa00}));
    fb.position.copy(dragon.position);
    
    const forwardOffset = new THREE.Vector3(0, 1.5, -4).applyQuaternion(dragon.quaternion);
    fb.position.add(forwardOffset);

    const dir = new THREE.Vector3(0, 0, -1).applyQuaternion(dragon.quaternion);
    fireballs.push({ mesh: fb, dir: dir, life: 120 });
    scene.add(fb);
}

function evolve() {
    if (gold >= upgradeCost && tierIdx < 100000) {
        gold -= upgradeCost;
        tierIdx++;
        
        // Rising progression tone trigger
        playSound('evolve');

        const nextSpecs = getProceduralTierData(tierIdx);
        strength = nextSpecs.power;
        maxStamina = nextSpecs.stamina;
        stamina = maxStamina;
        upgradeCost = nextSpecs.cost;
        
        createDragon();
        updateUI();
    }
}

function updateUI() {
    const specs = getProceduralTierData(tierIdx);
    document.getElementById('gold').innerText = Math.floor(gold).toLocaleString();
    document.getElementById('power').innerText = strength.toLocaleString();
    document.getElementById('tier-num').innerText = tierIdx.toLocaleString();
    document.getElementById('tier-name').innerText = specs.name;
    document.getElementById('cost').innerText = upgradeCost.toLocaleString();
    
    const staminaFill = document.getElementById('stamina-fill');
    const perc = Math.max(0, Math.min(100, (stamina / maxStamina) * 100));
    staminaFill.style.width = perc + "%";
    staminaFill.style.background = "linear-gradient(90deg, #00f2fe 0%, #4facfe 100%)";
}

function onWindowResize() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
}

function animate() {
    requestAnimationFrame(animate);
    
    const time = Date.now() * 0.005;

    if (gameStarted) {
        const prevPosition = dragon.position.clone();
        const moveSpeed = 12;
        
        let isMoving = false;
        let isFlapping = false;

        if (keys['KeyW']) {
            dragon.translateZ(-moveSpeed);
            isMoving = true;
        } else if (keys['KeyS']) {
            dragon.translateZ(moveSpeed / 2);
            isMoving = true;
        }

        if (keys['KeyA']) {
            dragon.rotation.y += 0.055;
        } else if (keys['KeyD']) {
            dragon.rotation.y -= 0.055;
        }
        
        const isAscending = keys['Space'];

        if (isAscending) {
            if (stamina > 1) {
                dragon.position.y += 2.4;
                stamina -= 0.6; 
                isFlapping = true;
            }
        } else {
            if (dragon.position.y > 15) {
                dragon.position.y -= 1.0;
                stamina = Math.min(maxStamina, stamina + 0.15);
            } else {
                stamina = Math.min(maxStamina, stamina + 0.65);
            }
        }

        // Modulate continuous wind sounds
        updateFlightWindSound(isMoving, isFlapping);

        // Active Obstacle Collision Checking
        const collisionCheck = checkObstacleCollisions(dragon.position);
        if (collisionCheck.collided) {
            playSound('collision');
            const banner = document.getElementById("collision-banner");
            if (banner) {
                banner.style.display = "block";
                setTimeout(() => { banner.style.display = "none"; }, 500);
            }

            const pushDir = dragon.position.clone().sub(collisionCheck.obstaclePos).normalize();
            dragon.position.copy(prevPosition).addScaledVector(pushDir, 10);
        }

        if (keys['KeyF']) {
            shoot();
        }

        dragon.position.x = Math.max(-halfWorldSizeX + 200, Math.min(halfWorldSizeX - 200, dragon.position.x));
        dragon.position.z = Math.max(-halfWorldSizeZ + 200, Math.min(halfWorldSizeZ - 200, dragon.position.z));

        const pX = Math.round(dragon.position.x);
        const pZ = Math.round(dragon.position.z);
        
        const cxEl = document.getElementById("coord-x");
        const czEl = document.getElementById("coord-z");
        if (cxEl && czEl) {
            cxEl.innerText = pX;
            czEl.innerText = pZ;
        }

        updateSeamlessEnvironment(pX, pZ);

        // Sinusoidal Wave Tail Joint swing animation
        for (let s = 0; s < tailSegments.length; s++) {
            const segment = tailSegments[s];
            segment.rotation.y = Math.sin(time * 6 - s * 0.8) * 0.22;
        }

        for(let i=fireballs.length-1; i>=0; i--) {
            let f = fireballs[i];
            f.mesh.position.addScaledVector(f.dir, 22);
            f.life--;
            
            const fPos = f.mesh.position;
            
            for (let j = 0; j < orbsData.length; j++) {
                const orb = orbsData[j];
                const dx = fPos.x - orb.x;
                const dy = fPos.y - orb.y;
                const dz = fPos.z - orb.z;
                const distSq = dx*dx + dy*dy + dz*dz;
                
                if (distSq < 2200) { 
                    gold += strength;
                    
                    // REGENERATION ONLY ON HIT
                    const angle = Math.random() * Math.PI * 2;
                    const dist = 500 + Math.random() * 2000;
                    const newX = dragon.position.x + Math.cos(angle) * dist;
                    const newZ = dragon.position.z + Math.sin(angle) * dist;
                    const newY = getRandomOrbHeight();
                    
                    orb.x = newX;
                    orb.y = newY;
                    orb.z = newZ;
                    
                    if (instancedOrbsMesh) {
                        dummyTransform.position.set(newX, newY, newZ);
                        dummyTransform.updateMatrix();
                        instancedOrbsMesh.setMatrixAt(j, dummyTransform.matrix);
                        
                        let col = new THREE.Color(0xff3333);
                        if (newX >= 0 && newZ < 0) col.setHex(0xff8c00);
                        else if (newX < 0 && newZ >= 0) col.setHex(0x8e44ad);
                        else if (newX >= 0 && newZ >= 0) col.setHex(0x00f2fe);
                        instancedOrbsMesh.setColorAt(j, col);
                        
                        instancedOrbsMesh.instanceMatrix.needsUpdate = true;
                        if (instancedOrbsMesh.instanceColor) instancedOrbsMesh.instanceColor.needsUpdate = true;
                    } else if (orb.mesh) {
                        orb.mesh.position.set(newX, newY, newZ);
                    }
                    
                    f.life = 0;
                    updateUI();
                    break; 
                }
            }
            if (f.life <= 0) { scene.remove(f.mesh); fireballs.splice(i, 1); }
        }
        
        updateUI();
    }

    const wl = dragon.getObjectByName("wingL");
    const wr = dragon.getObjectByName("wingR");
    if (wl && wr) {
        if (keys['Space'] && gameStarted) {
            wl.rotation.z = Math.sin(time * 3) * 0.45;
            wr.rotation.z = -Math.sin(time * 3) * 0.45;
        } else {
            wl.rotation.z = Math.sin(time * 0.5) * 0.1;
            wr.rotation.z = -Math.sin(time * 0.5) * 0.1;
        }
    }

    const scaleFactor = 1.0 + Math.min(10, tierIdx * 0.05);
    const camOffset = new THREE.Vector3(0, 50 * scaleFactor, 120 * scaleFactor).applyQuaternion(dragon.quaternion);
    camera.position.lerp(dragon.position.clone().add(camOffset), 0.1);
    camera.lookAt(dragon.position);

    renderer.render(scene, camera);
}

// Window load safely triggers initialization
window.onload = init;
</script>
</body>
</html>

