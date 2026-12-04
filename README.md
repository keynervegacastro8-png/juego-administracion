<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Administrador en Acción - Misión SIG</title>

<style>
* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

:root {
    --bg-base: #0b1622;
    --bg-elevated: #112233;
    --card-bg: rgba(17, 34, 51, 0.94);
    --card-border: rgba(148, 184, 212, 0.16);
    --text-main: #eef5fb;
    --text-muted: #9eb5c9;
    --accent: #1496a3;
    --accent-bright: #1ccad8;
    --option-bg: #162b40;
    --option-border: #254361;
    --input-bg: #0d1b2a;
    --input-border: #2b4c6e;
    --info-bg: rgba(20, 150, 163, 0.14);
    --row-alt: rgba(255, 255, 255, 0.03);
    --good-bg: rgba(22, 160, 133, 0.2);
    --good-border: #16a085;
    --good-text: #7ef2c8;
    --bad-bg: rgba(217, 83, 79, 0.2);
    --bad-border: #e0635f;
    --bad-text: #ff9d9a;
}

body.light-mode {
    --bg-base: #e6eef5;
    --bg-elevated: #ffffff;
    --card-bg: rgba(255, 255, 255, 0.96);
    --card-border: rgba(18, 51, 75, 0.08);
    --text-main: #243447;
    --text-muted: #556674;
    --accent: #087e8b;
    --accent-bright: #16a085;
    --option-bg: #edf4f7;
    --option-border: #d5e2e9;
    --input-bg: #ffffff;
    --input-border: #ccc;
    --info-bg: #e5f5f5;
    --row-alt: #f3f7f9;
    --good-bg: #d8f5e4;
    --good-border: #16a085;
    --good-text: #17633a;
    --bad-bg: #ffe5e5;
    --bad-border: #d9534f;
    --bad-text: #8d2727;
}

body {
    margin: 0;
    min-height: 100vh;
    font-family: Arial, Helvetica, sans-serif;
    background: var(--bg-base);
    color: var(--text-main);
    position: relative;
    overflow-x: hidden;
    transition: background-color 0.25s ease, color 0.25s ease;
}

/* FONDO TIPO OFICINA MODO OSCURO */
body::before {
    content: "";
    position: fixed;
    inset: 0;
    z-index: -1;
    pointer-events: none;
    background-color: #0b1622;
    background-image:
        radial-gradient(circle at 18% 12%, rgba(28, 202, 216, 0.11) 0%, rgba(28, 202, 216, 0) 38%),
        radial-gradient(circle at 82% 20%, rgba(56, 132, 204, 0.12) 0%, rgba(56, 132, 204, 0) 42%),
        linear-gradient(to right, rgba(165, 205, 235, 0.045) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(165, 205, 235, 0.045) 1px, transparent 1px),
        repeating-linear-gradient(
            90deg,
            rgba(255, 255, 255, 0.018) 0px,
            rgba(255, 255, 255, 0.018) 110px,
            rgba(0, 0, 0, 0.18) 110px,
            rgba(0, 0, 0, 0.18) 120px
        );
    background-size:
        100% 100%,
        100% 100%,
        40px 40px,
        40px 40px,
        120px 100%;
}

/* FONDO TIPO OFICINA MODO CLARO */
body.light-mode::before {
    background-color: #e6eef5;
    background-image:
        radial-gradient(circle at 18% 12%, rgba(255, 255, 255, 0.85) 0%, rgba(255, 255, 255, 0) 36%),
        radial-gradient(circle at 82% 18%, rgba(8, 126, 139, 0.09) 0%, rgba(8, 126, 139, 0) 40%),
        linear-gradient(to right, rgba(18, 51, 75, 0.055) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(18, 51, 75, 0.055) 1px, transparent 1px),
        repeating-linear-gradient(
            90deg,
            rgba(255, 255, 255, 0.28) 0px,
            rgba(255, 255, 255, 0.28) 110px,
            rgba(18, 51, 75, 0.03) 110px,
            rgba(18, 51, 75, 0.03) 120px
        );
}

/* ENCABEZADO */

header {
    background: #09131e;
    border-bottom: 1px solid rgba(148, 184, 212, 0.14);
    color: white;
    text-align: center;
    padding: 30px 20px;
    position: relative;
}

body.light-mode header {
    background: #12334b;
    border-bottom: none;
}

header h1 {
    margin: 5px 0;
    font-size: clamp(23px, 4vw, 34px);
}

header p {
    color: #c9e3ed;
    font-size: 16px;
}

.top-controls {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 10px;
}

.pill-btn {
    background: #13293d;
    color: #eef5fb;
    border: 1px solid rgba(148, 184, 212, 0.28);
    padding: 8px 14px;
    font-size: 13px;
    border-radius: 20px;
    margin: 0;
    min-height: auto;
}

body.light-mode .pill-btn {
    background: #087e8b;
    color: white;
    border: 1px solid #16a085;
}

/* CONTENEDOR */

.container {
    width: min(100% - 32px, 900px);
    margin: 30px auto;
}

/* TARJETAS */

.card {
    background: var(--card-bg);
    border-radius: 15px;
    padding: clamp(18px, 4vw, 30px);
    box-shadow: 0 10px 28px rgba(0, 0, 0, 0.28);
    border: 1px solid var(--card-border);
    margin-bottom: 20px;
    overflow-wrap: anywhere;
    transition: background-color 0.25s ease, border-color 0.25s ease;
}

body.light-mode .card {
    box-shadow: 0 6px 20px rgba(18, 51, 75, 0.1);
}

h2 {
    color: var(--accent-bright);
    font-size: clamp(20px, 3vw, 27px);
}

body.light-mode h2 {
    color: #087e8b;
}

