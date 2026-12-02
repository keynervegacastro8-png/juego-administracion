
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

body {
    margin: 0;
    min-height: 100vh;
    font-family: Arial, Helvetica, sans-serif;
    background: #edf2f7;
    color: #243447;
}

/* ENCABEZADO */

header {
    background: #12334b;
    color: white;
    text-align: center;
    padding: 30px 20px;
}

header h1 {
    margin: 5px 0;
    font-size: clamp(23px, 4vw, 34px);
}

header p {
    color: #c9e3ed;
    font-size: 16px;
}

/* CONTENEDOR */

.container {
    width: min(100% - 32px, 900px);
    margin: 30px auto;
}

/* TARJETAS */

.card {
    background: white;
    border-radius: 15px;
    padding: clamp(18px, 4vw, 30px);
    box-shadow: 0 4px 15px #00000012;
    margin-bottom: 20px;
    overflow-wrap: anywhere;
}

h2 {
    color: #087e8b;
    font-size: clamp(20px, 3vw, 27px);
}

h3 {
    font-size: clamp(17px, 2.5vw, 21px);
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

button:hover {
    opacity: .85;
    transform: translateY(-2px);
}

button:focus-visible,
input:focus-visible {
    outline: 3px solid #16a085;
    outline-offset: 3px;
}

.primary {
    background: #087e8b;
    color: white;
    width: 100%;
}

/* OPCIONES */

.option {
    display: block;
    width: 100%;
    background: #edf4f7;
    color: #243447;
    text-align: left;
    border: 1px solid #d5e2e9;
    padding: 16px;
    line-height: 1.5;
}

.option:disabled {
    cursor: default;
    opacity: .7;
}

/* DIFICULTADES */

.difficulty {
    text-align: left;
    padding: 18px;
    margin: 12px 0;
    border: 2px solid #e0e7ed;
    border-radius: 12px;
    width: 100%;
    background: white;
    color: #243447;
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
    background: #12334b;
    color: white;
    padding: 16px;
    border-radius: 10px;
    margin-bottom: 20px;
}

/* BARRA DE PROGRESO */

.progress {
    height: 12px;
    background: #dce5eb;
    border-radius: 20px;
    overflow: hidden;
    margin: 15px 0;
}

.bar {
    height: 100%;
    background: #16a085;
    width: 0%;
    transition: .3s;
}

/* MENSAJES */

.info {
    background: #e5f5f5;
    padding: 15px;
    border-radius: 9px;
    margin: 15px 0;
    line-height: 1.6;
}

.feedback {
    padding: 15px;
    border-radius: 9px;
    margin-top: 15px;
    line-height: 1.6;
    display: none;
}

.good {
    background: #d8f5e4;
    color: #17633a;
}

.bad {
    background: #ffe5e5;
    color: #8d2727;
}

/* CAMPO DE NOMBRE */

input {
    width: 100%;
    padding: 14px;
    margin-top: 10px;
    border: 1px solid #ccc;
    border-radius: 8px;
    font-size: 16px;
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
    background: #12334b;
    color: white;
    padding: 12px 8px;
}

#ranking td {
    padding: 12px 8px;
    text-align: center;
    border-bottom: 1px solid #ddd;
    overflow-wrap: anywhere;
}

#ranking tr:nth-child(even) {
    background: #f3f7f9;
}

.hidden {
    display: none !important;
}

/* PIE DE PÁGINA */

footer {
    text-align: center;
    padding: 20px;
    color: #687985;
    font-size: 13px;
}

/* TABLETS */

@media (max-width: 768px) {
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

    button {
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
    .feedback {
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

<header>
    <h1>🏢 ADMINISTRADOR EN ACCIÓN</h1>
    <p>Misión: Sistemas Integrados de Gestión</p>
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

        <div id="feedback" class="feedback"></div>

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

const difficultyNames = {
    basico: "BÁSICO",
    intermedio: "INTERMEDIO",
    avanzado: "AVANZADO"
};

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

    document.getElementById("levelName").textContent =
        difficultyNames[level];

    document.getElementById("points").textContent = 0;

    document.getElementById("difficulty").classList.add("hidden");
    document.getElementById("game").classList.remove("hidden");

    showQuestion();
}

// =====================================
// MOSTRAR PREGUNTAS
// =====================================

function showQuestion() {

    const mission = missions[missionIndex];
    const questions = getQuestions(missionIndex);
    const q = questions[questionIndex];

    answered = false;

    document.getElementById("mission").textContent =
        (missionIndex + 1) + " / 5";

    document.getElementById("missionTitle").textContent =
        mission.title;

    document.getElementById("description").textContent =
        mission.description;

    document.getElementById("question").textContent = q[0];

    document.getElementById("feedback").style.display = "none";
    document.getElementById("next").classList.add("hidden");

    const options = document.getElementById("options");
    options.innerHTML = "";

    q[1].forEach((answer, index) => {

        const btn = document.createElement("button");

        btn.className = "option";
        btn.textContent = answer;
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
    const feedback = document.getElementById("feedback");

    if (index === q[2]) {

        points += 10;

        feedback.className = "feedback good";
        feedback.textContent =
            "✅ ¡Excelente decisión! +10 puntos. " + q[3];

    } else {

        feedback.className = "feedback bad";
        feedback.textContent =
            "❌ Respuesta incorrecta. La respuesta correcta era: " +
            q[1][q[2]] + ". " + q[3];

    }

    feedback.style.display = "block";

    document.getElementById("points").textContent = points;

    document.getElementById("next").classList.remove("hidden");

    document.querySelectorAll(".option").forEach(btn => {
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
// GUARDAR RESULTADO EN RANKING
// =====================================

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

    scores.sort((a, b) => b.points - a.points);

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

    scores.sort((a, b) => b.points - a.points);

    container.innerHTML = "";

    if (scores.length === 0) {
        container.textContent =
            "Todavía no hay jugadores registrados.";
        return;
    }

    // PODIO

    const podium = document.createElement("div");

    podium.style.textAlign = "center";
    podium.style.padding = "15px";
    podium.style.fontSize = "18px";

    const top = scores.slice(0, 3);
    const medals = ["🥇", "🥈", "🥉"];

    top.forEach((player, index) => {

        const line = document.createElement("p");

        line.textContent =
            medals[index] + " " + player.name +
            " - " + player.points + " puntos";

        podium.appendChild(line);

    });

    container.appendChild(podium);

    // TABLA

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

        const values = [
            index + 1,
            player.name,
            player.level,
            player.points + " / " + player.total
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
    note.style.color = "#687985";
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
        message =
            "Excelente trabajo. Demostraste un gran dominio de los conceptos.";

    } else if (percentage >= 70) {

        grade = "¡Buen trabajo! 🥇";
        message =
            "Tienes buenos conocimientos sobre administración y gestión.";

    } else if (percentage >= 50) {

        grade = "¡Vas por buen camino! 🥈";
        message =
            "Has aprendido conceptos importantes. Sigue practicando.";

    } else {

        grade = "¡Sigue aprendiendo! 📚";
        message =
            "Puedes volver a jugar para reforzar tus conocimientos.";

    }

    document.getElementById("grade").textContent = grade;
    document.getElementById("resultMessage").textContent = message;
    document.getElementById("mission").textContent = "Finalizada";

    showRanking();

}

</script>

</body>
</html>




