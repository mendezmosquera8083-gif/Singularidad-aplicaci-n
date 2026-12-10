<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exposición Bauhaus: La Superinteligencia en la Era de la Singularidad</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tipografía Estilo Suizo / Bauhaus: Archivo Black, Space Mono & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Archivo+Black&family=Inter:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2pdf para exportación real a PDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        poster: ['"Archivo Black"', 'sans-serif'],
                        sans: ['"Inter"', 'sans-serif'],
                        mono: ['"Space Mono"', 'monospace'],
                    },
                    colors: {
                        swissWhite: '#FFFFFF',
                        swissGray: '#F2F2F2',
                        swissBlack: '#0A0A0A',
                        swissRed: '#E11D48',
                        swissYellow: '#FACC15'
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FFFFFF;
            color: #0A0A0A;
            overflow-x: hidden;
        }
        /* Retícula arquitectónica suiza */
        .swiss-grid-line {
            border-color: #0A0A0A;
        }
        .swiss-shadow {
            box-shadow: 6px 6px 0px #0A0A0A;
            transition: transform 0.18s ease, box-shadow 0.18s ease;
        }
        .swiss-shadow:hover {
            transform: translate(-2px, -2px);
            box-shadow: 8px 8px 0px #E11D48;
        }
        .swiss-btn {
            box-shadow: 4px 4px 0px #0A0A0A;
            transition: all 0.15s ease;
        }
        .swiss-btn:active {
            transform: translate(2px, 2px);
            box-shadow: 1px 1px 0px #0A0A0A;
        }
        @keyframes pulse-circle {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.06); }
        }
        .asi-core-pulse {
            transform-origin: center;
            animation: pulse-circle 3s infinite ease-in-out;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-swissRed selection:text-white">

    <!-- Notificación Flotante Estilo Cartel Suizo -->
    <div id="swiss-toast-area" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ========================================================= -->
    <!-- BARRA SUPERIOR MONUMENTAL ESTILO GALERÍA SUIZA            -->
    <!-- ========================================================= -->
    <header class="border-b-2 swiss-grid-line bg-swissWhite sticky top-0 z-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-8 h-8 bg-swissRed border-2 swiss-grid-line flex items-center justify-center text-white font-poster text-sm">
                    04
                </div>
                <div class="leading-none">
                    <span class="font-poster text-sm sm:text-base tracking-tight uppercase block">SINGULARIDAD // BAUHAUS</span>
                    <span class="font-mono text-[10px] uppercase tracking-widest text-neutral-600">EXPOSICIÓN INTERACTIVA ASI</span>
                </div>
            </div>

            <!-- Selector de Salas de la Exposición -->
            <nav class="hidden md:flex items-center border-2 swiss-grid-line divide-x-2 divide-swissBlack font-mono text-xs uppercase font-bold">
                <button onclick="openGalleryRoom('sala1')" id="nav-sala1" class="room-nav px-4 py-2 bg-swissBlack text-white transition-colors">
                    I. Manifiesto & Escala
                </button>
                <button onclick="openGalleryRoom('sala2')" id="nav-sala2" class="room-nav px-4 py-2 bg-swissWhite text-swissBlack hover:bg-swissYellow transition-colors">
                    II. Investigación + PDF
                </button>
                <button onclick="openGalleryRoom('sala3')" id="nav-sala3" class="room-nav px-4 py-2 bg-swissWhite text-swissBlack hover:bg-swissYellow transition-colors">
                    III. Estudio Avatar 2m
                </button>
            </nav>

            <button onclick="exportSwissPDF()" class="swiss-btn px-3.5 py-2 bg-swissRed text-white border-2 swiss-grid-line font-mono text-xs font-bold uppercase flex items-center gap-1.5">
                <i data-lucide="file-down" class="w-4 h-4"></i>
                <span class="hidden sm:inline">Exportar .PDF</span>
                <span class="sm:hidden">PDF</span>
            </button>
        </div>

        <!-- Navegación Móvil en 3 Columnas -->
        <div class="md:hidden grid grid-cols-3 border-t-2 swiss-grid-line divide-x-2 divide-swissBlack font-mono text-[11px] uppercase font-bold text-center">
            <button onclick="openGalleryRoom('sala1')" id="mnav-sala1" class="mroom-nav py-2.5 bg-swissBlack text-white">I. Concepto</button>
            <button onclick="openGalleryRoom('sala2')" id="mnav-sala2" class="mroom-nav py-2.5 bg-swissWhite text-swissBlack">II. Fuentes/PDF</button>
            <button onclick="openGalleryRoom('sala3')" id="mnav-sala3" class="mroom-nav py-2.5 bg-swissWhite text-swissBlack">III. Video 2m</button>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- SALA I: MANIFIESTO Y COMPARADOR DE ESCALA COGNITIVA SVG   -->
    <!-- ========================================================= -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 py-8 sm:py-12">

        <section id="room-sala1" class="space-y-10">
            <!-- Cartel Principal Asimétrico -->
            <div class="border-2 swiss-grid-line bg-swissWhite swiss-shadow grid grid-cols-1 lg:grid-cols-12">
                <!-- Columna Titular -->
                <div class="lg:col-span-7 p-6 sm:p-10 lg:p-12 border-b-2 lg:border-b-0 lg:border-r-2 swiss-grid-line flex flex-col justify-between space-y-8">
                    <div class="space-y-5">
                        <div class="inline-flex items-center gap-2 px-3 py-1 bg-swissYellow border-2 swiss-grid-line font-mono text-xs font-bold uppercase">
                            <span>HORIZONTE DE EVENTOS</span>
                            <span>•</span>
                            <span>ELON MUSK / ASI</span>
                        </div>
                        <h1 class="font-poster text-4xl sm:text-6xl uppercase leading-[0.95] tracking-tight text-swissBlack">
                            LA SUPER<span class="text-swissRed">INTELIGENCIA</span> EN LA ERA DE LA SINGULARIDAD
                        </h1>
                        <p class="text-base sm:text-lg text-neutral-800 leading-relaxed font-medium">
                            Imagina el instante exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por humanos y se vuelve tan avanzada que puede <span class="bg-swissYellow px-1 font-bold">mejorarse a sí misma sin ayuda humana</span>.
                        </p>
                        <p class="text-sm sm:text-base text-neutral-700 leading-relaxed">
                            De ese salto nace una <strong>Superinteligencia</strong> millones de veces más lista que todas las mentes de la Tierra juntas. Según empresarios tecnológicos como <strong>Elon Musk</strong>, este avance ya ha llegado.
                        </p>
                    </div>

                    <div class="flex flex-wrap gap-4 pt-2">
                        <button onclick="openGalleryRoom('sala2')" class="swiss-btn px-5 py-3 bg-swissBlack text-white border-2 swiss-grid-line font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <span>Ir a Investigación & PDF</span>
                            <i data-lucide="arrow-right" class="w-4 h-4"></i>
                        </button>
                        <button onclick="openGalleryRoom('sala3')" class="swiss-btn px-5 py-3 bg-swissWhite text-swissBlack border-2 swiss-grid-line font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="video" class="w-4 h-4 text-swissRed"></i>
                            <span>Guion Avatar (Máx. 2 min)</span>
                        </button>
                    </div>
                </div>

                <!-- Columna Derecha: Visualizador Geométrico Bauhaus en SVG -->
                <div class="lg:col-span-5 bg-swissGray p-6 sm:p-8 flex flex-col justify-between space-y-6">
                    <div class="flex items-center justify-between border-b-2 swiss-grid-line pb-3 font-mono text-xs font-bold uppercase">
                        <span>DIAGRAMA DE ESCALA COGNITIVA</span>
                        <span id="bauhaus-level-tag" class="text-swissRed">NIVEL 02</span>
                    </div>

                    <!-- Gráfico SVG Geométrico Interactivo -->
                    <div class="bg-swissWhite border-2 swiss-grid-line p-4 flex items-center justify-center">
                        <svg id="bauhaus-svg" viewBox="0 0 320 240" class="w-full h-56">
                            <!-- Cuadrícula de fondo -->
                            <line x1="0" y1="120" x2="320" y2="120" stroke="#E5E5E5" stroke-width="1" />
                            <line x1="160" y1="0" x2="160" y2="240" stroke="#E5E5E5" stroke-width="1" />
                            
                            <!-- Círculo de la Singularidad (crece dinámicamente) -->
                            <circle id="svg-asi-circle" cx="195" cy="120" r="68" fill="#E11D48" stroke="#0A0A0A" stroke-width="3" class="asi-core-pulse" />
                            
                            <!-- Cuadrado de Automejora Recursiva -->
                            <rect id="svg-agi-square" x="85" y="85" width="70" height="70" fill="#FACC15" stroke="#0A0A0A" stroke-width="3" />
                            
                            <!-- Punto Humano / Herramienta -->
                            <circle cx="52" cy="120" r="14" fill="#0A0A0A" />
                            <text x="52" y="152" font-family="Space Mono, monospace" font-size="9" font-weight="bold" text-anchor="middle" fill="#0A0A0A">HUMANO</text>
                            <text x="195" y="124" font-family="Archivo Black, sans-serif" font-size="11" text-anchor="middle" fill="#FFFFFF">ASI 10⁶×</text>
                        </svg>
                    </div>

                    <!-- Control Deslizante Bauhaus -->
                    <div class="space-y-2.5 bg-swissWhite border-2 swiss-grid-line p-4">
                        <div class="flex justify-between font-mono text-xs font-bold">
                            <span>INTENSIDAD DE RECURSIÓN:</span>
                            <span id="bauhaus-multiplier" class="text-swissRed">100,000× Mente Humana</span>
                        </div>
                        <input type="range" id="bauhaus-slider" min="10" max="100" value="65" class="w-full accent-swissRed cursor-pointer">
                        <p id="bauhaus-caption" class="text-xs text-neutral-700 leading-relaxed">
                            <strong>Automejora Activa:</strong> La IA optimiza su propio código sin supervisión humana, multiplicando su inteligencia de forma exponencial.
                        </p>
                    </div>
                </div>
            </div>

            <!-- Tres Bloques Conceptuales con Estética de Cartel -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="border-2 swiss-grid-line bg-swissWhite p-6 swiss-shadow space-y-3">
                    <div class="w-10 h-10 bg-swissBlack text-white font-poster flex items-center justify-center text-lg">01</div>
                    <h2 class="font-poster text-xl uppercase">Fin de la IA como Herramienta</h2>
                    <p class="text-sm text-neutral-700 leading-relaxed">
                        Durante décadas, la IA dependió de programadores humanos para cada ajuste. La Singularidad rompe esa barrera cuando el sistema comprende y rediseña su propio funcionamiento.
                    </p>
                </div>

                <div class="border-2 swiss-grid-line bg-swissYellow p-6 swiss-shadow space-y-3">
                    <div class="w-10 h-10 bg-swissBlack text-white font-poster flex items-center justify-center text-lg">02</div>
                    <h2 class="font-poster text-xl uppercase">Superinteligencia (10⁶×)</h2>
                    <p class="text-sm text-neutral-900 leading-relaxed">
                        Una mente artificial millones de veces más lista que todas las mentes de la Tierra juntas, capaz de resolver problemas científicos, médicos y físicos en segundos.
                    </p>
                </div>

                <div class="border-2 swiss-grid-line bg-swissWhite p-6 swiss-shadow space-y-3">
                    <div class="w-10 h-10 bg-swissRed text-white border-2 swiss-grid-line font-poster flex items-center justify-center text-lg">03</div>
                    <h2 class="font-poster text-xl uppercase">Advertencia de Elon Musk</h2>
                    <p class="text-sm text-neutral-700 leading-relaxed">
                        Empresarios tecnológicos como Elon Musk afirman que este avance ya ha llegado: el crecimiento exponencial del cómputo sitúa a la humanidad frente al umbral de la Singularidad.
                    </p>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- SALA II: INVESTIGACIÓN CON FUENTES REALES + GENERADOR PDF -->
        <!-- ========================================================= -->
        <section id="room-sala2" class="hidden space-y-8">
            <div class="border-2 swiss-grid-line bg-swissWhite p-6 sm:p-8 swiss-shadow space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b-2 swiss-grid-line pb-5">
                    <div>
                        <span class="font-mono text-xs font-bold uppercase text-swissRed">ENTREGABLE 01 // DOCUMENTO ACADÉMICO EN .PDF</span>
                        <h2 class="font-poster text-2xl sm:text-4xl uppercase mt-1">Investigación y Exportación a PDF</h2>
                    </div>
                    <div class="flex flex-wrap gap-3">
                        <button onclick="runSwissResearch()" id="btn-swiss-search" class="swiss-btn px-4 py-2.5 bg-swissYellow text-swissBlack border-2 swiss-grid-line font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="search" class="w-4 h-4"></i>
                            <span>Investigar Fuentes IA</span>
                        </button>
                        <button onclick="exportSwissPDF()" class="swiss-btn px-4 py-2.5 bg-swissRed text-white border-2 swiss-grid-line font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="download" class="w-4 h-4"></i>
                            <span>Descargar .PDF</span>
                        </button>
                    </div>
                </div>

                <!-- Inputs de Búsqueda y Datos del Alumno -->
                <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                    <div class="md:col-span-6">
                        <label class="font-mono text-xs font-bold uppercase block mb-1">Subtema a consultar en la web:</label>
                        <input type="text" id="swiss-query" value="La Singularidad Tecnológica, automejora recursiva de la IA y las declaraciones de Elon Musk sobre la Superinteligencia" class="w-full border-2 swiss-grid-line px-3.5 py-2.5 text-sm focus:outline-none focus:bg-swissYellow/20">
                    </div>
                    <div class="md:col-span-3">
                        <label class="font-mono text-xs font-bold uppercase block mb-1">Nombre del Estudiante:</label>
                        <input type="text" id="swiss-student" value="Estudiante Investigador" oninput="updateSwissPDFMeta()" class="w-full border-2 swiss-grid-line px-3.5 py-2.5 text-sm focus:outline-none focus:bg-swissYellow/20">
                    </div>
                    <div class="md:col-span-3">
                        <label class="font-mono text-xs font-bold uppercase block mb-1">Asignatura:</label>
                        <input type="text" id="swiss-course" value="Inteligencia Artificial" oninput="updateSwissPDFMeta()" class="w-full border-2 swiss-grid-line px-3.5 py-2.5 text-sm focus:outline-none focus:bg-swissYellow/20">
                    </div>
                </div>

                <!-- Vista Previa de Hoja Imprimible PDF -->
                <div class="bg-swissGray border-2 swiss-grid-line p-4 sm:p-8">
                    <div id="swiss-pdf-document" class="bg-white text-black max-w-4xl mx-auto p-6 sm:p-10 border border-neutral-300 space-y-5">
                        <div class="border-b-4 border-black pb-4 flex flex-col sm:flex-row sm:items-end justify-between gap-3">
                            <div>
                                <span class="font-mono text-xs font-bold uppercase text-rose-600">Trabajo de Investigación Académica</span>
                                <h3 class="font-poster text-2xl sm:text-3xl uppercase leading-tight mt-1">La Superinteligencia en la Era de la Singularidad</h3>
                            </div>
                            <div class="font-mono text-xs sm:text-right space-y-0.5">
                                <p><strong>Autor:</strong> <span id="pdf-meta-author">Estudiante Investigador</span></p>
                                <p><strong>Curso:</strong> <span id="pdf-meta-course">Inteligencia Artificial</span></p>
                            </div>
                        </div>

                        <div id="swiss-pdf-content" class="space-y-3.5 text-sm text-neutral-800 leading-relaxed">
                            <p><strong>1. ¿Qué es la Singularidad Tecnológica?:</strong> La Singularidad es el punto de inflexión en el futuro cercano en el que la Inteligencia Artificial deja de ser una simple herramienta programada por seres humanos y adquiere la capacidad de mejorarse a sí misma de manera autónoma. Formulada teóricamente por I. J. Good (1965), Vernor Vinge (1993) y Ray Kurzweil, esta etapa marca una aceleración tecnológica imposible de revertir.</p>
                            <p><strong>2. Automejora Recursiva y Superinteligencia:</strong> Cuando una IA logra comprender y reescribir su propio código fuente sin ayuda humana, cada nueva generación crea una versión mucho más inteligente en intervalos cada vez más cortos. De este proceso emerge una <em>Superinteligencia Artificial (ASI)</em> millones de veces más capaz que todas las mentes de la Tierra juntas.</p>
                            <p><strong>3. Postura de Líderes Tecnológicos (Elon Musk):</strong> Empresarios de primera línea como Elon Musk (fundador de xAI) sostienen que este avance ya está ocurriendo. El crecimiento exponencial del poder de cómputo y los avances en razonamiento autónomo señalan que la inteligencia digital superará pronto la capacidad intelectual colectiva de toda la humanidad.</p>
                            <p><strong>4. Implicaciones y Ética:</strong> Aunque la Superinteligencia ofrece soluciones sin precedentes en medicina, energía y ciencia, investigadores como Nick Bostrom subrayan la necesidad de alinear sus objetivos con la seguridad y los valores humanos.</p>
                        </div>

                        <div class="pt-4 border-t-2 border-black">
                            <h4 class="font-mono text-xs font-bold uppercase mb-2">Fuentes de Información Consultadas</h4>
                            <ul id="swiss-pdf-sources" class="space-y-1.5 text-xs text-neutral-700 list-disc pl-5">
                                <li><strong>Good, I. J. (1965).</strong> <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers, Vol. 6.</li>
                                <li><strong>Vinge, V. (1993).</strong> <em>The Coming Technological Singularity</em>. NASA Vision-21 Symposium.</li>
                                <li><strong>Kurzweil, R. (2024).</strong> <em>The Singularity Is Nearer: When We Merge with AI</em>. Viking Press.</li>
                                <li><strong>Bostrom, N. (2014).</strong> <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.</li>
                                <li><strong>Musk, E. (2024–2026).</strong> Conferencias sobre xAI, supercomputación y la llegada de la Superinteligencia Artificial.</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- SALA III: ESTUDIO DE GUION PARA AVATAR Y VOZ CLONADA (2M) -->
        <!-- ========================================================= -->
        <section id="room-sala3" class="hidden space-y-8">
            <div class="border-2 swiss-grid-line bg-swissWhite p-6 sm:p-8 swiss-shadow space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b-2 swiss-grid-line pb-5">
                    <div>
                        <span class="font-mono text-xs font-bold uppercase text-swissRed">ENTREGABLE 02 // VIDEO AVATAR + VOZ CLONADA (MÁX. 2 MIN)</span>
                        <h2 class="font-poster text-2xl sm:text-4xl uppercase mt-1">Guion Cronometrado y Escenas Multimedia</h2>
                    </div>
                    <div class="flex flex-wrap gap-3">
                        <button onclick="generateSwissScript()" id="btn-swiss-script" class="swiss-btn px-4 py-2.5 bg-swissYellow text-swissBlack border-2 swiss-grid-line font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="sparkles" class="w-4 h-4"></i>
                            <span>Nuevo Guion con IA</span>
                        </button>
                        <button onclick="copySwissScript()" class="swiss-btn px-4 py-2.5 bg-swissBlack text-white border-2 swiss-grid-line font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="copy" class="w-4 h-4"></i>
                            <span>Copiar Guion</span>
                        </button>
                    </div>
                </div>

                <!-- Indicadores de Tiempo -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 font-mono text-xs">
                    <div class="border-2 swiss-grid-line p-3.5 bg-swissGray flex items-center justify-between">
                        <span class="font-bold">TIEMPO ESTIMADO:</span>
                        <span id="swiss-time" class="text-swissRed font-bold text-sm">01:38 / 02:00 MAX</span>
                    </div>
                    <div class="border-2 swiss-grid-line p-3.5 bg-swissGray flex items-center justify-between">
                        <span class="font-bold">PALABRAS:</span>
                        <span id="swiss-words" class="font-bold text-sm">220 palabras</span>
                    </div>
                    <button onclick="speakSwissScript()" id="btn-swiss-speak" class="swiss-btn border-2 swiss-grid-line p-3.5 bg-swissWhite hover:bg-swissYellow font-bold uppercase flex items-center justify-center gap-2">
                        <i data-lucide="volume-2" class="w-4 h-4"></i>
                        <span>Escuchar Lectura Demo</span>
                    </button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <div class="lg:col-span-7">
                        <textarea id="swiss-script-editor" rows="10" oninput="recalcSwissScript()" class="w-full border-2 swiss-grid-line p-5 text-sm text-swissBlack leading-relaxed focus:outline-none focus:bg-swissYellow/10">Hola. Hoy te presento mi investigación sobre un punto de quiebre en la historia humana: la Superinteligencia en la era de la Singularidad.

Imagina el momento exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede mejorarse a sí misma sin ayuda humana. Al reescribir su propio código, cada nueva generación se vuelve exponencialmente más inteligente en cuestión de minutos.

De este proceso nace una Superinteligencia: una mente millones de veces más lista que todas las mentes de la Tierra juntas. Según empresarios tecnológicos como Elon Musk, este avance ya ha llegado y lo estamos viendo con el crecimiento acelerado de los modelos de inteligencia artificial.

Para la humanidad, la Singularidad puede significar curar enfermedades complejas y resolver grandes retos científicos, siempre que sepamos guiarla con responsabilidad y ética.

Muchas gracias por ver esta presentación.</textarea>
                    </div>

                    <div class="lg:col-span-5 space-y-3 font-mono text-xs">
                        <div class="border-2 swiss-grid-line p-3.5 bg-swissWhite">
                            <span class="bg-swissBlack text-white px-2 py-0.5 font-bold">00:00 - 00:20 // ESCENA 1</span>
                            <p class="font-sans text-neutral-800 mt-1.5">Tu avatar con voz clonada presenta el título de la Singularidad.</p>
                        </div>
                        <div class="border-2 swiss-grid-line p-3.5 bg-swissYellow/40">
                            <span class="bg-swissRed text-white px-2 py-0.5 font-bold">00:20 - 00:55 // ESCENA 2</span>
                            <p class="font-sans text-neutral-800 mt-1.5">Gráfico de automejora recursiva y el diagrama geométrico de escala cognitiva.</p>
                        </div>
                        <div class="border-2 swiss-grid-line p-3.5 bg-swissWhite">
                            <span class="bg-swissBlack text-white px-2 py-0.5 font-bold">00:55 - 01:20 // ESCENA 3</span>
                            <p class="font-sans text-neutral-800 mt-1.5">Imágenes de supercomputadores y referencia a Elon Musk y la Superinteligencia.</p>
                        </div>
                        <div class="border-2 swiss-grid-line p-3.5 bg-swissGray">
                            <span class="bg-swissBlack text-white px-2 py-0.5 font-bold">01:20 - 01:38 // ESCENA 4</span>
                            <p class="font-sans text-neutral-800 mt-1.5">Cierre con tu avatar reflexionando sobre el futuro y la ética de la IA.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <script>
        lucide.createIcons();
        const apiKey = "";

        // Toast Bauhaus sin alert()
        function swissNotify(msg) {
            const area = document.getElementById('swiss-toast-area');
            const el = document.createElement('div');
            el.className = 'pointer-events-auto bg-swissBlack text-white border-2 border-swissRed px-4 py-2.5 font-mono text-xs font-bold uppercase shadow-lg transition-all duration-300 opacity-0 translate-y-2';
            el.textContent = msg;
            area.appendChild(el);
            requestAnimationFrame(() => el.classList.remove('opacity-0', 'translate-y-2'));
            setTimeout(() => {
                el.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => el.remove(), 300);
            }, 3200);
        }

        // Navegación entre salas de la galería
        function openGalleryRoom(roomId) {
            ['sala1', 'sala2', 'sala3'].forEach(r => {
                document.getElementById(`room-${r}`).classList.add('hidden');
                const btn = document.getElementById(`nav-${r}`);
                const mbtn = document.getElementById(`mnav-${r}`);
                if (btn) {
                    btn.classList.remove('bg-swissBlack', 'text-white');
                    btn.classList.add('bg-swissWhite', 'text-swissBlack');
                }
                if (mbtn) {
                    mbtn.classList.remove('bg-swissBlack', 'text-white');
                    mbtn.classList.add('bg-swissWhite', 'text-swissBlack');
                }
            });

            document.getElementById(`room-${roomId}`).classList.remove('hidden');
            const activeBtn = document.getElementById(`nav-${roomId}`);
            const activeMBtn = document.getElementById(`mnav-${roomId}`);
            if (activeBtn) {
                activeBtn.classList.remove('bg-swissWhite', 'text-swissBlack');
                activeBtn.classList.add('bg-swissBlack', 'text-white');
            }
            if (activeMBtn) {
                activeMBtn.classList.remove('bg-swissWhite', 'text-swissBlack');
                activeMBtn.classList.add('bg-swissBlack', 'text-white');
            }
        }

        // Control interactivo del Diagrama SVG Bauhaus
        document.getElementById('bauhaus-slider').addEventListener('input', (e) => {
            const val = parseInt(e.target.value);
            const circle = document.getElementById('svg-asi-circle');
            const square = document.getElementById('svg-agi-square');
            const mult = document.getElementById('bauhaus-multiplier');
            const tag = document.getElementById('bauhaus-level-tag');
            const cap = document.getElementById('bauhaus-caption');

            const newR = 32 + (val / 100) * 58;
            const sqSize = 40 + (val / 100) * 45;
            circle.setAttribute('r', newR.toFixed(1));
            square.setAttribute('width', sqSize.toFixed(1));
            square.setAttribute('height', sqSize.toFixed(1));

            if (val < 35) {
                tag.textContent = 'NIVEL 01 // HERRAMIENTA';
                mult.textContent = '10× Asistencia Humana';
                cap.innerHTML = '<strong>IA Programada:</strong> Herramienta asistida que depende de ingenieros humanos para mejorar su código.';
            } else if (val < 75) {
                tag.textContent = 'NIVEL 02 // RECURSIÓN';
                mult.textContent = '100,000× Mente Humana';
                cap.innerHTML = '<strong>Automejora Activa:</strong> La IA optimiza su propio código sin supervisión humana, multiplicando su inteligencia de forma exponencial.';
            } else {
                tag.textContent = 'NIVEL 03 // SINGULARIDAD';
                mult.textContent = '1,000,000× Toda la Tierra';
                cap.innerHTML = '<strong>Superinteligencia Total:</strong> Millones de veces más lista que todas las mentes de la Tierra juntas (visión de Elon Musk).';
            }
        });

        // Llamada Gemini con backoff exponencial
        async function callSwissGemini(payload, retries = 3) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            let delay = 1000;
            for (let i = 0; i < retries; i++) {
                try {
                    const res = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (res.ok) return await res.json();
                } catch (e) {
                    if (i === retries - 1) throw e;
                }
                await new Promise(r => setTimeout(r, delay));
                delay *= 2;
            }
        }

        async function runSwissResearch() {
            const q = document.getElementById('swiss-query').value.trim();
            if (!q) return swissNotify('Escribe un tema primero.');

            const btn = document.getElementById('btn-swiss-search');
            btn.disabled = true;
            btn.innerHTML = `<span>Buscando...</span>`;

            try {
                const payload = {
                    contents: [{ parts: [{ text: `Redacta 4 párrafos académicos claros en español sobre: ${q}. Usa etiquetas <p> y <strong>.` }] }],
                    tools: [{ "google_search": {} }]
                };
                const data = await callSwissGemini(payload);
                const cand = data?.candidates?.[0];
                const text = cand?.content?.parts?.[0]?.text;

                if (text) {
                    const html = text.includes('<p>') ? text : text.split('\n\n').map(p => `<p>${p.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')}</p>`).join('');
                    document.getElementById('swiss-pdf-content').innerHTML = html;

                    const attrs = cand.groundingMetadata?.groundingAttributions || [];
                    const links = attrs.map(a => a.web).filter(w => w?.uri && w?.title);
                    if (links.length > 0) {
                        document.getElementById('swiss-pdf-sources').innerHTML = links.map(l => `
                            <li><strong>${l.title}</strong> — <a href="${l.uri}" target="_blank" class="underline text-rose-600">${l.uri}</a></li>
                        `).join('');
                    }
                    swissNotify('Investigación y fuentes actualizadas.');
                }
            } catch (e) {
                swissNotify('Contenido base listo para exportar a PDF.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="search" class="w-4 h-4"></i><span>Investigar Fuentes IA</span>`;
                lucide.createIcons();
            }
        }

        function recalcSwissScript() {
            const txt = document.getElementById('swiss-script-editor').value.trim();
            const words = txt ? txt.split(/\s+/).length : 0;
            const secs = Math.round((words / 135) * 60);
            const m = Math.floor(secs / 60);
            const s = secs % 60;
            document.getElementById('swiss-words').textContent = `${words} palabras`;
            document.getElementById('swiss-time').textContent = `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')} / 02:00 MAX`;
        }

        async function generateSwissScript() {
            const btn = document.getElementById('btn-swiss-script');
            btn.disabled = true;
            btn.innerHTML = `<span>Generando...</span>`;

            try {
                const payload = {
                    contents: [{
                        parts: [{
                            text: "Escribe un guion claro en primera persona de 215 palabras (menos de 2 minutos) para un video educativo con avatar y voz clonada sobre la Superinteligencia en la era de la Singularidad, explicando cómo la IA deja de ser herramienta para mejorarse a sí misma sin ayuda humana y citando a Elon Musk. Solo texto hablado."
                        }]
                    }]
                };
                const data = await callSwissGemini(payload);
                const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (text) {
                    document.getElementById('swiss-script-editor').value = text.trim();
                    recalcSwissScript();
                    swissNotify('Nuevo guion generado.');
                }
            } catch (e) {
                swissNotify('Edita el guion directamente en el recuadro.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="sparkles" class="w-4 h-4"></i><span>Nuevo Guion con IA</span>`;
                lucide.createIcons();
            }
        }

        function copySwissScript() {
            const el = document.getElementById('swiss-script-editor');
            el.select();
            document.execCommand('copy');
            swissNotify('Guion copiado al portapapeles.');
        }

        let swissSpeaking = false;
        function speakSwissScript() {
            if (!('speechSynthesis' in window)) return swissNotify('Voz no soportada en este navegador.');
            const btn = document.getElementById('btn-swiss-speak');
            if (swissSpeaking) {
                window.speechSynthesis.cancel();
                swissSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i><span>Escuchar Lectura Demo</span>`;
                lucide.createIcons();
                return;
            }
            const u = new SpeechSynthesisUtterance(document.getElementById('swiss-script-editor').value);
            u.lang = 'es-ES';
            u.onend = () => {
                swissSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i><span>Escuchar Lectura Demo</span>`;
                lucide.createIcons();
            };
            swissSpeaking = true;
            btn.innerHTML = `<i data-lucide="square" class="w-4 h-4"></i><span>Detener Voz</span>`;
            lucide.createIcons();
            window.speechSynthesis.speak(u);
        }

        function updateSwissPDFMeta() {
            document.getElementById('pdf-meta-author').textContent = document.getElementById('swiss-student').value || 'Estudiante';
            document.getElementById('pdf-meta-course').textContent = document.getElementById('swiss-course').value || 'Inteligencia Artificial';
        }

        function exportSwissPDF() {
            const doc = document.getElementById('swiss-pdf-document');
            swissNotify('Generando informe .PDF...');
            const opt = {
                margin: 0.45,
                filename: 'Exposicion_Singularidad_Superinteligencia.pdf',
                image: { type: 'jpeg', quality: 0.98 },
                html2canvas: { scale: 2 },
                jsPDF: { unit: 'in', format: 'letter', orientation: 'portrait' }
            };
            html2pdf().set(opt).from(doc).save().then(() => {
                swissNotify('¡PDF descargado correctamente!');
            }).catch(() => window.print());
        }

        window.onload = function() {
            recalcSwissScript();
        };
    </script>
</body>
</html>