h3 {
    font-size: clamp(17px, 2.5vw, 21px);
    color: var(--text-main);
}

p, li, small, label {
    color: inherit;
}

/* BOTONES */

button {
    border: 0;
    border-radius: 9px;
    padding: 14px 18px;
    margin: 7px 0;
    cursor: pointer;
    font-size: 15px;
    font-weight: bold;
    transition: .2s;
    max-width: 100%;
    min-height: 45px;
}

button:hover:not(:disabled) {
    opacity: .9;
    transform: translateY(-2px);
}

button:focus-visible,
input:focus-visible {
    outline: 3px solid var(--accent-bright);
    outline-offset: 3px;
}

.primary {
    background: var(--accent);
    color: white;
    width: 100%;
}

/* OPCIONES */

.option {
    display: block;
    width: 100%;
    background: var(--option-bg);
    color: var(--text-main);
    text-align: left;
    border: 2px solid var(--option-border);
    padding: 16px;
    line-height: 1.5;
}

.option:disabled {
    cursor: default;
    opacity: .72;
}

.option.correct {
    background: var(--good-bg);
    border-color: var(--good-border);
    color: var(--good-text);
    opacity: 1;
}

.option.wrong {
    background: var(--bad-bg);
    border-color: var(--bad-border);
    color: var(--bad-text);
    opacity: 1;
}

/* DIFICULTADES */

.difficulty {
    text-align: left;
    padding: 18px;
    margin: 12px 0;
    border: 2px solid var(--option-border);
    border-radius: 12px;
    width: 100%;
    background: var(--option-bg);
    color: var(--text-main);
    line-height: 1.5;
}

.difficulty strong {
    display: block;
    font-size: 18px;
    margin-bottom: 6px;
}

.easy {
    border-left: 6px solid #16a085;
}

.medium {
    border-left: 6px solid #e5a000;
}

.hard {
    border-left: 6px solid #d9534f;
}

/* ESTADÍSTICAS */

.stats {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    background: #09131e;
    border: 1px solid rgba(148, 184, 212, 0.16);
    color: white;
    padding: 16px;
    border-radius: 10px;
    margin-bottom: 20px;
}

body.light-mode .stats {
    background: #12334b;
    border: none;
}

/* BARRA DE PROGRESO */

.progress {
    height: 12px;
    background: #1a2f44;
    border-radius: 20px;
    overflow: hidden;
    margin: 15px 0;
}

body.light-mode .progress {
    background: #dce5eb;
}

.bar {
    height: 100%;
    background: var(--accent-bright);
    width: 0%;
    transition: .3s;
}

body.light-mode .bar {
    background: #16a085;
}

/* MENSAJES Y EXPLICACIÓN DEBAJO DE OPCIONES */

.info {
    background: var(--info-bg);
    border: 1px solid rgba(28, 202, 216, 0.22);
    padding: 15px;
    border-radius: 9px;
    margin: 15px 0;
    line-height: 1.6;
}

.explanation-box {
    display: none;
    padding: 16px 18px;
    border-radius: 12px;
    margin-top: 16px;
    line-height: 1.6;
    font-size: 15px;
}

.explanation-box.show {
    display: block;
}

.explanation-box.good {
    background: var(--good-bg);
    border-left: 6px solid var(--good-border);
    color: var(--good-text);
}

.explanation-box.bad {
    background: var(--bad-bg);
    border-left: 6px solid var(--bad-border);
    color: var(--bad-text);
}

/* ANIMACIÓN A PANTALLA COMPLETA (OVERLAY) */

.fullscreen-fx {
    position: fixed;
    inset: 0;
    z-index: 9999;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 24px;
    text-align: center;
    backdrop-filter: blur(6px);
}

.fullscreen-fx.active {
    display: flex;
}

.fullscreen-fx.good-fx {
    background: radial-gradient(circle at center, rgba(16, 138, 114, 0.94), rgba(8, 22, 36, 0.97));
    color: #ffffff;
    animation: overlayFade 1.65s ease forwards;
}

.fullscreen-fx.bad-fx {
    background: radial-gradient(circle at center, rgba(165, 36, 36, 0.94), rgba(18, 10, 16, 0.97));
    color: #ffffff;
    animation: overlayShakeFade 1.75s ease forwards;
}

.fx-content {
    max-width: 640px;
    width: 100%;
    padding: 28px 20px;
}

.fx-faces {
    font-size: clamp(54px, 12vw, 96px);
    line-height: 1.1;
    margin-bottom: 14px;
}

.fullscreen-fx.good-fx .fx-faces {
    animation: bigJump 0.7s ease infinite alternate;
}

.fullscreen-fx.bad-fx .fx-faces {
    animation: bigCryWave 0.85s ease-in-out infinite;
}

.fx-points {
    font-size: clamp(46px, 11vw, 88px);
    font-weight: 900;
    letter-spacing: -1px;
    line-height: 1.05;
    text-shadow: 0 8px 25px rgba(0, 0, 0, 0.45);
    animation: pointsPop 0.55s cubic-bezier(0.22, 1.35, 0.36, 1);
}

.fx-title {
    font-size: clamp(26px, 5vw, 44px);
    font-weight: 800;
    margin-top: 10px;
    text-shadow: 0 4px 16px rgba(0, 0, 0, 0.4);
}

.fx-sub {
    font-size: clamp(16px, 3vw, 22px);
    margin-top: 10px;
    opacity: 0.95;
}

@keyframes pointsPop {
    0% {
        opacity: 0;
        transform: scale(0.3) rotate(-6deg);
    }
    70% {
        opacity: 1;
        transform: scale(1.14) rotate(2deg);
    }
    100% {
        opacity: 1;
        transform: scale(1) rotate(0deg);
    }
}

