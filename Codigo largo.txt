<!DOCTYPE html><!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>Presentación del Proyecto: Solución Habitacional Integral</title>

    <!-- Tailwind (tu proyecto ya lo usa) -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com"/>
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet"/>

    <style>
        /* ---------- Variables de color (claro/oscuro) ---------- */
        :root {
            --color-primary: #005f73;
            --color-secondary: #0a9396;
            --color-accent: #ee9b00;
            --color-background: #f8f9fa;
            --color-surface: #ffffff;
            --color-text-dark: #0b1220;
            --color-text-muted: #495057;
            --shadow-sm: 0 6px 12px rgba(10, 10, 10, 0.06);
            --shadow-lg: 0 20px 40px rgba(10, 10, 10, 0.08);
            --glass: rgba(255,255,255,0.6);
            --radius-lg: 1rem;
        }

        /* Dark mode variables */
        .dark {
            --color-primary: #8bd3c7;
            --color-secondary: #5ec7bd;
            --color-accent: #ffd166;
            --color-background: #071022;
            --color-surface: #0b1220;
            --color-text-dark: #e6eef6;
            --color-text-muted: #b6c7d7;
            --glass: rgba(10,16,25,0.5);
        }

        html, body {
            height: 100%;
            font-family: 'Inter', system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
            background-color: var(--color-background);
            color: var(--color-text-dark);
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
            line-height: 1.35;
        }

        /* ---------- Layout base ---------- */
        .app-shell {
            min-height: 100vh;
            display: grid;
            grid-template-columns: 1fr;
            align-items: start;
            gap: 1.25rem;
            padding: 1.5rem;
        }

        .card {
            background: linear-gradient(180deg, var(--glass), rgba(255,255,255,0.02));
            backdrop-filter: blur(6px);
            box-shadow: var(--shadow-lg);
            border-radius: var(--radius-lg);
        }

        /* ---------- Header fijo ---------- */
        header.app-header {
            position: sticky;
            top: 1rem;
            z-index: 60;
            display: flex;
            gap: 1rem;
            align-items: center;
            justify-content: space-between;
            padding: 0.6rem 1rem;
            border-radius: 12px;
        }
        .brand {
            display:flex;
            gap:0.75rem;
            align-items:center;
        }
        .brand h1 { font-weight: 700; font-size: 1.05rem; letter-spacing: -0.02em; margin:0;}
        .brand p { margin:0; font-size:0.825rem; color:var(--color-text-muted); }

        /* ---------- Toggle oscuro ---------- */
        .toggle {
            display:inline-flex;
            align-items:center;
            gap:0.5rem;
            cursor:pointer;
            user-select:none;
            padding:0.35rem;
            border-radius:999px;
        }
        .toggle .knob {
            width:36px;height:20px;border-radius:999px;background:linear-gradient(90deg,#cbd5e1,#e2e8f0);position:relative;
            box-shadow:var(--shadow-sm);
            transition:all .28s ease;
        }
        .toggle .knob::after {
            content:'';
            position:absolute;left:3px;top:3px;width:14px;height:14px;border-radius:50%;
            background:white;transition:all .28s ease;box-shadow:0 2px 6px rgba(16,24,40,0.15);
        }
        .dark .toggle .knob { background: linear-gradient(90deg,#0f1724,#10233a); }
        .dark .toggle .knob::after { transform: translateX(16px); background: #ffd166; }

        /* ---------- Barra de progreso superior ---------- */
        .top-progress {
            position: absolute;
            left: 0; right: 0; top: 0;
            height: 6px;
            background: linear-gradient(90deg, rgba(0,0,0,0.06), rgba(0,0,0,0.02));
            border-radius: 0 0 8px 8px;
            overflow: hidden;
            z-index: 70;
        }
        .top-progress > i {
            display:block;height:100%; width:0%;
            background: linear-gradient(90deg, var(--color-primary), var(--color-accent));
            transition: width .35s ease;
        }

        /* ---------- Presentation container (ajustada) ---------- */
        .presentation-wrap {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.25rem;
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
        }

        /* --- Presentation layout adaptativo --- */
        .presentation-grid {
            display: grid;
            grid-template-columns: 280px 1fr;
            gap: 1.25rem;
        }
        @media (max-width: 880px) {
            .presentation-grid { grid-template-columns: 1fr; }
        }

        /* Sidebar personalizado */
        aside.progress-sidebar {
            position: relative;
            padding: 1.25rem;
            border-radius: 12px;
            min-height: 480px;
            display:flex;
            flex-direction:column;
            gap:1rem;
            background: linear-gradient(180deg, var(--color-surface), rgba(255,255,255,0.02));
        }
        .progress-step {
            display:flex;
            gap:0.75rem;
            align-items:center;
            padding:0.65rem;
            border-radius:10px;
            transition: all 0.22s cubic-bezier(.2,.9,.2,1);
            color:var(--color-text-muted);
            border: 1px solid rgba(0,0,0,0.04);
            background: transparent;
            width: 100%;
        }
        .progress-step:hover { transform: translateX(6px) scale(1.01); box-shadow:var(--shadow-sm); color: var(--color-primary); }
        .progress-step.active { background: linear-gradient(90deg, rgba(0,95,115,0.12), rgba(14,165,233,0.04)); border-color: rgba(0,95,115,0.12); color: var(--color-primary); }
        .step-bullet {
            width:36px;height:36px;border-radius:999px;display:grid;place-items:center;border:1px solid rgba(0,0,0,0.05);
            background: linear-gradient(180deg, rgba(255,255,255,0.6), rgba(255,255,255,0.2));
        }

        /* Presentation (slides) */
        .presentation-card {
            padding: 1.25rem;
            border-radius: 12px;
            overflow: hidden;
            position: relative;
            min-height: 540px;
            display:flex;
            flex-direction:column;
            gap:1rem;
        }
        .presentation-container {
            position: relative;
            width: 100%;
            height: 540px;
            overflow: hidden;
        }
        .slide {
            position:absolute;
            inset:0;
            padding: 2rem;
            opacity:0;
            visibility:hidden;
            transform: translateY(10px) scale(.995);
            transition: all .45s cubic-bezier(.2,.9,.2,1);
            display:flex;
            flex-direction:column;
            justify-content:center;
            gap:0.8rem;
        }
        .slide.active {
            opacity:1; visibility:visible; transform: translateY(0) scale(1);
            z-index: 40;
        }

        /* Estilos para títulos y subtítulos afinados */
        .animated-title { font-size:1.7rem; line-height:1.05; color:var(--color-text-dark); margin:0; }
        .animated-subtitle { font-size:1.05rem; color:var(--color-text-muted); margin:0; }

        /* Card items */
        .card-item {
            background: linear-gradient(180deg, rgba(255,255,255,0.65), rgba(255,255,255,0.02));
            border-radius: 10px;
            padding: 1rem;
            box-shadow: var(--shadow-sm);
        }

        /* Tables mejorados */
        table {
            width:100%;
            border-collapse: collapse;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: var(--shadow-sm);
        }
        thead th {
            text-align:left;
            padding: 0.85rem;
            background: linear-gradient(90deg, var(--color-primary), rgba(0,0,0,0.02));
            color: white;
            font-weight:600;
            font-size:0.95rem;
        }
        tbody td {
            padding: 0.75rem;
            border-top: 1px solid rgba(0,0,0,0.04);
            color:var(--color-text-muted);
            font-size:0.95rem;
        }
        tr:hover td { background: rgba(0,0,0,0.01); }

        /* Botones refinados */
        .btn {
            display:inline-flex;align-items:center;gap:.6rem;padding:.6rem .9rem;border-radius:10px;
            border: none; cursor:pointer; font-weight:600;
            transition: transform .18s ease, box-shadow .18s ease;
        }
        .btn:active { transform: translateY(1px); }
        .btn-primary { background: var(--color-primary); color: white; box-shadow: 0 6px 18px rgba(3,37,65,0.08); }
        .btn-ghost { background: transparent; color: var(--color-text-dark); border:1px solid rgba(0,0,0,0.06); }

        /* Footer */
        footer.site-footer {
            margin-top: 1rem;
            padding: 1rem 1.25rem;
            border-radius: 12px;
            display:flex;
            justify-content:space-between;
            gap:1rem;
            align-items:center;
            background: linear-gradient(180deg, rgba(255,255,255,0.6), rgba(255,255,255,0.02));
        }
        .socials a { display:inline-flex; align-items:center; gap:.5rem; padding:.4rem .6rem; border-radius:8px; font-weight:600; color:var(--color-text-muted); text-decoration:none; }
        .socials a:hover { color:var(--color-primary); transform: translateY(-3px); }

        /* Partículas simples (fondo) */
        .particles {
            position:absolute; inset:0; pointer-events:none; z-index:5; overflow:hidden;
        }
        .particle {
            position:absolute; border-radius:50%;
            opacity:0.12; transform: translate3d(0,0,0);
            animation: floaty linear infinite;
        }
        @keyframes floaty {
            from { transform: translateY(0) scale(1); opacity:0.12; }
            50% { transform: translateY(-40px) scale(1.12); opacity:0.18; }
            to { transform: translateY(0) scale(1); opacity:0.12; }
        }

        /* Focus visibles */
        a:focus, button:focus { outline: 3px solid rgba(14,165,233,0.18); outline-offset: 2px; border-radius:8px; }

        /* Small screens tweaks */
        @media (max-width: 880px) {
            .presentation-card { min-height: 720px; }
            .presentation-container { height: 680px; }
            .slide { padding: 1rem; }
        }
    </style>
</head>
<body class="app-shell">

    <!-- Barra de progreso superior -->
    <div class="top-progress card" aria-hidden="true">
        <i id="topProgressFill"></i>
    </div>

    <!-- Header fijo con toggle dark -->
    <header class="app-header card" role="banner" aria-label="Encabezado del proyecto">
        <div class="brand" aria-hidden="false">
            <svg width="40" height="40" viewBox="0 0 24 24" fill="none" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
                <rect x="2" y="2" width="20" height="20" rx="6" fill="url(#g)"></rect>
                <defs>
                    <linearGradient id="g" x1="0" x2="1">
                        <stop offset="0" stop-color="#005f73"/>
                        <stop offset="1" stop-color="#0a9396"/>
                    </linearGradient>
                </defs>
            </svg>
            <div>
                <h1>Solución Habitacional Integral</h1>
                <p>Proyecto Renco — Presentación ejecutiva</p>
            </div>
        </div>

        <div class="flex items-center gap-3">
            <div class="text-sm text-gray-500 hidden md:block" id="currentSlideName" aria-live="polite">Inicio</div>

            <!-- Dark mode toggle -->
            <div id="darkToggle" class="toggle" role="switch" aria-checked="false" tabindex="0" title="Alternar modo oscuro">
                <div class="knob" aria-hidden="true"></div>
            </div>
        </div>
    </header>

    <!-- Contenedor principal -->
    <main class="presentation-wrap" role="main">
        <div class="presentation-grid">

            <!-- Sidebar -->
            <aside class="progress-sidebar card" aria-label="Navegación de contenido">
                <div>
                    <h3 class="font-bold text-lg text-gray-800">Contenido</h3>
                    <p class="text-sm text-gray-500">Navegación del proyecto</p>
                </div>
                <div id="progress-steps-container" class="mt-3 space-y-2" aria-hidden="false">
                    <!-- Steps inyectados por JS -->
                </div>

                <div class="mt-auto">
                    <button id="prevBtn" class="btn btn-ghost w-full mb-2" aria-label="Anterior">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" width="18" height="18" viewBox="0 0 24 24" fill="none"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7 7-7"/></svg>
                        Anterior
                    </button>

                    <button id="nextBtn" class="btn btn-primary w-full" aria-label="Siguiente">
                        Siguiente
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-2" width="18" height="18" viewBox="0 0 24 24" fill="none"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7-7 7"/></svg>
                    </button>

                    <div class="mt-4 text-xs text-gray-500">
                        Usa las flechas ← → o toca los pasos para navegar. Modo oscuro persistente en su navegador.
                    </div>
                </div>
            </aside>

            <!-- Presentation main -->
            <section class="presentation-card card" aria-label="Presentación principal">
                <div class="presentation-container" id="presentation-container" role="region" aria-roledescription="carrusel de diapositivas">

                    <!-- Partículas (fondo decorativo) -->
                    <div class="particles" id="particles" aria-hidden="true"></div>

                    <!-- Slide 1 -->
                    <article class="slide active" data-gradient="linear-gradient(90deg,#e0fbfc,#f1f6f9)" role="group" aria-roledescription="diapositiva" aria-label="Inicio">
                        <h1 class="animated-title text-3xl md:text-4xl font-extrabold">Solución Habitacional Integral para el AMB</h1>
                        <p class="animated-subtitle text-lg md:text-xl">Un Enfoque Basado en la Demanda Social y la Resiliencia</p>
                        <div class="mt-6 grid md:grid-cols-2 gap-4">
                            <div class="card-item">
                                <h4 class="font-bold">Resumen ejecutivo</h4>
                                <p class="text-sm text-gray-600 mt-2">Tecnología Renco: construcción rápida, mínima huella ambiental y durabilidad proyectada > 50 años. Propuesta orientada a reubicación y atención institucional.</p>
                            </div>
                            <div class="card-item">
                                <h4 class="font-bold">Indicadores clave</h4>
                                <ul class="text-sm mt-2">
                                    <li>Ahorros estimados: <strong>15-25%</strong></li>
                                    <li>Tiempo de implementación: <strong>-30%</strong></li>
                                    <li>Demanda acumulada: <strong>>25,000 unidades</strong></li>
                                </ul>
                            </div>
                        </div>
                    </article>

                    <!-- Slide 2 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#f0f7ff,#f8fbff)" role="group" aria-label="Mercado: Principios">
                        <h2 class="animated-title text-2xl font-bold text-blue-900">1. Estudio de Mercado - Principios</h2>
                        <ul class="space-y-3 mt-3 text-gray-600">
                            <li><strong>Contexto:</strong> Demanda social e institucional por condiciones críticas.</li>
                            <li><strong>Expansión informal:</strong> Más del <strong class="text-red-600">40%</strong> por autoconstrucción.</li>
                            <li><strong>Zonas críticas:</strong> Colorados, Norte Bajo, Villas de San Ignacio...</li>
                        </ul>
                    </article>

                    <!-- Slide 3 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#fff7e6,#fffaf3)" role="group" aria-label="Mercado: Fundamentos">
                        <h2 class="animated-title text-2xl font-bold text-blue-900">1. Estudio de Mercado - Fundamentos</h2>
                        <ol class="mt-3 space-y-2 text-gray-600">
                            <li>Riesgo geotécnico: pendientes >30%.</li>
                            <li>Problemáticas térmicas: interiores hasta <strong class="text-red-600">36 °C</strong>.</li>
                            <li>Emergencias frecuentes: > <strong class="text-red-600">90 eventos</strong> (2022-2024).</li>
                        </ol>
                        <p class="mt-4 card-item">Conclusión: mercado dirigido por decisiones institucionales e inversión pública.</p>
                    </article>

                    <!-- Slide 4 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#e8fff7,#eafffb)" role="group" aria-label="Producto">
                        <h2 class="animated-title text-2xl font-bold text-green-800">2. El Producto - Una Solución Integral</h2>
                        <ul class="mt-3 space-y-2 text-gray-600">
                            <li>Respuesta estructural contra colapsos.</li>
                            <li>Resiliencia térmica y confort interior.</li>
                            <li>Construcción limpia y rápida sin maquinaria pesada.</li>
                        </ul>
                    </article>

                    <!-- Slide 5 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#eef2ff,#f8f9ff)" role="group" aria-label="Demanda">
                        <h2 class="animated-title text-2xl font-bold text-blue-900">3. La Demanda - Sostenida y Acumulada</h2>
                        <div class="mt-3 grid md:grid-cols-2 gap-3">
                            <div class="card-item">
                                <h4 class="font-bold">Demanda institucional</h4>
                                <p class="text-sm text-gray-600 mt-1">Alcaldías, UNGRD, MinVivienda, CDMB, cooperación internacional.</p>
                            </div>
                            <div class="card-item">
                                <h4 class="font-bold">Demanda social</h4>
                                <p class="text-sm text-gray-600 mt-1">Comunidades en barrios críticos con falta de infraestructura básica.</p>
                            </div>
                        </div>
                    </article>

                    <!-- Slide 6 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#fff8e6,#fffbf3)" role="group" aria-label="Oferta">
                        <h2 class="animated-title text-2xl font-bold text-yellow-800">4. La Oferta - Insuficiente y Limitada</h2>
                        <ul class="mt-3 space-y-2 text-gray-600">
                            <li>Construcción convencional es costosa y lenta.</li>
                            <li>Subsidios y albergues son soluciones temporales.</li>
                            <li>Programas VIS no integran diseño bioclimático.</li>
                        </ul>
                    </article>

                    <!-- Slide 7 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#ecfdf5,#f7fffb)" role="group" aria-label="Precio">
                        <h2 class="animated-title text-2xl font-bold text-green-800">5. El Precio - Competitividad y Financiación</h2>
                        <div class="mt-3 grid md:grid-cols-2 gap-3">
                            <div class="card-item">
                                <h4 class="font-bold">Beneficios</h4>
                                <ul class="text-sm text-gray-600">
                                    <li>Ahorro en materiales 15-25%</li>
                                    <li>Reducción del tiempo 30%</li>
                                </ul>
                            </div>
                            <div class="card-item">
                                <h4 class="font-bold">Financiación</h4>
                                <ul class="text-sm text-gray-600">
                                    <li>Fondos UNGRD, presupuesto municipal, cooperación internacional.</li>
                                </ul>
                            </div>
                        </div>
                    </article>

                    <!-- Slide 8 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#f3e8ff,#fbf7ff)" role="group" aria-label="Comercialización">
                        <h2 class="animated-title text-2xl font-bold text-purple-800">6. Comercialización y Posicionamiento</h2>
                        <div class="mt-3 grid md:grid-cols-2 gap-3">
                            <div class="card-item">
                                <h4 class="font-bold">Estrategia</h4>
                                <ol class="text-sm text-gray-600">
                                    <li>Articulación con alcaldías</li>
                                    <li>Proyectos piloto</li>
                                </ol>
                            </div>
                            <div class="card-item">
                                <h4 class="font-bold">Ejes</h4>
                                <ul class="text-sm text-gray-600">
                                    <li>Resiliencia, Confort, Rapidez, Sostenibilidad</li>
                                </ul>
                            </div>
                        </div>
                    </article>

                    <!-- Slide 9 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#e8f0ff,#f6faff)" role="group" aria-label="Análisis">
                        <h2 class="animated-title text-2xl font-bold text-blue-900">7. Análisis Oferta-Demanda</h2>
                        <ul class="mt-3 text-gray-600">
                            <li>Presión institucional por reubicar</li>
                            <li>Falta de tecnologías rápidas y certificadas</li>
                        </ul>
                    </article>

                    <!-- Slide 10 -->
                    <article class="slide text-center" data-gradient="linear-gradient(90deg,#e8fff2,#f7fffb)" role="group" aria-label="Ambientales">
                        <h1 class="animated-title text-3xl font-extrabold">Estudios Ambientales y Sociales</h1>
                        <p class="animated-subtitle">Impacto positivo en zonas de alta vulnerabilidad</p>
                    </article>

                    <!-- Slide 11 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#eefcf1,#f8fffb)" role="group" aria-label="Impacto Ambiental">
                        <h2 class="animated-title text-2xl font-bold text-green-800">Impacto Ambiental Positivo</h2>
                        <ul class="mt-3 text-gray-600">
                            <li>Construcción limpia — Cero escombros.</li>
                            <li>Revegetación y reducción de erosión.</li>
                            <li>Eficiencia energética 20-30%.</li>
                        </ul>
                    </article>

                    <!-- Slide 12 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#fff9f0,#fffdf8)" role="group" aria-label="Contingencia Ambiental">
                        <h2 class="animated-title text-2xl font-bold text-green-800">Plan de Contingencia Ambiental</h2>
                        <ol class="mt-3 text-gray-600">
                            <li>Control de residuos</li>
                            <li>Prevención de contaminación hídrica</li>
                            <li>Revegetación con especies nativas</li>
                        </ol>
                    </article>

                    <!-- Slide 13 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#f0f7ff,#f9fbff)" role="group" aria-label="Estudio Social">
                        <h2 class="animated-title text-2xl font-bold text-blue-900">Estudio Social y Empleo</h2>
                        <div class="mt-3 card-item">
                            <table aria-label="Impacto empleo">
                                <thead>
                                    <tr><th>Tipo de Empleo</th><th>Descripción</th><th>Impacto Esperado</th></tr>
                                </thead>
                                <tbody>
                                    <tr><td><strong>Directos</strong></td><td>Obreros, técnicos</td><td>10-15 empleos/piloto</td></tr>
                                    <tr><td><strong>Indirectos</strong></td><td>Logística, fabricación</td><td>Hasta 30 empleos/fase</td></tr>
                                    <tr><td><strong>Comunitarios</strong></td><td>Autoconstrucción asistida</td><td>Fomenta inclusión</td></tr>
                                </tbody>
                            </table>
                        </div>
                    </article>

                    <!-- Slide 14 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#f7f9fb,#ffffff)" role="group" aria-label="Administrativos">
                        <h2 class="animated-title text-2xl font-bold text-gray-800">Estudios Administrativos y Legales</h2>
                        <p class="mt-2 text-gray-600">Viabilidad institucional y legal del proyecto; participación multi-actor.</p>
                    </article>

                    <!-- Slide 15 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#faf7ff,#fff9ff)" role="group" aria-label="Organización">
                        <h2 class="animated-title text-2xl font-bold text-gray-800">Estructura Organizacional</h2>
                        <div class="mt-3 card-item">
                            <table aria-label="Organización">
                                <thead><tr><th>Actor Clave</th><th>Rol</th><th>Riesgo</th></tr></thead>
                                <tbody>
                                    <tr><td>Liderazgo Técnico</td><td>Validación</td><td>Pérdida de credibilidad</td></tr>
                                    <tr><td>Entidades Gubernamentales</td><td>Permisos y financiación</td><td>Paralización</td></tr>
                                </tbody>
                            </table>
                        </div>
                    </article>

                    <!-- Slide 16 -->
                    <article class="slide" data-gradient="linear-gradient(90deg,#f0f7ff,#f6fbff)" role="group" aria-label="Marco Legal">
                        <h2 class="animated-title text-2xl font-bold text-gray-800">Cumplimiento Normativo y Legal</h2>
                        <div class="mt-3 text-gray-600">
                            <p>Derecho a vivienda digna, Ley 1523 gestión del riesgo, POT, NSR — consideraciones y acciones necesarias para homologar el sistema Renco.</p>
                        </div>
                    </article>

                </div>

                <!-- Navegación inferior compacta -->
                <div class="mt-3 flex items-center justify-between">
                    <div class="text-sm text-gray-600" id="slideCounter" aria-live="polite">1 / 16</div>
                    <div class="flex items-center gap-2">
                        <button id="prevBtnFooter" class="btn btn-ghost" aria-label="Anterior (inferior)">&larr;</button>
                        <button id="nextBtnFooter" class="btn btn-primary" aria-label="Siguiente (inferior)">Siguiente &rarr;</button>
                    </div>
                </div>
            </section>
        </div>

        <!-- Footer -->
        <footer class="site-footer card" role="contentinfo">
            <div>
                <div class="font-semibold">Solución Habitacional Integral — Proyecto Renco</div>
                <div class="text-xs text-gray-500">Desarrollado por equipo técnico — © <span id="currentYear"></span></div>
            </div>

            <div class="flex items-center gap-4 socials">
                <a href="#" aria-label="LinkedIn" title="LinkedIn">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M16 8a6 6 0 0 1 6 6v6h-4v-6a2 2 0 0 0-2-2 2 2 0 0 0-2 2v6h-4v-12h4v2a4 4 0 0 1 4-2zM2 9h4v12H2zM4 3a2 2 0 1 1 0 4 2 2 0 0 1 0-4z" fill="currentColor"/></svg>
                    <span class="hidden md:inline">LinkedIn</span>
                </a>
                <a href="#" aria-label="Twitter" title="Twitter">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M22 5.92a8.21 8.21 0 0 1-2.36.65 4.1 4.1 0 0 0-7 3v.9A11.65 11.65 0 0 1 3 4.8s-4 9 5 13a12.06 12.06 0 0 1-7 2c9 5 20 0 20-11.5v-.9A7.72 7.72 0 0 0 22 5.92z" fill="currentColor"/></svg>
                    <span class="hidden md:inline">Twitter</span>
                </a>
            </div>
        </footer>
    </main>

    <!-- ---------- Scripts (interactividad) ---------- -->
    <script>
        (function () {
            // Variables claves
            const slides = Array.from(document.querySelectorAll('.slide'));
            const progressContainer = document.getElementById('progress-steps-container');
            const prevBtn = document.getElementById('prevBtn');
            const nextBtn = document.getElementById('nextBtn');
            const prevBtnFooter = document.getElementById('prevBtnFooter');
            const nextBtnFooter = document.getElementById('nextBtnFooter');
            const slideCounter = document.getElementById('slideCounter');
            const currentSlideName = document.getElementById('currentSlideName');
            const topProgressFill = document.getElementById('topProgressFill');
            const darkToggle = document.getElementById('darkToggle');
            const currentYear = document.getElementById('currentYear');
            const particlesContainer = document.getElementById('particles');

            let currentIndex = 0;
            const total = slides.length;

            // Nombres para mostrar
            const slideTitles = [
                "Inicio", "Mercado: Principios", "Mercado: Fundamentos", "El Producto",
                "La Demanda", "La Oferta", "El Precio", "Comercialización",
                "Análisis Oferta-Demanda", "Estudios Ambientales", "Impacto Ambiental",
                "Contingencia Ambiental", "Estudio Social", "Estudios Administrativos",
                "Organización", "Marco Legal"
            ];

            // Crear pasos del sidebar
            function buildProgress() {
                progressContainer.innerHTML = '';
                slideTitles.forEach((title, i) => {
                    const btn = document.createElement('button');
                    btn.className = 'progress-step';
                    btn.type = 'button';
                    btn.dataset.index = i;
                    btn.innerHTML = `
                        <div class="step-bullet">${i+1}</div>
                        <div class="ml-2 text-sm text-left">
                            <div class="step-title">${i+1}. ${title}</div>
                            <div class="text-xs text-gray-400 hidden md:block">${title}</div>
                        </div>
                    `;
                    btn.addEventListener('click', () => goTo(i));
                    progressContainer.appendChild(btn);
                });
            }

            // Update visual UI
            function updateUI() {
                slides.forEach((s, idx) => {
                    s.classList.toggle('active', idx === currentIndex);
                });

                const steps = document.querySelectorAll('.progress-step');
                steps.forEach((st, idx) => {
                    st.classList.toggle('active', idx === currentIndex);
                    st.setAttribute('aria-current', idx === currentIndex ? 'step' : 'false');
                });

                slideCounter.textContent = `${currentIndex + 1} / ${total}`;
                currentSlideName.textContent = `${currentIndex + 1}. ${slideTitles[currentIndex]}`;

                prevBtn.disabled = currentIndex === 0;
                prevBtnFooter.disabled = currentIndex === 0;
                nextBtn.disabled = currentIndex === total - 1;
                nextBtnFooter.disabled = currentIndex === total - 1;

                // Barra de progreso superior
                const pct = Math.round(((currentIndex + 1) / total) * 100);
                topProgressFill.style.width = pct + '%';

                // Cambiar degradado de background según atributo data-gradient
                const active = slides[currentIndex];
                const grad = active && active.dataset.gradient ? active.dataset.gradient : null;
                document.querySelectorAll('.presentation-card, .slide.active').forEach(el => {
                    if (grad) el.style.background = grad;
                });

                // Actualizar año
                currentYear.textContent = new Date().getFullYear();
            }

            // Navegación
            function goTo(index) {
                if (index < 0 || index >= total) return;
                currentIndex = index;
                updateUI();
                // Hacer foco en el contenedor principal para accesibilidad
                document.getElementById('presentation-container').focus();
            }

            prevBtn.addEventListener('click', () => goTo(currentIndex - 1));
            nextBtn.addEventListener('click', () => goTo(currentIndex + 1));
            prevBtnFooter.addEventListener('click', () => goTo(currentIndex - 1));
            nextBtnFooter.addEventListener('click', () => goTo(currentIndex + 1));

            // Keyboard navigation
            document.addEventListener('keydown', (e) => {
                if (e.key === 'ArrowRight') goTo(Math.min(total - 1, currentIndex + 1));
                if (e.key === 'ArrowLeft') goTo(Math.max(0, currentIndex - 1));
                if (e.key === 'Home') goTo(0);
                if (e.key === 'End') goTo(total - 1);
            });

            // Intersection Observer para animar elementos internos al ser visibles
            const io = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('in-view');
                    }
                });
            }, { threshold: 0.15 });

            // Marcar animated items dentro de slides para observarlos (si existieran)
            document.querySelectorAll('.slide .card-item, .slide p, .slide ul, .slide ol, .slide table').forEach(el => {
                io.observe(el);
            });

            // Dark mode (persistente)
            function applyDarkMode(enabled) {
                if (enabled) {
                    document.documentElement.classList.add('dark');
                    darkToggle.setAttribute('aria-checked', 'true');
                } else {
                    document.documentElement.classList.remove('dark');
                    darkToggle.setAttribute('aria-checked', 'false');
                }
            }
            // Carga estado en localStorage
            const stored = localStorage.getItem('renco_dark_mode');
            applyDarkMode(stored === '1');

            // Toggle interactions
            darkToggle.addEventListener('click', () => {
                const isDark = document.documentElement.classList.toggle('dark');
                localStorage.setItem('renco_dark_mode', isDark ? '1' : '0');
                applyDarkMode(isDark);
            });
            darkToggle.addEventListener('keydown', (e) => {
                if (e.key === 'Enter' || e.key === ' ') {
                    e.preventDefault();
                    darkToggle.click();
                }
            });

            // Partículas decorativas: crea varias partículas con tamaño/posición/animación aleatoria
            function createParticles(count = 8) {
                particlesContainer.innerHTML = '';
                const colors = ['#005f73', '#0a9396', '#ee9b00', '#3a86ff', '#8338ec'];
                for (let i = 0; i < count; i++) {
                    const p = document.createElement('div');
                    p.className = 'particle';
                    const size = 40 + Math.round(Math.random() * 120);
                    p.style.width = size + 'px';
                    p.style.height = size + 'px';
                    p.style.left = Math.random() * 100 + '%';
                    p.style.top = Math.random() * 100 + '%';
                    p.style.background = colors[i % colors.length];
                    p.style.opacity = 0.06 + Math.random() * 0.12;
                    p.style.animationDuration = 8 + Math.random() * 18 + 's';
                    p.style.transform = 'translate3d(0,0,0)';
                    particlesContainer.appendChild(p);
                }
            }

            // Responsive: regenera partículas en resize (optimizando)
            let particleTimeout = null;
            window.addEventListener('resize', () => {
                clearTimeout(particleTimeout);
                particleTimeout = setTimeout(() => createParticles(7), 300);
            });

            // Inicialización
            function init() {
                buildProgress();
                updateUI();
                createParticles(8);

                // Asegurar que el primer paso esté activo
                document.querySelectorAll('.progress-step')[0].classList.add('active');

                // Detecta swipe en móviles para navegar
                let touchStartX = 0, touchEndX = 0;
                const container = document.getElementById('presentation-container');
                container.addEventListener('touchstart', e => { touchStartX = e.changedTouches[0].screenX; }, {passive:true});
                container.addEventListener('touchend', e => {
                    touchEndX = e.changedTouches[0].screenX;
                    const diff = touchStartX - touchEndX;
                    if (Math.abs(diff) > 40) {
                        if (diff > 0) goTo(Math.min(total - 1, currentIndex + 1));
                        else goTo(Math.max(0, currentIndex - 1));
                    }
                });

                // set initial year
                if (currentYear) currentYear.textContent = new Date().getFullYear();
            }

            // Llamada init
            init();

            // Exponer goTo por si quieres navegar desde consola (opcional, para debugging)
            window.renco = { goTo, slides, updateUI };
        })();
    </script>
</body>
</html>