@keyframes bigJump {
    0% { transform: translateY(0) scale(1); }
    100% { transform: translateY(-16px) scale(1.08); }
}

@keyframes bigCryWave {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    25% { transform: translateY(6px) rotate(-4deg); }
    75% { transform: translateY(6px) rotate(4deg); }
}

@keyframes overlayFade {
    0% { opacity: 0; }
    12% { opacity: 1; }
    78% { opacity: 1; }
    100% { opacity: 0; }
}

@keyframes overlayShakeFade {
    0% { opacity: 0; transform: translateX(0); }
    10% { opacity: 1; transform: translateX(-12px); }
    20% { transform: translateX(12px); }
    30% { transform: translateX(-8px); }
    40% { transform: translateX(8px); }
    78% { opacity: 1; transform: translateX(0); }
    100% { opacity: 0; transform: translateX(0); }
}

/* CAMPO DE NOMBRE */

input {
    width: 100%;
    padding: 14px;
    margin-top: 10px;
    background: var(--input-bg);
    color: var(--text-main);
    border: 1px solid var(--input-border);
    border-radius: 8px;
    font-size: 16px;
}

input::placeholder {
    color: var(--text-muted);
}

/* RANKING */

#ranking {
    width: 100%;
}

#ranking table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 15px;
}

#ranking th {
    background: #09131e;
    color: white;
    padding: 12px 8px;
}

body.light-mode #ranking th {
    background: #12334b;
}

#ranking td {
    padding: 12px 8px;
    text-align: center;
    border-bottom: 1px solid var(--option-border);
    overflow-wrap: anywhere;
}

#ranking tr:nth-child(even) {
    background: var(--row-alt);
}

.hidden {
    display: none !important;
}

/* PIE DE PÁGINA */

footer {
    text-align: center;
    padding: 20px;
    color: var(--text-muted);
    font-size: 13px;
}

/* TABLETS */

@media (max-width: 768px) {
    body::before {
        background-size:
            100% 100%,
            100% 100%,
            30px 30px,
            30px 30px,
            80px 100%;
    }

    .container {
        width: calc(100% - 28px);
        margin: 20px auto;
    }

    header {
        padding: 24px 15px;
    }

    .stats {
        justify-content: center;
        text-align: center;
    }

    .stats span {
        flex: 1 1 120px;
    }
}

/* CELULARES */

@media (max-width: 480px) {
    body {
        font-size: 14px;
    }

    body::before {
        background-size:
            100% 100%,
            100% 100%,
            24px 24px,
            24px 24px,
            64px 100%;
    }

    header {
        padding: 22px 12px;
    }

    header h1 {
        font-size: 22px;
        line-height: 1.3;
    }

    header p {
        font-size: 13px;
    }

    .container {
        width: calc(100% - 20px);
        margin: 14px auto;
    }

    .card {
        padding: 17px;
        border-radius: 12px;
    }

    h2 {
        font-size: 20px;
    }

    h3 {
        font-size: 17px;
    }

    .stats {
        padding: 12px 8px;
        gap: 8px;
        font-size: 12px;
    }

    .stats span {
        flex: 1 1 40%;
    }

    button:not(.pill-btn) {
        width: 100%;
        padding: 14px 12px;
        font-size: 14px;
        min-height: 48px;
    }

    .difficulty {
        padding: 15px;
    }

    .option {
        padding: 14px;
        font-size: 14px;
    }

    .info,
    .explanation-box {
        font-size: 14px;
    }

    #ranking {
        overflow-x: auto;
    }

    #ranking table {
        min-width: 350px;
    }

    #ranking th,
    #ranking td {
        padding: 10px 6px;
        font-size: 12px;
    }

    footer {
        padding: 15px 10px;
    }
}
</style>
</head>

<body>

<!-- ANIMACIÓN DE RESPUESTA A PANTALLA COMPLETA -->
<div id="fullscreenFx" class="fullscreen-fx" onclick="closeFullscreenFx()">
    <div class="fx-content">
        <div class="fx-faces" id="fxFaces"></div>
        <div class="fx-points" id="fxPoints"></div>
        <div class="fx-title" id="fxTitle"></div>
        <div class="fx-sub" id="fxSub"></div>
    </div>
</div>

<header>
    <h1>🏢 ADMINISTRADOR EN ACCIÓN</h1>
    <p>Misión: Sistemas Integrados de Gestión</p>
    <div class="top-controls">
        <button class="pill-btn" id="musicToggle" onclick="toggleMusic()">🔇 Activar Música</button>
        <button class="pill-btn" id="themeToggle" onclick="toggleTheme()">☀️ Modo Claro</button>
    </div>
</header>

<div class="container">

    <div class="stats">
        <span>⭐ Puntos: <b id="points">0</b></span>
        <span>📋 Misión: <b id="mission">Inicio</b></span>
        <span>🎯 <b id="levelName">Sin seleccionar</b></span>
    </div>

    <div class="progress">
        <div class="bar" id="bar"></div>
    </div>

    <!-- INICIO -->

    <section class="card" id="start">

        <h2>¡Bienvenido, administrador!</h2>

        <p>
            Has sido contratado por <b>TecnoGestión S.A.S.</b>,
            una empresa que necesita mejorar su organización
            y sus procesos administrativos.
        </p>

        <div class="info">
            <b>Tu objetivo:</b>
            <ul>
                <li>Organizar los procesos de la empresa.</li>
                <li>Comprender los Sistemas Integrados de Gestión.</li>
                <li>Seleccionar instrumentos técnicos.</li>
                <li>Resolver situaciones empresariales.</li>
                <li>Competir por el primer puesto del ranking.</li>
            </ul>
        </div>

        <label for="playerName"><b>👤 Nombre del jugador:</b></label>

        <input
            id="playerName"
            type="text"
            placeholder="Escribe tu nombre..."
            maxlength="25"
            autocomplete="name"
        >

        <button class="primary" onclick="showDifficulty()">
            🚀 Comenzar aventura
        </button>

    </section>

    <!-- DIFICULTAD -->

    <section class="card hidden" id="difficulty">

        <h2>🎯 Selecciona tu dificultad</h2>

        <p>Elige el nivel con el que deseas administrar TecnoGestión.</p>

        <button class="difficulty easy" onclick="selectDifficulty('basico')">
            <strong>🟢 BÁSICO</strong>
            Aprendiz administrativo
            <br>
            <small>Conceptos fundamentales y preguntas sencillas.</small>
            <br>
            <small>17 preguntas.</small>
        </button>

        <button class="difficulty medium" onclick="selectDifficulty('intermedio')">
            <strong>🟡 INTERMEDIO</strong>
            Administrador en formación
            <br>
            <small>Análisis de situaciones y aplicación de conocimientos.</small>
            <br>
            <small>27 preguntas.</small>
        </button>

        <button class="difficulty hard" onclick="selectDifficulty('avanzado')">
            <strong>🔴 AVANZADO</strong>
            Director empresarial
            <br>
            <small>Casos empresariales y toma de decisiones.</small>
            <br>
            <small>37 preguntas.</small>
        </button>

    </section>

    <!-- JUEGO -->

    <section class="card hidden" id="game">

        <h2 id="missionTitle"></h2>

        <p id="description"></p>

        <h3 id="question"></h3>

        <div id="options"></div>

        <div id="explanation" class="explanation-box"></div>

        <button class="primary hidden" id="next" onclick="nextQuestion()">
            Continuar ➜
        </button>

    </section>

    <!-- RESULTADOS -->

    <section class="card hidden" id="results">

        <h2>🏆 ¡Misión completada!</h2>

        <h3 id="playerResult"></h3>

        <h3 id="finalPoints"></h3>

        <h2 id="grade"></h2>

        <p id="resultMessage"></p>

        <div class="info">
            <b>¡Tu resultado ha sido registrado!</b>
            <p>Consulta tu posición en la clasificación de jugadores.</p>
        </div>

        <h2>🏆 RANKING DE JUGADORES</h2>

        <div id="ranking"></div>

        <button class="primary" onclick="location.reload()">
            🔄 Volver a jugar
        </button>

    </section>

</div>

<footer>
    Juego educativo de Administración | TecnoGestión S.A.S.
</footer>

<script>

// =====================================
// TEMA OSCURO / CLARO
// =====================================

function toggleTheme() {
    const isLight = document.body.classList.toggle("light-mode");
    const btn = document.getElementById("themeToggle");
    btn.textContent = isLight ? "🌙 Modo Oscuro" : "☀️ Modo Claro";
}

// =====================================
// SINTETIZADOR MUSICAL Y EFECTOS DE SONIDO
// =====================================

let audioCtx = null;
let musicPlaying = false;
let musicInterval = null;
let stepIndex = 0;
let fxTimeout = null;

const N = {
    C4: 261.63, Cs4: 277.18, D4: 293.66, Ds4: 311.13, E4: 329.63, F4: 349.23,
    Fs4: 369.99, G4: 392.00, Gs4: 415.30, A4: 440.00, As4: 466.16, B4: 493.88,
    C5: 523.25, Cs5: 554.37, D5: 587.33, Ds5: 622.25, E5: 659.25, F5: 698.46,
    G5: 783.99, A5: 880.00,
    C3: 130.81, G2: 98.00, F3: 174.61, G3: 196.00, A2: 110.00, D3: 146.83
};

const melodySequence = [
    [N.E5, N.C3], [N.Ds5, 0],   [N.E5, N.G3], [N.C5, 0],
    [N.D5, N.G2], [N.Cs5, 0],   [N.D5, N.G3], [N.B4, 0],
    [N.C5, N.C3], [N.G4, 0],    [N.E4, N.E4], [N.G4, 0],
    [N.A4, N.F3], [N.C5, 0],    [N.B4, N.G3], [N.G4, 0],

    [N.E5, N.C3], [N.Ds5, 0],   [N.E5, N.G3], [N.G5, 0],
    [N.F5, N.F3], [N.E5, 0],    [N.D5, N.A2], [N.C5, 0],
    [N.B4, N.G2], [N.D5, 0],    [N.G4, N.G3], [N.B4, 0],
    [N.C5, N.C3], [0, 0],       [N.C5, N.G2], [0, 0]
];

function ensureAudioContext() {
    if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    }
    if (audioCtx.state === "suspended") {
        audioCtx.resume();
    }
}

function playTone(freq, duration, type, volume, slideToFreq = null) {
    if (!audioCtx || !freq) return;
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
    if (slideToFreq) {
        osc.frequency.exponentialRampToValueAtTime(slideToFreq, audioCtx.currentTime + duration);
    }

    gain.gain.setValueAtTime(volume, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);

    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start();
    osc.stop(audioCtx.currentTime + duration);
}

function startMusic() {
    ensureAudioContext();
    if (musicPlaying) return;

    musicPlaying = true;
    document.getElementById("musicToggle").textContent = "🔊 Música: ON";

    musicInterval = setInterval(() => {
        const [melody, bass] = melodySequence[stepIndex];
        if (melody) playTone(melody, 0.16, "triangle", 0.08);
        if (bass) playTone(bass, 0.22, "square", 0.03);
        stepIndex = (stepIndex + 1) % melodySequence.length;
    }, 185);
}

function stopMusic() {
    musicPlaying = false;
    clearInterval(musicInterval);
    document.getElementById("musicToggle").textContent = "🔇 Música: OFF";
}

function toggleMusic() {
    if (musicPlaying) {
        stopMusic();
    } else {
        startMusic();
    }
}

function playSfx(isCorrect) {
    ensureAudioContext();
    if (isCorrect) {
        playTone(523.25, 0.12, "triangle", 0.14);
        setTimeout(() => playTone(659.25, 0.12, "triangle", 0.14), 90);
        setTimeout(() => playTone(783.99, 0.14, "triangle", 0.15), 180);
        setTimeout(() => playTone(1046.50, 0.28, "sine", 0.16), 270);
    } else {
        playTone(235, 0.18, "sine", 0.075, 175);
        setTimeout(() => playTone(165, 0.26, "triangle", 0.065, 120), 160);
    }
}

function triggerFullscreenFx(isCorrect, correctAnswerText, explanationText) {
    const fx = document.getElementById("fullscreenFx");
    const fxFaces = document.getElementById("fxFaces");
    const fxPoints = document.getElementById("fxPoints");
    const fxTitle = document.getElementById("fxTitle");
    const fxSub = document.getElementById("fxSub");

    clearTimeout(fxTimeout);
    fx.className = "fullscreen-fx";
    void fx.offsetWidth;

    if (isCorrect) {
        fx.classList.add("good-fx", "active");
        fxFaces.textContent = "😄🎉🥳";
        fxPoints.textContent = "+10 PUNTOS";
        fxTitle.textContent = "¡BIEN HECHO!";
        fxSub.textContent = "Excelente decisión administrativa";
    } else {
        fx.classList.add("bad-fx", "active");
        fxFaces.textContent = "😭💧😢";
        fxPoints.textContent = "+0 PUNTOS";
        fxTitle.textContent = "¡VUELVE A INTENTARLO!";
        fxSub.textContent = "Inténtalo más tarde · Correcta: " + correctAnswerText;
    }

    const expBox = document.getElementById("explanation");
    expBox.className = "explanation-box show " + (isCorrect ? "good" : "bad");
    expBox.innerHTML = isCorrect
        ? "<b>✅ ¡Bien hecho! (+10 puntos):</b> " + explanationText
        : "<b>❌ Vuelve a intentarlo:</b> La respuesta correcta era <b>" + correctAnswerText + "</b>. " + explanationText;

    fxTimeout = setTimeout(() => {
        closeFullscreenFx();
    }, 1650);
}

function closeFullscreenFx() {
    clearTimeout(fxTimeout);
    const fx = document.getElementById("fullscreenFx");
    fx.classList.remove("active", "good-fx", "bad-fx");
}

// =====================================
// BANCO DE PREGUNTAS
// =====================================

const missions = [

{
title:"MISIÓN 1: ORGANIZACIÓN EMPRESARIAL",
description:"Conoce cómo funciona la empresa y organiza sus actividades.",

basic:[
["¿Cuál es la principal función de la administración?",
["Organizar, planear, dirigir y controlar recursos.","Solamente vender productos.","Realizar trabajos de oficina."],0,
"La administración permite planear, organizar, dirigir y controlar los recursos."],

["La empresa tiene problemas porque sus empleados no conocen sus funciones. ¿Qué instrumento ayudaría?",
["Una factura.","Un organigrama.","Una publicidad."],1,
"El organigrama representa gráficamente la estructura de la empresa."],

["¿Qué se debe hacer antes de ejecutar un proyecto?",
["Planificar actividades y establecer objetivos.","Comprar productos sin planificación.","Contratar personal sin definir funciones."],0,
"La planeación permite establecer objetivos, recursos y responsables."]
],

intermediate:[
["Dos departamentos realizan la misma actividad sin coordinación. ¿Qué debería hacer el administrador?",
["Permitir que dupliquen esfuerzos.","Definir responsabilidades y coordinar los procesos.","Eliminar ambos departamentos."],1,
"La coordinación evita duplicidad de tareas y mejora el uso de recursos."],

["¿Qué herramienta permite asignar responsables y fechas a las actividades?",
["Cronograma de actividades.","Factura de compra.","Catálogo de productos."],0,
"El cronograma organiza las actividades, responsables y tiempos."]
],

advanced:[
["Una empresa presenta retrasos en tres departamentos. ¿Cuál es la primera acción recomendable?",
["Despedir inmediatamente a los responsables.","Analizar los procesos e identificar las causas.","Aumentar jornadas sin evaluación."],1,
"El diagnóstico permite comprender las causas antes de tomar decisiones."],

["La dirección desea medir el cumplimiento de sus objetivos. ¿Qué debería establecer?",
["Indicadores, metas y responsables.","Únicamente reuniones informales.","Publicidad para la empresa."],0,
"Los indicadores y metas permiten evaluar el desempeño organizacional."]
]
},

{
title:"MISIÓN 2: SISTEMAS INTEGRADOS DE GESTIÓN",
description:"Mejora la calidad, el medio ambiente y la seguridad laboral.",

basic:[
["¿Qué significa SIG?",
["Sistema Interno General.","Sistemas Integrados de Gestión.","Servicio de Información Global."],1,
"Los SIG articulan diferentes sistemas de gestión dentro de una organización."],

["¿Qué norma está relacionada con la gestión de calidad?",
["ISO 9001.","ISO 14001.","ISO 45001."],0,
"ISO 9001 establece requisitos para un sistema de gestión de calidad."],

["¿Qué norma orienta la gestión ambiental?",
["ISO 9001.","ISO 45001.","ISO 14001."],2,
"ISO 14001 establece requisitos para un sistema de gestión ambiental."],

["¿Qué norma se relaciona con la seguridad y salud en el trabajo?",
["ISO 9001.","ISO 45001.","ISO 14001."],1,
"ISO 45001 ayuda a gestionar los riesgos de seguridad y salud laboral."]
],

intermediate:[
["¿Cuál es una ventaja de integrar varios sistemas de gestión?",
["Duplicar todos los documentos.","Coordinar procesos y evitar esfuerzos duplicados.","Eliminar responsabilidades."],1,
"La integración facilita la coordinación y optimización de procesos."],

["Una empresa quiere mejorar la satisfacción de sus clientes. ¿Qué aspecto debe fortalecer?",
["La gestión de calidad.","La decoración exclusivamente.","La publicidad sin control de calidad."],0,
"La gestión de calidad busca cumplir requisitos y mejorar la satisfacción del cliente."]
],

advanced:[
["Una auditoría encuentra problemas de calidad y seguridad laboral. ¿Qué decisión es más adecuada?",
["Ignorar los hallazgos.","Analizar las causas y establecer acciones coordinadas.","Eliminar registros."],1,
"La integración permite coordinar acciones correctivas y de mejora."],

["¿Qué ciclo se utiliza para impulsar la mejora continua?",
["Planear, hacer, verificar y actuar.","Comprar, vender, almacenar y cerrar.","Contratar y despedir."],0,
"El ciclo PHVA permite planificar, ejecutar, evaluar y mejorar."]
]
},

{
title:"MISIÓN 3: INSTRUMENTOS TÉCNICOS",
description:"Selecciona documentos para organizar y controlar las actividades.",

basic:[
["La empresa necesita establecer los pasos para realizar una actividad. ¿Qué documento debe crear?",
["Un procedimiento.","Una factura.","Un anuncio."],0,
"Un procedimiento describe cómo se debe realizar una actividad."],

["¿Para qué sirve una lista de chequeo?",
["Registrar ventas exclusivamente.","Verificar el cumplimiento de requisitos.","Diseñar publicidad."],1,
"La lista de chequeo permite verificar actividades y requisitos."],

["La empresa necesita registrar las inspecciones. ¿Qué instrumento utilizaría?",
["Un formato de inspección.","Un logotipo.","Un folleto comercial."],0,
"Los formatos permiten registrar información y dejar evidencia."],

["¿Qué instrumento representa gráficamente las etapas de un proceso?",
["Un contrato.","Un diagrama de flujo.","Una factura."],1,
"El diagrama de flujo representa los pasos y decisiones de un proceso."]
],

intermediate:[
["¿Qué elementos básicos debería contener un procedimiento?",
["Objetivo, alcance, responsables y actividades.","Únicamente el nombre de la empresa.","Fotografías sin explicaciones."],0,
"Un procedimiento debe explicar su propósito, alcance y forma de ejecución."],

["¿Para qué sirve una matriz de riesgos?",
["Para identificar y evaluar riesgos.","Para calcular ventas.","Para diseñar el logotipo."],0,
"La matriz permite identificar, valorar y priorizar riesgos."]
],

advanced:[
["Al elaborar un procedimiento, se identifica que no tiene responsables definidos. ¿Qué se debe hacer?",
["Publicarlo sin modificaciones.","Asignar responsables y funciones antes de aprobarlo.","Eliminar el procedimiento."],1,
"La asignación de responsabilidades facilita el control de las actividades."],

["¿Qué información es fundamental para controlar las versiones de un documento técnico?",
["Código, versión, fecha y aprobación.","Solamente el color.","El nombre de quien lo imprimió."],0,
"El control documental permite identificar y mantener actualizada la información."]
]
},

{
title:"MISIÓN 4: SOLUCIÓN DE PROBLEMAS",
description:"La empresa presenta dificultades. Debes tomar decisiones administrativas.",

basic:[
["Varios clientes se quejan por productos defectuosos. ¿Qué debería hacer la empresa?",
["Ignorar las quejas.","Identificar las causas y establecer acciones de mejora.","Dejar de atender a los clientes."],1,
"Se deben analizar las causas y aplicar acciones para mejorar la calidad."],

["Un trabajador no cuenta con elementos de protección adecuados. ¿Qué debe hacer el administrador?",
["Permitir que continúe trabajando.","Ignorar la situación.","Gestionar los elementos de protección y controlar el riesgo."],2,
"La seguridad laboral busca prevenir lesiones y enfermedades."],

["La empresa genera demasiados residuos. ¿Qué acción es adecuada?",
["Implementar medidas de separación y manejo de residuos.","Arrojarlos en cualquier lugar.","Aumentar la producción de residuos."],0,
"La gestión ambiental busca prevenir y reducir los impactos ambientales."]
],

intermediate:[
["Un proceso no está cumpliendo sus tiempos. ¿Qué debería revisar el administrador?",
["Los registros, actividades y tiempos del proceso.","Únicamente los uniformes.","La publicidad."],0,
"Revisar los registros permite identificar dónde se producen los retrasos."],

["Varios empleados desconocen un procedimiento. ¿Qué acción es apropiada?",
["Ocultar el documento.","Realizar capacitación y verificar su comprensión.","Eliminar las instrucciones."],1,
"La capacitación ayuda a asegurar que los trabajadores conozcan sus responsabilidades."]
],

advanced:[
["La empresa registra accidentes laborales repetitivos. ¿Qué decisión es más adecuada?",
["Esperar otro accidente.","Investigar causas, evaluar riesgos y establecer controles.","Eliminar los registros."],1,
"La investigación y el control de riesgos permiten prevenir nuevos accidentes."],

["Un indicador de calidad incumple su meta durante tres meses. ¿Qué debe hacer la dirección?",
["Modificar el resultado.","Analizar tendencias, causas y eficacia de las acciones.","Dejar de medir."],1,
"Evaluar tendencias permite tomar decisiones basadas en evidencia."]
]
},

{
title:"MISIÓN 5: EVALUACIÓN FINAL",
description:"Último desafío. Demuestra tus conocimientos como administrador.",

basic:[
["¿Cuál es el objetivo principal de integrar los sistemas de gestión?",
["Tener más documentos sin utilidad.","Coordinar la gestión de calidad, ambiente y seguridad.","Eliminar los procesos."],1,
"La integración permite coordinar diferentes aspectos de la gestión."],

["¿Qué es un indicador de gestión?",
["Una medida para evaluar el desempeño de un proceso.","Un documento publicitario.","Una lista de empleados."],0,
"Los indicadores permiten medir y evaluar el desempeño."],

["¿Qué se debe hacer para mejorar continuamente una empresa?",
["Mantener siempre los mismos métodos.","Evitar evaluar resultados.","Evaluar, identificar oportunidades y aplicar mejoras."],2,
"La mejora continua permite revisar resultados y optimizar procesos."]
],

intermediate:[
["¿Qué evidencia permite demostrar que una actividad fue realizada?",
["Un registro debidamente diligenciado.","Una conversación sin registro.","Una promesa verbal."],0,
"Los registros proporcionan evidencia de las actividades realizadas."],

["¿Para qué sirve una auditoría interna?",
["Evaluar el cumplimiento de requisitos y procesos.","Eliminar procedimientos.","Reemplazar la planeación."],0,
"La auditoría permite evaluar el funcionamiento del sistema de gestión."]
],

advanced:[
["La dirección quiere comprobar si sus acciones correctivas funcionaron. ¿Qué debe realizar?",
["Cerrar las acciones sin revisar.","Verificar la eficacia de las acciones implementadas.","Eliminar los indicadores."],1,
"Verificar la eficacia permite confirmar que las causas del problema fueron tratadas."],

["¿Cuál es la mejor forma de mantener un sistema integrado de gestión?",
["Actualizar documentos, evaluar resultados y promover la mejora continua.","Realizar una auditoría una sola vez.","Evitar la participación de los trabajadores."],0,
"Un sistema integrado requiere seguimiento, actualización, participación y mejora permanente."]
]
}
];

// =====================================
// VARIABLES DEL JUEGO
// =====================================

let playerName = "";
let difficulty = "";
let missionIndex = 0;
let questionIndex = 0;
let points = 0;
let answered = false;
let totalQuestions = 0;
let currentShuffledOptions = [];

const difficultyNames = {
    basico: "BÁSICO",
    intermedio: "INTERMEDIO",
    avanzado: "AVANZADO"
};

document.getElementById("playerName").addEventListener("keypress", function (e) {
    if (e.key === "Enter") {
        showDifficulty();
    }
});

// =====================================
// OBTENER PREGUNTAS POR DIFICULTAD
// =====================================

function getQuestions(index) {
    const mission = missions[index];
    let questions = [...mission.basic];

    if (difficulty === "intermedio" || difficulty === "avanzado") {
        questions = questions.concat(mission.intermediate);
    }

    if (difficulty === "avanzado") {
        questions = questions.concat(mission.advanced);
    }

    return questions;
}

// =====================================
// REGISTRO DEL JUGADOR
// =====================================

function showDifficulty() {
    const name = document.getElementById("playerName").value.trim();

    if (name.length < 2) {
        alert("Por favor, escribe tu nombre para jugar.");
        return;
    }

    playerName = name;
    startMusic();

    document.getElementById("start").classList.add("hidden");
    document.getElementById("difficulty").classList.remove("hidden");
}

// =====================================
// SELECCIONAR DIFICULTAD
// =====================================

function selectDifficulty(level) {
    difficulty = level;
    missionIndex = 0;
    questionIndex = 0;
    points = 0;
    totalQuestions = 0;

    for (let i = 0; i < missions.length; i++) {
        totalQuestions += getQuestions(i).length;
    }

    document.getElementById("levelName").textContent = difficultyNames[level];
    document.getElementById("points").textContent = 0;

    document.getElementById("difficulty").classList.add("hidden");
    document.getElementById("game").classList.remove("hidden");

    showQuestion();
}

// =====================================
// MOSTRAR PREGUNTAS (CON OPCIONES MEZCLADAS)
// =====================================

function showQuestion() {
    const mission = missions[missionIndex];
    const questions = getQuestions(missionIndex);
    const q = questions[questionIndex];

    answered = false;
    closeFullscreenFx();

    document.getElementById("mission").textContent = (missionIndex + 1) + " / 5";
    document.getElementById("missionTitle").textContent = mission.title;
    document.getElementById("description").textContent = mission.description;
    document.getElementById("question").textContent = q[0];

    document.getElementById("explanation").className = "explanation-box";
    document.getElementById("next").classList.add("hidden");

    currentShuffledOptions = q[1].map((text, idx) => ({
        text: text,
        isCorrect: idx === q[2]
    }));

    for (let i = currentShuffledOptions.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [currentShuffledOptions[i], currentShuffledOptions[j]] =
            [currentShuffledOptions[j], currentShuffledOptions[i]];
    }

    const options = document.getElementById("options");
    options.innerHTML = "";

    currentShuffledOptions.forEach((opt, index) => {
        const btn = document.createElement("button");
        btn.className = "option";
        btn.textContent = opt.text;
        btn.onclick = () => checkAnswer(index);
        options.appendChild(btn);
    });

    updateProgress();
}

// =====================================
// COMPROBAR RESPUESTAS
// =====================================

function checkAnswer(index) {
    if (answered) return;
    answered = true;

    const q = getQuestions(missionIndex)[questionIndex];
    const optionButtons = document.querySelectorAll(".option");
    const selectedOption = currentShuffledOptions[index];
    const correctIndex = currentShuffledOptions.findIndex(o => o.isCorrect);
    const correctText = currentShuffledOptions[correctIndex].text;

    if (selectedOption.isCorrect) {
        points += 10;
        optionButtons[index].classList.add("correct");
        playSfx(true);
        triggerFullscreenFx(true, correctText, q[3]);
    } else {
        optionButtons[index].classList.add("wrong");
        optionButtons[correctIndex].classList.add("correct");
        playSfx(false);
        triggerFullscreenFx(false, correctText, q[3]);
    }

    document.getElementById("points").textContent = points;
    document.getElementById("next").classList.remove("hidden");

    optionButtons.forEach(btn => {
        btn.disabled = true;
    });
}

// =====================================
// SIGUIENTE PREGUNTA
// =====================================

function nextQuestion() {
    questionIndex++;

    if (questionIndex >= getQuestions(missionIndex).length) {
        missionIndex++;
        questionIndex = 0;
    }

    if (missionIndex >= missions.length) {
        finishGame();
    } else {
        showQuestion();
    }
}

// =====================================
// ACTUALIZAR PROGRESO
// =====================================

function updateProgress() {
    let completed = 0;

    for (let i = 0; i < missionIndex; i++) {
        completed += getQuestions(i).length;
    }

    completed += questionIndex;

    document.getElementById("bar").style.width =
        (completed / totalQuestions * 100) + "%";
}

// =====================================
// GUARDAR Y ORDENAR RANKING
// =====================================

function sortScores(a, b) {
    const percA = a.total > 0 ? a.points / a.total : 0;
    const percB = b.total > 0 ? b.points / b.total : 0;
    if (percB !== percA) return percB - percA;
    return b.points - a.points;
}

function saveRanking() {
    let scores = [];

    try {
        scores = JSON.parse(localStorage.getItem("rankingSIG") || "[]");
        if (!Array.isArray(scores)) {
            scores = [];
        }
    } catch (e) {
        scores = [];
    }

    scores.push({
        name: playerName,
        level: difficultyNames[difficulty],
        points: points,
        total: totalQuestions * 10,
        date: new Date().toLocaleDateString("es-CO"),
        timestamp: Date.now()
    });

    scores.sort(sortScores);

    localStorage.setItem(
        "rankingSIG",
        JSON.stringify(scores.slice(0, 50))
    );
}

// =====================================
// MOSTRAR RANKING
// =====================================

function showRanking() {
    const container = document.getElementById("ranking");
    let scores = [];

    try {
        scores = JSON.parse(localStorage.getItem("rankingSIG") || "[]");
        if (!Array.isArray(scores)) {
            scores = [];
        }
    } catch (e) {
        scores = [];
    }

    scores.sort(sortScores);
    container.innerHTML = "";

    if (scores.length === 0) {
        container.textContent = "Todavía no hay jugadores registrados.";
        return;
    }

    const podium = document.createElement("div");
    podium.style.textAlign = "center";
    podium.style.padding = "15px";
    podium.style.fontSize = "18px";

    const top = scores.slice(0, 3);
    const medals = ["🥇", "🥈", "🥉"];

    top.forEach((player, index) => {
        const line = document.createElement("p");
        const pct = Math.round((player.points / player.total) * 100);
        line.textContent =
            medals[index] + " " + player.name +
            " - " + player.points + " pts (" + pct + "%)";
        podium.appendChild(line);
    });

    container.appendChild(podium);

    const table = document.createElement("table");
    const head = document.createElement("tr");

    ["Posición", "Jugador", "Nivel", "Puntos"].forEach(value => {
        const th = document.createElement("th");
        th.textContent = value;
        head.appendChild(th);
    });

    table.appendChild(head);

    scores.forEach((player, index) => {
        const row = document.createElement("tr");
        const pct = Math.round((player.points / player.total) * 100);

        const values = [
            index + 1,
            player.name,
            player.level,
            player.points + " / " + player.total + " (" + pct + "%)"
        ];

        values.forEach(value => {
            const td = document.createElement("td");
            td.textContent = value;
            row.appendChild(td);
        });

        table.appendChild(row);
    });

    container.appendChild(table);

    const note = document.createElement("p");
    note.style.fontSize = "12px";
    note.style.color = "var(--text-muted)";
    note.textContent =
        "Se muestran los mejores 50 resultados guardados en este navegador.";

    container.appendChild(note);
}

// =====================================
// RESULTADOS FINALES
// =====================================

function finishGame() {
    document.getElementById("game").classList.add("hidden");
    document.getElementById("results").classList.remove("hidden");

    document.getElementById("bar").style.width = "100%";

    saveRanking();

    const percentage = (points / (totalQuestions * 10)) * 100;

    document.getElementById("playerResult").textContent =
        "👤 Jugador: " + playerName;

    document.getElementById("finalPoints").textContent =
        "⭐ Puntuación: " + points + " / " + (totalQuestions * 10);

    let grade;
    let message;

    if (percentage >= 90) {
        grade = "¡Administrador experto! 🏆";
        message = "Excelente trabajo. Demostraste un gran dominio de los conceptos.";
    } else if (percentage >= 70) {
        grade = "¡Buen trabajo! 🥇";
        message = "Tienes buenos conocimientos sobre administración y gestión.";
    } else if (percentage >= 50) {
        grade = "¡Vas por buen camino! 🥈";
        message = "Has aprendido conceptos importantes. Sigue practicando.";
    } else {
        grade = "¡Sigue aprendiendo! 📚";
        message = "Puedes volver a jugar para reforzar tus conocimientos.";
    }

    document.getElementById("grade").textContent = grade;
    document.getElementById("resultMessage").textContent = message;
    document.getElementById("mission").textContent = "Finalizada";

    showRanking();
}

</script>

</body>
</html>
