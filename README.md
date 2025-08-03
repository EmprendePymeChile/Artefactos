<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cotizador de Sistemas Fotovoltaicos - 2025</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

    <style>
        :root {
            --corp-blue: #1e40af; /* Tailwind blue-800 */
            --corp-blue-light: #3b82f6; /* Tailwind blue-500 */
            --corp-teal: #0d9488; /* Tailwind teal-600 */
        }
        body {
            font-family: 'Inter', sans-serif;
            background-color: transparent; /* For embedding on a colored background */
            color: #E5E7EB; /* Default text color light gray for dark backgrounds */
        }
        .step-card {
            transition: all 0.3s ease-in-out;
            border: 1px solid #4B5563; /* Darker border for contrast */
            background-color: rgba(17, 24, 39, 0.6); /* Darker, slightly transparent */
            backdrop-filter: blur(10px);
        }
        .result-section {
            display: none;
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .appliance-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.5rem 0;
            border-bottom: 1px solid #4B5563;
        }
        .form-input, .form-select {
            @apply w-full p-3 border border-gray-600 rounded-lg shadow-sm focus:ring-2 focus:ring-blue-400 focus:border-blue-400 transition duration-150 ease-in-out bg-gray-900 text-white;
        }
        label {
            @apply text-gray-300;
        }
        .btn-primary {
            @apply w-full bg-blue-600 text-white font-bold py-3 px-4 rounded-lg hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 transition-transform transform hover:scale-105 shadow-md;
        }
        .btn-secondary {
             @apply w-full bg-teal-600 text-white font-bold py-3 px-4 rounded-lg hover:bg-teal-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-teal-500 transition-transform transform hover:scale-105 shadow-md;
        }
        .info-icon {
            cursor: help;
            position: relative;
            display: inline-block;
            margin-left: 8px;
            color: #9CA3AF;
        }
        .tooltip {
            visibility: hidden;
            width: 260px;
            background-color: #1F2937;
            color: #fff;
            text-align: left;
            border-radius: 6px;
            padding: 10px 14px;
            position: absolute;
            z-index: 10;
            bottom: 130%;
            left: 50%;
            margin-left: -130px;
            opacity: 0;
            transition: opacity 0.3s;
            font-size: 0.85rem;
            line-height: 1.5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            font-weight: 400;
        }
        .info-icon:hover .tooltip {
            visibility: visible;
            opacity: 1;
        }
        .tab-button {
            @apply flex-1 p-2 rounded-md text-gray-300 font-semibold transition-colors duration-200;
        }
        .tab-button.active {
            @apply bg-blue-700 text-white shadow;
        }
        h2 {
             @apply text-white;
        }
        h2 .step-number {
             @apply bg-blue-600 text-white rounded-full h-8 w-8 text-lg flex items-center justify-center mr-4 flex-shrink-0;
        }
        #quoteLogSection th, #testLogSection th { @apply text-left p-3 bg-gray-700 text-white; }
        #quoteLogSection td, #testLogSection td { @apply p-3 border-b border-gray-600 text-gray-300; }
        .result-section header {
             background-color: rgba(30, 64, 175, 0.8) !important;
        }
        #quoteContent {
            background-color: rgba(17, 24, 39, 0.7) !important;
        }
        .bg-gray-100 {
            background-color: rgba(55, 65, 81, 0.5) !important;
        }
        #quoteContent .text-gray-600 {
            color: #D1D5DB !important;
        }
         #quoteContent .text-gray-900, #quoteContent .text-gray-700 {
            color: #F9FAFB !important;
        }
         #quoteContent .text-blue-800 {
            color: #93C5FD !important;
        }
        #quoteContent .border-blue-200 {
            border-color: #3b82f6 !important;
        }
        .bg-blue-100 {
            background-color: rgba(30, 58, 138, 0.5) !important;
        }
        .text-blue-900 {
             color: #EFF6FF !important;
        }
        #costsTable .font-semibold {
             color: white !important;
        }
        #normativeChecklist svg {
            color: var(--corp-teal);
        }
    </style>
</head>
<body class="text-gray-200">

    <!-- Header -->
    <header class="bg-transparent mb-6">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 py-2">
            <div class="flex items-center justify-between">
                <!-- Company Names -->
                <div class="flex items-center space-x-3">
                     <p class="text-sm font-bold text-white">EMPRENDEPYME.CL</p>
                     <div class="border-l border-gray-500 h-6"></div>
                     <p class="text-sm font-bold text-teal-400">GGP MEDIOS Y ELECTRONICA</p>
                </div>
                <div class="text-right">
                    <h1 class="text-xl sm:text-2xl font-bold text-white">Cotizador Solar Profesional</h1>
                </div>
            </div>
        </div>
    </header>

    <main class="container mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div class="max-w-4xl mx-auto">
            
            <p class="text-center text-lg mb-8 text-gray-300">Siga estos 5 simples pasos para obtener una cotización técnica y financiera para su proyecto solar.</p>
            
            <!-- Paso 0: Client Information -->
            <section id="step0" class="step-card p-6 sm:p-8 rounded-xl shadow-lg mb-8">
                <h2 class="text-2xl font-bold mb-6 border-b-2 border-gray-700 pb-4 flex items-center">
                    <span class="step-number">1</span>
                    Información del Cliente
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label for="clientName" class="block text-md font-medium mb-2">Nombre Completo</label>
                        <input type="text" id="clientName" class="form-input" placeholder="Ej: Irma Flores">
                    </div>
                     <div>
                        <label for="clientEmail" class="block text-md font-medium mb-2">Correo Electrónico</label>
                        <input type="email" id="clientEmail" class="form-input" placeholder="Ej: irma.flores@email.com">
                    </div>
                </div>
            </section>

            <!-- Paso 1: Tipo de Sistema y Consumo -->
            <section id="step1" class="step-card p-6 sm:p-8 rounded-xl shadow-lg mb-8">
                <h2 class="text-2xl font-bold mb-6 border-b-2 border-gray-700 pb-4 flex items-center">
                    <span class="step-number">2</span>
                    Tipo de Sistema y Consumo Eléctrico
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label for="systemType" class="block text-md font-medium mb-2">Tipo de Sistema Fotovoltaico</label>
                        <select id="systemType" class="form-select">
                            <option value="ongrid">On-Grid (Conectado a la Red)</option>
                            <option value="offgrid">Off-Grid (Aislado)</option>
                            <option value="hibrido">Híbrido (Red con Baterías)</option>
                        </select>
                    </div>
                    <div>
                        <label for="surplusRateType" class="block text-md font-medium mb-2">Tipo de Tarifa Excedentes</label>
                         <select id="surplusRateType" class="form-select">
                            <option value="residencial">Residencial (BT1)</option>
                            <option value="comercial">Comercial (AT4.3)</option>
                        </select>
                    </div>
                </div>
                <div class="mt-8">
                    <label class="block text-md font-medium mb-2">¿Cómo desea ingresar su consumo?</label>
                    <div class="flex border border-gray-700 rounded-lg p-1 bg-gray-900">
                        <button id="tabManual" class="tab-button active" onclick="toggleConsumptionMode('manual')">Manual (Boleta)</button>
                        <button id="tabAppliances" class="tab-button" onclick="toggleConsumptionMode('appliances')">Por Electrodomésticos</button>
                    </div>
                    
                    <div id="manualInput" class="mt-4">
                        <label for="monthlyConsumption" class="block text-sm font-medium">Consumo Mensual (kWh)</label>
                        <input type="number" id="monthlyConsumption" class="form-input mt-1" placeholder="Ej: 350">
                        <p class="text-xs text-gray-400 mt-1">Ingrese el consumo promedio que aparece en su boleta de electricidad.</p>
                    </div>

                    <div id="appliancesInput" class="mt-4 hidden">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-x-6" id="appliancesList"></div>
                        <div class="mt-4 p-4 bg-blue-900 bg-opacity-30 border border-blue-500 rounded-lg text-center">
                            <p class="font-medium text-gray-200">Consumo Calculado:</p>
                            <p id="calculatedConsumption" class="text-2xl font-bold text-blue-300">0 kWh/mes</p>
                        </div>
                    </div>
                </div>
            </section>
            
            <!-- Paso 2: Detalles del Sitio -->
            <section id="step2" class="step-card p-6 sm:p-8 rounded-xl shadow-lg mb-8">
                 <h2 class="text-2xl font-bold mb-6 border-b-2 border-gray-700 pb-4 flex items-center">
                    <span class="step-number">3</span>
                    Detalles del Sitio de Instalación
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label for="roofType" class="block text-md font-medium mb-2">Tipo de Cubierta</label>
                        <select id="roofType" class="form-select">
                            <option value="metalica">Chapa Metálica / Panel Sándwich</option>
                            <option value="teja">Teja (Asfáltica, Arcilla)</option>
                            <option value="losa">Losa de Hormigón</option>
                             <option value="fibrocemento">Pizarreño / Fibrocemento</option>
                            <option value="suelo">Instalación en Suelo</option>
                        </select>
                    </div>
                     <div>
                        <label for="roofOrientation" class="block text-md font-medium mb-2">Orientación del Techo</label>
                        <select id="roofOrientation" class="form-select">
                            <option value="norte">Norte</option>
                            <option value="nororiente">Nororiente</option>
                            <option value="norponiente">Norponiente</option>
                            <option value="oriente_poniente">Oriente / Poniente</option>
                            <option value="sur">Sur</option>
                        </select>
                    </div>
                    <div>
                        <label for="roofInclination" class="block text-md font-medium mb-2">Inclinación Aproximada</label>
                        <select id="roofInclination" class="form-select">
                             <option value="optima">Óptima (se calcula)</option>
                            <option value="plano">Plano (0-5°)</option>
                            <option value="baja">Baja (6-20°)</option>
                            <option value="media">Media (21-35°)</option>
                        </select>
                    </div>
                    <div>
                        <label for="shadingLevel" class="block text-md font-medium mb-2">Nivel de Sombras</label>
                        <select id="shadingLevel" class="form-select">
                            <option value="ninguna">Ninguna / Mínima</option>
                            <option value="ligera">Ligera (sombras parciales)</option>
                            <option value="fuerte">Fuerte (objetos cercanos)</option>
                        </select>
                    </div>
                </div>
            </section>


            <!-- Paso 3: Ubicación Geográfica -->
            <section id="step3" class="step-card p-6 sm:p-8 rounded-xl shadow-lg mb-8">
                <h2 class="text-2xl font-bold mb-6 border-b-2 border-gray-700 pb-4 flex items-center">
                    <span class="step-number">4</span>
                    Ubicación Geográfica
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label for="region" class="block text-md font-medium mb-2">Región</label>
                        <select id="region" class="form-select"></select>
                    </div>
                    <div>
                        <label for="commune" class="block text-md font-medium mb-2">Comuna</label>
                        <select id="commune" class="form-select"></select>
                    </div>
                </div>
            </section>
            
            <!-- Paso 4: Botones de Acción -->
            <section id="step4" class="step-card p-6 sm:p-8 rounded-xl shadow-lg mb-8">
                 <h2 class="text-2xl font-bold mb-6 border-b-2 border-gray-700 pb-4 flex items-center">
                    <span class="step-number">5</span>
                    Calcular y Cotizar
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-end">
                    <div>
                        <button id="btnRecommendPower" class="btn-primary">Obtener Potencia Recomendada</button>
                    </div>
                    <div id="recommendedPowerSelection" class="hidden">
                        <label for="powerOptions" class="block text-md font-medium mb-2">Potencia del Sistema (kWp)</label>
                        <select id="powerOptions" class="form-select"></select>
                    </div>
                </div>
                <div class="mt-6">
                    <button id="btnCalculateQuote" class="btn-primary" disabled>Calcular Cotización Final</button>
                </div>
            </section>
            
            <!-- Modal de error -->
            <div id="errorModal" class="fixed inset-0 bg-gray-600 bg-opacity-50 overflow-y-auto h-full w-full hidden z-50">
                <div class="relative top-20 mx-auto p-5 border w-96 shadow-lg rounded-md bg-white">
                    <div class="mt-3 text-center">
                        <div class="mx-auto flex items-center justify-center h-12 w-12 rounded-full bg-red-100">
                            <svg class="h-6 w-6 text-red-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                            </svg>
                        </div>
                        <h3 class="text-lg leading-6 font-medium text-gray-900 mt-2">Error</h3>
                        <div class="mt-2 px-7 py-3">
                            <p id="errorMessage" class="text-sm text-gray-500"></p>
                        </div>
                        <div class="items-center px-4 py-3">
                            <button id="closeErrorModal" class="px-4 py-2 bg-red-500 text-white text-base font-medium rounded-md w-full shadow-sm hover:bg-red-600 focus:outline-none focus:ring-2 focus:ring-red-300">
                                Cerrar
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Modal de Clave de Acceso -->
            <div id="passwordModal" class="fixed inset-0 bg-gray-800 bg-opacity-75 flex items-center justify-center hidden z-50">
                <div class="bg-white p-8 rounded-lg shadow-2xl w-full max-w-sm">
                    <div class="text-center">
                        <div class="mx-auto flex items-center justify-center h-12 w-12 rounded-full bg-blue-100">
                            <svg class="h-6 w-6 text-blue-600" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 10-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 002.25-2.25v-6.75a2.25 2.25 0 00-2.25-2.25H6.75a2.25 2.25 0 00-2.25 2.25v6.75a2.25 2.25 0 002.25 2.25z" />
                            </svg>
                        </div>
                        <h3 class="text-lg leading-6 font-medium text-gray-900 mt-4">Acceso Restringido</h3>
                        <div class="mt-4 px-2">
                            <p class="text-sm text-gray-500 mb-4">Esta sección es para uso interno. Por favor, ingrese la clave para ver los registros.</p>
                            <input type="password" id="passwordInput" class="form-input text-center tracking-widest text-gray-900" placeholder="****">
                            <p id="passwordError" class="text-red-500 text-xs mt-2 hidden">Clave incorrecta. Intente de nuevo.</p>
                        </div>
                    </div>
                    <div class="mt-6 flex justify-end space-x-4">
                        <button id="closePasswordModal" class="px-4 py-2 bg-gray-300 text-gray-800 text-sm font-medium rounded-md shadow-sm hover:bg-gray-400 focus:outline-none focus:ring-2 focus:ring-gray-300">
                            Cancelar
                        </button>
                        <button id="submitPassword" class="px-4 py-2 bg-blue-600 text-white text-sm font-medium rounded-md shadow-sm hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500">
                            Acceder
                        </button>
                    </div>
                </div>
            </div>

            <!-- Sección de Resultados -->
            <div id="results" class="result-section">
                <header class="p-6 rounded-t-xl mt-12 text-white" style="background-color: rgba(30, 64, 175, 0.8);">
                    <h2 id="quoteHeader" class="text-3xl font-bold">Cotización Detallada del Sistema Fotovoltaico</h2>
                    <p>Basado en los datos proporcionados, esta es su cotización personalizada para 2025.</p>
                </header>
                
                <div id="quoteContent" class="p-6 sm:p-8 rounded-b-xl shadow-lg" style="background-color: rgba(17, 24, 39, 0.7); backdrop-filter: blur(10px);">

                    <!-- Resumen General -->
                    <section class="mb-8">
                        <h3 class="text-xl font-bold mb-4 border-b-2 border-blue-400 pb-2">Resumen del Proyecto</h3>
                        <div class="grid grid-cols-2 md:grid-cols-3 gap-4 text-center">
                            <div class="p-4 rounded-lg" style="background-color: rgba(55, 65, 81, 0.5);"><p class="text-sm text-gray-400">Tipo de Sistema</p><p id="summarySystemType" class="text-lg font-semibold text-blue-300"></p></div>
                            <div class="p-4 rounded-lg" style="background-color: rgba(55, 65, 81, 0.5);"><p class="text-sm text-gray-400">Potencia Instalada</p><p id="summaryPower" class="text-lg font-semibold text-blue-300"></p></div>
                            <div class="p-4 rounded-lg" style="background-color: rgba(55, 65, 81, 0.5);"><p class="text-sm text-gray-400">Ubicación</p><p id="summaryLocation" class="text-lg font-semibold text-blue-300"></p></div>
                            <div class="p-4 rounded-lg" style="background-color: rgba(55, 65, 81, 0.5);"><p class="text-sm text-gray-400">Consumo Mensual</p><p id="summaryConsumption" class="text-lg font-semibold text-blue-300"></p></div>
                            <div class="p-4 rounded-lg" style="background-color: rgba(55, 65, 81, 0.5);"><p class="text-sm text-gray-400">Área Estimada</p><p id="summaryArea" class="text-lg font-semibold text-blue-300"></p></div>
                             <div class="p-4 rounded-lg" style="background-color: rgba(55, 65, 81, 0.5);"><p class="text-sm text-gray-400">Generación Anual</p><p id="summaryAnnualGeneration" class="text-lg font-semibold text-blue-300"></p></div>
                        </div>
                    </section>
                    
                     <!-- Análisis Financiero -->
                    <section class="mb-8">
                         <h3 class="text-xl font-bold mb-4 border-b-2 border-blue-400 pb-2">Análisis Financiero y Rendimiento</h3>
                         <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                             <div>
                                <ul class="space-y-3">
                                    <li class="flex justify-between items-center"><span class="font-medium">Ahorro Anual Estimado:</span> <strong id="annualSavings" class="text-2xl font-bold text-teal-400"></strong></li>
                                    <li class="flex justify-between items-center"><span class="font-medium">Período de Recupero (Payback):</span> <strong id="paybackPeriod" class="text-lg font-semibold text-blue-300"></strong></li>
                                    <li class="flex justify-between items-center"><span class="font-medium">Retorno de la Inversión (ROI Simple):</span> <strong id="roi" class="text-lg font-semibold text-blue-300"></strong></li>
                                </ul>
                                <div class="mt-6">
                                    <h4 class="font-bold text-md mb-2">Desglose de la Inversión</h4>
                                    <div class="h-48"><canvas id="costBreakdownChart"></canvas></div>
                                </div>
                            </div>
                            <div>
                                <h4 class="font-bold text-md mb-2">Generación vs. Consumo Mensual (kWh)</h4>
                                <div class="h-64"><canvas id="generationChart"></canvas></div>
                            </div>
                         </div>
                    </section>


                    <!-- Desglose de Costos -->
                    <section class="mb-8">
                        <h3 class="text-xl font-bold mb-4 border-b-2 border-blue-400 pb-2">Desglose de Costos (CLP)</h3>
                        <table class="w-full text-left">
                            <tbody id="costsTable"></tbody>
                            <tfoot>
                                <tr style="background-color: rgba(30, 58, 138, 0.5);"><td class="p-3 font-bold text-lg text-blue-200">Total Proyecto</td><td id="totalCost" class="p-3 text-right font-bold text-lg text-blue-200"></td></tr>
                            </tfoot>
                        </table>
                    </section>

                    <!-- Desglose de Materiales -->
                    <section class="mb-8">
                        <h3 class="text-xl font-bold mb-4 border-b-2 border-blue-400 pb-2">Desglose de Materiales y Equipos</h3>
                        <div class="overflow-x-auto">
                            <table class="w-full text-left">
                                <thead class="bg-gray-700 text-white">
                                    <tr><th class="p-3">Ítem</th><th class="p-3 text-center">Cantidad</th><th class="p-3 text-right">Precio Unitario (CLP)</th><th class="p-3 text-right">Subtotal (CLP)</th></tr>
                                </thead>
                                <tbody id="materialsTable"></tbody>
                            </table>
                        </div>
                    </section>
                    
                    <!-- Supuestos -->
                    <section class="mb-8">
                        <h3 class="text-xl font-bold mb-4 border-b-2 border-blue-400 pb-2">Supuestos y Consideraciones</h3>
                        <ul id="assumptionsList" class="list-disc list-inside space-y-2 text-sm text-gray-400"></ul>
                    </section>


                    <!-- Checklist Normativo -->
                    <section>
                        <h3 class="text-xl font-bold mb-4 border-b-2 border-blue-400 pb-2">Checklist Normativo y de Calidad</h3>
                        <ul id="normativeChecklist" class="space-y-3"></ul>
                    </section>
                </div>
                <div class="p-6 text-center">
                    <button id="btnDownloadPDF" class="btn-primary inline-block w-auto px-6">
                        Descargar PDF
                    </button>
                </div>
            </div>

            <!-- Admin Section -->
            <div class="mt-12 text-center">
                <button id="toggleAdminBtn" class="btn-secondary w-full max-w-sm mx-auto block">Panel de Administración</button>
                <div id="adminPanel" class="hidden mt-4">
                     <!-- Registro de Cotizaciones -->
                    <section id="quoteLogSection" class="hidden mt-8 step-card p-6 sm:p-8 rounded-xl shadow-lg">
                        <h2 class="text-2xl font-bold mb-6 border-b-2 border-gray-700 pb-4">Registro Interno de Cotizaciones</h2>
                        <div id="loadingLog" class="text-center p-4">Cargando registros...</div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-sm">
                                <thead>
                                    <tr>
                                        <th>Fecha</th>
                                        <th>Cliente</th>
                                        <th>Correo</th>
                                        <th>Potencia</th>
                                        <th>Sistema</th>
                                        <th>Costo Total</th>
                                    </tr>
                                </thead>
                                <tbody id="quoteLogBody">
                                    <!-- Quote logs will be inserted here -->
                                </tbody>
                            </table>
                        </div>
                    </section>
                     <!-- Entorno de Pruebas -->
                    <section id="testEnvironmentSection" class="hidden mt-8 step-card p-6 sm:p-8 rounded-xl shadow-lg">
                         <h2 class="text-2xl font-bold mb-6 border-b-2 border-gray-700 pb-4">Modo de Pruebas de Sistema</h2>
                         <button id="runTestsBtn" class="btn-primary w-full max-w-sm mx-auto block">Ejecutar Pruebas de Sistema</button>
                         <div id="testLog" class="mt-4 text-left text-xs font-mono bg-gray-900 p-4 rounded-lg max-h-96 overflow-y-auto">
                            <!-- Test results will be appended here -->
                         </div>
                    </section>
                </div>
             </div>
        </div>
    </main>
    
    <footer class="mt-12 py-6">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 text-center">
             <div class="flex items-center justify-center space-x-4 mb-4">
                 <p class="text-sm font-semibold text-gray-400">EMPRENDEPYME.CL</p>
                 <div class="border-l border-gray-600 h-6"></div>
                 <p class="text-sm font-semibold text-gray-400">GGP MEDIOS Y ELECTRONICA</p>
            </div>
            <p class="text-xs text-gray-500">&copy; 2025 Cotizador Solar Chile. Todos los derechos reservados.</p>
            <p class="text-xs text-gray-500 mt-1">Una herramienta creada por un Ingeniero Eléctrico experto en ERNC.</p>
        </div>
    </footer>
    
    <script type="module">
        // Import Firebase modules
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getFirestore, collection, addDoc, onSnapshot, query, setLogLevel, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        import { getAuth, signInAnonymously } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";

        // Firebase Initialization
        let db, auth;
        try {
            const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
            if (Object.keys(firebaseConfig).length > 0) {
                const app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);
                setLogLevel('debug');

                signInAnonymously(auth).then(() => {
                    console.log("Signed in anonymously.");
                    loadQuotes();
                }).catch((error) => {
                    console.error("Anonymous sign-in failed:", error);
                });
            } else {
                 console.error("Firebase config not found.");
            }
        } catch (e) {
            console.error("Error initializing Firebase:", e);
        }

        async function saveQuoteToFirestore(quoteData) {
            if (!db) {
                console.error("Firestore is not initialized.");
                return;
            }
            try {
                const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
                const quoteWithTimestamp = { ...quoteData, createdAt: serverTimestamp() };
                const docRef = await addDoc(collection(db, `artifacts/${appId}/public/data/quotes_log`), quoteWithTimestamp);
                console.log("Document written with ID: ", docRef.id);
            } catch (e) {
                console.error("Error adding document: ", e);
            }
        }
        
        function loadQuotes() {
            if (!db) return;
            const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
            const logBody = document.getElementById('quoteLogBody');
            const loadingEl = document.getElementById('loadingLog');

            const q = query(collection(db, `artifacts/${appId}/public/data/quotes_log`));

            onSnapshot(q, (querySnapshot) => {
                loadingEl.style.display = 'none';
                logBody.innerHTML = '';
                const quotes = [];
                querySnapshot.forEach((doc) => {
                    quotes.push(doc.data());
                });

                quotes.sort((a, b) => {
                    const dateA = a.createdAt ? a.createdAt.toDate() : new Date(0);
                    const dateB = b.createdAt ? b.createdAt.toDate() : new Date(0);
                    return dateB - dateA;
                });

                quotes.forEach((data) => {
                    const row = document.createElement('tr');
                    row.className = 'hover:bg-gray-800';
                    const formattedDate = data.createdAt ? data.createdAt.toDate().toLocaleString('es-CL') : 'N/A';
                    
                    row.innerHTML = `
                        <td>${formattedDate}</td>
                        <td>${data.clientName || 'N/A'}</td>
                        <td>${data.clientEmail || 'N/A'}</td>
                        <td>${data.power} kWp</td>
                        <td>${data.systemType}</td>
                        <td class="font-semibold">${window.formatCurrency(data.totalCost)}</td>
                    `;
                    logBody.appendChild(row);
                });
            }, (error) => {
                console.error("Error loading quotes:", error);
                loadingEl.textContent = 'Error al cargar los registros.';
            });
        }
        
        window.saveQuote = saveQuoteToFirestore;
    </script>

    <script>
    const data = {
        powerOptions: [3, 5, 8, 10, 15, 20],
        costs: {
            ongrid: { base_inverter: 290000, bos: 300000, soft: 100000, engineering_cert_rate: 0.05 },
            offgrid: { base_inverter: 350000, bos: 500000, soft: 150000, engineering_cert_rate: 0.04 },
            hibrido: { base_inverter: 400000, bos: 600000, soft: 200000, engineering_cert_rate: 0.06 },
        },
        labor: { upTo10kW: 2500000, over10kW: 3000000 },
        regionalSolarFactors: {
            "Arica y Parinacota": 180, "Tarapacá": 175, "Antofagasta": 170, "Atacama": 160, "Coquimbo": 150, "Valparaíso": 135, "Metropolitana de Santiago": 130, "Libertador General Bernardo O'Higgins": 125, "Maule": 120, "Ñuble": 115, "Biobío": 110, "La Araucanía": 105, "Los Ríos": 100, "Los Lagos": 95, "Aysén del General Carlos Ibáñez del Campo": 90, "Magallanes y de la Antártica Chilena": 85
        },
        orientationFactors: { norte: 1.0, nororiente: 0.95, norponiente: 0.95, oriente_poniente: 0.88, sur: 0.75 },
        inclinationFactors: { optima: 1.05, plano: 0.9, baja: 0.95, media: 1.0 },
        shadingFactors: { ninguna: 1.0, ligera: 0.85, fuerte: 0.65 },
        autoconsumoFactor: { offgrid: 1.0, ongrid: 0.6, hibrido: 0.8 },
        surplusRates: { residencial: 60, comercial: 110 },
        electricityCost: { residencial: 150, comercial: 130 },
        materials: {
            module: { name: 'Módulo FV 550 Wp Monocristalino', power: 550, price: 165000 },
            battery: { name: 'Batería Litio 5kWh (LiFePO4)', capacity: 5, price: 1250000 },
            structure: { name: 'Estructura Coplanar', price_per_panel: 17000 },
            cable: { name: 'Cable solar 4 mm²', pricePerMeter: 2238 },
            connector: { name: 'Conector MC4', price: 2125 },
        },
        appliances: [
            { name: "Refrigerador", power: 150, hours: 24 }, { name: "Freezer", power: 200, hours: 24 }, { name: "Congelador", power: 250, hours: 24 }, { name: "Lavadora", power: 500, hours: 1 }, { name: "Secadora", power: 2000, hours: 1 }, { name: "Lavavajillas", power: 1200, hours: 1.5 }, { name: "Microondas", power: 1200, hours: 0.25 }, { name: "Horno Eléctrico", power: 1800, hours: 0.5 }, { name: "Televisor LED", power: 100, hours: 4 }, { name: "Computador", power: 200, hours: 8 }, { name: "Router WiFi", power: 10, hours: 24 }, { name: "Iluminación LED (por ampolleta)", power: 10, hours: 6 }, { name: "Aire Acondicionado", power: 1500, hours: 3 }, { name: "Ventilador", power: 75, hours: 4 }, { name: "Bomba de agua (pequeña)", power: 200, hours: 1 }, { name: "Bomba de agua (mediana)", power: 500, hours: 1 }, { name: "Bomba de agua (grande)", power: 1000, hours: 1 }, { name: "Calefón eléctrico", power: 3000, hours: 0.5 }, { name: "Carga celular", power: 5, hours: 2 }, { name: "Carga laptop", power: 60, hours: 4 },
        ],
        locations: {
            "Arica y Parinacota": ["Arica", "Camarones", "Putre", "General Lagos"], "Tarapacá": ["Iquique", "Alto Hospicio", "Pozo Almonte", "Camiña", "Colchane", "Huara", "Pica"], "Antofagasta": ["Antofagasta", "Mejillones", "Sierra Gorda", "Taltal", "Calama", "Ollagüe", "San Pedro de Atacama", "Tocopilla", "María Elena"], "Atacama": ["Copiapó", "Caldera", "Tierra Amarilla", "Chañaral", "Diego de Almagro", "Vallenar", "Alto del Carmen", "Freirina", "Huasco"], "Coquimbo": ["La Serena", "Coquimbo", "Andacollo", "La Higuera", "Paiguano", "Vicuña", "Illapel", "Canela", "Los Vilos", "Salamanca", "Ovalle", "Combarbalá", "Monte Patria", "Punitaqui", "Río Hurtado"], "Valparaíso": ["Valparaíso", "Casablanca", "Concón", "Juan Fernández", "Puchuncaví", "Quintero", "Viña del Mar", "Isla de Pascua", "Los Andes", "Calle Larga", "Rinconada", "San Esteban", "La Ligua", "Cabildo", "Papudo", "Petorca", "Zapallar", "Quillota", "Calera", "Hijuelas", "La Cruz", "Nogales", "San Antonio", "Algarrobo", "Cartagena", "El Quisco", "El Tabo", "Santo Domingo", "San Felipe", "Catemu", "Llaillay", "Panquehue", "Putaendo", "Santa María", "Quilpué", "Limache", "Olmué", "Villa Alemana"], "Metropolitana de Santiago": ["Santiago", "Cerrillos", "Cerro Navia", "Conchalí", "El Bosque", "Estación Central", "Huechuraba", "Independencia", "La Cisterna", "La Florida", "La Granja", "La Pintana", "La Reina", "Las Condes", "Lo Barnechea", "Lo Espejo", "Lo Prado", "Macul", "Maipú", "Ñuñoa", "Pedro Aguirre Cerda", "Peñalolén", "Providencia", "Pudahuel", "Quilicura", "Quinta Normal", "Recoleta", "Renca", "San Joaquín", "San Miguel", "San Ramón", "Vitacura", "Puente Alto", "Pirque", "San José de Maipo", "Colina", "Lampa", "Tiltil", "San Bernardo", "Buin", "Calera de Tango", "Paine", "Melipilla", "Alhué", "Curacaví", "María Pinto", "San Pedro", "Talagante", "El Monte", "Isla de Maipo", "Padre Hurtado", "Peñaflor"], "Libertador General Bernardo O'Higgins": ["Rancagua", "Codegua", "Coinco", "Coltauco", "Doñihue", "Graneros", "Las Cabras", "Machalí", "Malloa", "Mostazal", "Olivar", "Peumo", "Pichidegua", "Quinta de Tilcoco", "Rengo", "Requínoa", "San Vicente", "Pichilemu", "La Estrella", "Litueche", "Marchihue", "Navidad", "Paredones", "San Fernando", "Chépica", "Chimbarongo", "Lolol", "Nancagua", "Palmilla", "Peralillo", "Placilla", "Pumanque", "Santa Cruz"], "Maule": ["Talca", "Constitución", "Curepto", "Empedrado", "Maule", "Pelarco", "Pencahue", "Río Claro", "San Clemente", "San Rafael", "Cauquenes", "Chanco", "Pelluhue", "Curicó", "Hualañé", "Licantén", "Molina", "Rauco", "Romeral", "Sagrada Familia", "Teno", "Vichuquén", "Linares", "Colbún", "Longaví", "Parral", "Retiro", "San Javier", "Villa Alegre", "Yerbas Buenas"], "Ñuble": ["Cobquecura", "Coelemu", "Ninhue", "Portezuelo", "Quirihue", "Ránquil", "Treguaco", "Bulnes", "Chillán Viejo", "Chillán", "El Carmen", "Pemuco", "Pinto", "Quillón", "San Ignacio", "Yungay", "Coihueco", "Ñiquén", "San Carlos", "San Fabián", "San Nicolás"], "Biobío": ["Concepción", "Coronel", "Chiguayante", "Florida", "Hualqui", "Lota", "Penco", "San Pedro de la Paz", "Santa Juana", "Talcahuano", "Tomé", "Hualpén", "Lebu", "Arauco", "Cañete", "Contulmo", "Curanilahue", "Los Álamos", "Tirúa", "Los Ángeles", "Antuco", "Cabrero", "Laja", "Mulchén", "Nacimiento", "Negrete", "Quilaco", "Quilleco", "San Rosendo", "Santa Bárbara", "Tucapel", "Yumbel", "Alto Biobío"], "La Araucanía": ["Temuco", "Carahue", "Cunco", "Curarrehue", "Freire", "Galvarino", "Gorbea", "Lautaro", "Loncoche", "Melipeuco", "Nueva Imperial", "Padre las Casas", "Perquenco", "Pitrufquén", "Pucón", "Saavedra", "Teodoro Schmidt", "Toltén", "Vilcún", "Villarrica", "Cholchol", "Angol", "Collipulli", "Curacautín", "Ercilla", "Lonquimay", "Los Sauces", "Lumaco", "Purén", "Renaico", "Traiguén", "Victoria"], "Los Ríos": ["Valdivia", "Corral", "Lanco", "Los Lagos", "Máfil", "Mariquina", "Paillaco", "Panguipulli", "La Unión", "Futrono", "Lago Ranco", "Río Bueno"], "Los Lagos": ["Puerto Montt", "Calbuco", "Cochamó", "Fresia", "Frutillar", "Los Muermos", "Llanquihue", "Maullín", "Puerto Varas", "Castro", "Ancud", "Chonchi", "Curaco de Vélez", "Dalcahue", "Puqueldón", "Queilén", "Quellón", "Quemchi", "Quinchao", "Osorno", "Puerto Octay", "Purranque", "Puyehue", "Río Negro", "San Juan de la Costa", "San Pablo", "Chaitén", "Futaleufú", "Hualaihué", "Palena"], "Aysén del General Carlos Ibáñez del Campo": ["Coyhaique", "Lago Verde", "Aysén", "Cisnes", "Guaitecas", "Cochrane", "O'Higgins", "Tortel", "Chile Chico", "Río Ibáñez"], "Magallanes y de la Antártica Chilena": ["Punta Arenas", "Laguna Blanca", "Río Verde", "San Gregorio", "Cabo de Hornos (Ex Navarino)", "Antártica", "Porvenir", "Primavera", "Timaukel", "Natales", "Torres del Paine"]
        },
    };

    let consumptionMode = 'manual';
    let generationChart, costChart;
    let allInputs, resultsEl, errorModal, errorMessageEl;

    document.addEventListener('DOMContentLoaded', () => {
        allInputs = document.querySelectorAll('.form-input, .form-select');
        resultsEl = document.getElementById('results');
        errorModal = document.getElementById('errorModal');
        errorMessageEl = document.getElementById('errorMessage');
        
        const toggleAdminBtn = document.getElementById('toggleAdminBtn');
        const passwordModal = document.getElementById('passwordModal');
        
        toggleAdminBtn.addEventListener('click', () => {
            document.getElementById('passwordInput').value = '';
            document.getElementById('passwordError').classList.add('hidden');
            passwordModal.classList.remove('hidden');
        });

        document.getElementById('closePasswordModal').addEventListener('click', () => {
            passwordModal.classList.add('hidden');
        });

        document.getElementById('submitPassword').addEventListener('click', () => {
            const passwordInput = document.getElementById('passwordInput');
            if (passwordInput.value === '3230') {
                passwordModal.classList.add('hidden');
                document.getElementById('adminPanel').classList.remove('hidden');
                document.getElementById('quoteLogSection').classList.remove('hidden');
                document.getElementById('testEnvironmentSection').classList.remove('hidden');
            } else {
                document.getElementById('passwordError').classList.remove('hidden');
            }
        });
        
        document.getElementById('runTestsBtn').addEventListener('click', runAutomatedTests);
        
        populateRegions();
        populatePowerOptions();
        createAppliancesList();
        document.getElementById('region').dispatchEvent(new Event('change'));

        document.getElementById('region').addEventListener('change', populateCommunes);
        document.getElementById('btnRecommendPower').addEventListener('click', handleRecommendPower);
        document.getElementById('btnCalculateQuote').addEventListener('click', handleCalculateQuote);
        document.getElementById('closeErrorModal').addEventListener('click', () => errorModal.classList.add('hidden'));
        document.getElementById('btnDownloadPDF').addEventListener('click', () => generateAndHandlePDF('download'));

        allInputs.forEach(input => {
            input.addEventListener('change', () => {
                resultsEl.style.display = 'none';
                document.getElementById('btnCalculateQuote').disabled = true;
            });
        });
    });

    function populateRegions() {
        const regionEl = document.getElementById('region');
        regionEl.innerHTML = Object.keys(data.locations).map(region => `<option value="${region}">${region}</option>`).join('');
    }

    function populateCommunes() {
        const regionEl = document.getElementById('region');
        const communeEl = document.getElementById('commune');
        const selectedRegion = regionEl.value;
        communeEl.innerHTML = (data.locations[selectedRegion] || []).map(commune => `<option value="${commune}">${commune}</option>`).join('');
    }

    function populatePowerOptions() {
        document.getElementById('powerOptions').innerHTML = data.powerOptions.map(p => `<option value="${p}">${p} kWp</option>`).join('');
    }
    
    function createAppliancesList() {
        document.getElementById('appliancesList').innerHTML = data.appliances.map((app, index) => `
            <div class="appliance-item">
                <label for="appliance-${index}" class="text-sm text-gray-300">${app.name} (${app.power}W)</label>
                <input type="number" id="appliance-${index}" data-index="${index}" min="0" value="0" class="form-input w-20 text-center" oninput="updateCalculatedConsumption()">
            </div>
        `).join('');
    }
    
    function toggleConsumptionMode(mode) {
        consumptionMode = mode;
        document.getElementById('manualInput').classList.toggle('hidden', mode !== 'manual');
        document.getElementById('appliancesInput').classList.toggle('hidden', mode !== 'appliances');
        document.getElementById('tabManual').classList.toggle('active', mode === 'manual');
        document.getElementById('tabAppliances').classList.toggle('active', mode === 'appliances');
    }
    
    function updateCalculatedConsumption() {
        document.getElementById('calculatedConsumption').textContent = `${calculateApplianceConsumption().toFixed(0)} kWh/mes`;
    }

    function showError(message) {
        errorMessageEl.textContent = message;
        errorModal.classList.remove('hidden');
    }
    
    window.formatCurrency = function(value) {
        return new Intl.NumberFormat('es-CL', { style: 'currency', currency: 'CLP' }).format(value);
    }

    function calculateApplianceConsumption() {
        return data.appliances.reduce((total, app, index) => {
            const quantity = parseInt(document.getElementById(`appliance-${index}`).value, 10) || 0;
            return total + (app.power * app.hours * quantity);
        }, 0) / 1000 * 30;
    }

    function getUserInputs() {
        const consumption = (consumptionMode === 'manual') 
            ? parseFloat(document.getElementById('monthlyConsumption').value)
            : calculateApplianceConsumption();

        if (isNaN(consumption) || consumption <= 0) {
            showError("Por favor, ingrese un valor de consumo válido.");
            return null;
        }

        return {
            consumption,
            systemType: document.getElementById('systemType').value,
            surplusRateType: document.getElementById('surplusRateType').value,
            region: document.getElementById('region').value,
            commune: document.getElementById('commune').value,
            roofOrientation: document.getElementById('roofOrientation').value,
            roofInclination: document.getElementById('roofInclination').value,
            shadingLevel: document.getElementById('shadingLevel').value,
            clientName: document.getElementById('clientName').value,
            clientEmail: document.getElementById('clientEmail').value
        };
    }

    function getAdjustedSolarFactor(inputs) {
        let baseFactor = data.regionalSolarFactors[inputs.region] || 120;
        baseFactor *= data.orientationFactors[inputs.roofOrientation] || 1.0;
        baseFactor *= data.inclinationFactors[inputs.roofInclination] || 1.0;
        baseFactor *= data.shadingFactors[inputs.shadingLevel] || 1.0;
        return baseFactor;
    }
    
    function calculateRecommendedPower(inputs) {
        if (!inputs) return null;
        const solarFactor = getAdjustedSolarFactor(inputs);
        const requiredKwp = inputs.consumption / (solarFactor * data.autoconsumoFactor[inputs.systemType]);
        return data.powerOptions.find(p => p >= requiredKwp) || data.powerOptions[data.powerOptions.length - 1];
    }
    
    function calculateFinalQuote(power, inputs) {
        const costConfig = data.costs[inputs.systemType];
        const panelCount = Math.ceil((power * 1000) / data.materials.module.power);
        const batteryCount = (inputs.systemType === 'offgrid' || inputs.systemType === 'hibrido') ? Math.ceil(power / data.materials.battery.capacity) : 0;
        
        const costPanels = panelCount * data.materials.module.price;
        const costBatteries = batteryCount * data.materials.battery.price;
        const costInverter = costConfig.base_inverter * power;
        const costStructure = panelCount * data.materials.structure.price_per_panel;
        const costBOS = costConfig.bos * power;
        const costSoft = costConfig.soft * power;
        const costLabor = power > 10 ? data.labor.over10kW : data.labor.upTo10kW;
        
        const hardwareSubtotal = costPanels + costBatteries + costInverter + costStructure + costBOS;
        const costEngCert = (hardwareSubtotal + costLabor) * costConfig.engineering_cert_rate;
        
        const subtotal = hardwareSubtotal + costLabor + costSoft + costEngCert;
        const iva = subtotal * 0.19;
        const total = subtotal + iva;

        const materials = [{ name: data.materials.module.name, quantity: panelCount, unit: 'c/u', unitPrice: data.materials.module.price }];
        if (batteryCount > 0) materials.push({ name: data.materials.battery.name, quantity: batteryCount, unit: 'c/u', unitPrice: data.materials.battery.price });
        materials.push(
            { name: `Inversor ${inputs.systemType.charAt(0).toUpperCase() + inputs.systemType.slice(1)}`, quantity: 1, unit: 'Global', unitPrice: costInverter },
            { name: data.materials.structure.name, quantity: panelCount, unit: 'por panel', unitPrice: data.materials.structure.price_per_panel },
        );

        return {
            costs: { equipment: costPanels + costInverter, batteries: costBatteries, bos: costBOS + costStructure, soft: costSoft, eng_cert: costEngCert, labor: costLabor, subtotal, iva, total },
            materials
        };
    }

    function calculateFinancials(totalCost, generationKwh, consumptionKwh, surplusRate, electricityRate) {
        const annualGeneration = generationKwh * 12;
        const selfConsumed = Math.min(generationKwh, consumptionKwh);
        const surplus = Math.max(0, generationKwh - consumptionKwh);
        const annualSavings = (selfConsumed * electricityRate + surplus * surplusRate) * 12;
        const paybackPeriod = totalCost > 0 && annualSavings > 0 ? totalCost / annualSavings : 0;
        return { annualSavings, paybackPeriod, roi: totalCost > 0 ? (annualSavings / totalCost) * 100 : 0, annualGeneration };
    }
    
    function handleRecommendPower() {
        const inputs = getUserInputs();
        if (!inputs) return;
        
        const recommendedPower = calculateRecommendedPower(inputs);
        if (recommendedPower) {
            document.getElementById('powerOptions').value = recommendedPower;
            document.getElementById('recommendedPowerSelection').classList.remove('hidden');
            document.getElementById('btnCalculateQuote').disabled = false;
            document.getElementById('step4').scrollIntoView({ behavior: 'smooth', block: 'center' });
        }
    }
    
    function handleCalculateQuote() {
        const inputs = getUserInputs();
        if (!inputs) return;

        const power = parseFloat(document.getElementById('powerOptions').value);
        const quote = calculateFinalQuote(power, inputs);
        
        const solarFactor = getAdjustedSolarFactor(inputs);
        const estimatedGeneration = power * solarFactor;
        const surplusRate = data.surplusRates[inputs.surplusRateType];
        const electricityRate = data.electricityCost[inputs.surplusRateType];
        
        const financials = calculateFinancials(quote.costs.total, estimatedGeneration, inputs.consumption, surplusRate, electricityRate);
        
        document.getElementById('quoteHeader').textContent = inputs.clientName ? `Cotización Detallada para ${inputs.clientName}` : 'Cotización Detallada del Sistema Fotovoltaico';

        renderSummary(inputs, power, financials.annualGeneration);
        renderFinancialAnalysis(financials, quote.costs);
        renderGenerationChart(estimatedGeneration, inputs.consumption);
        renderCosts(quote.costs);
        renderMaterials(quote.materials);
        renderNormativeChecklist(inputs.systemType);
        renderAssumptions();

        resultsEl.style.display = 'block';
        resultsEl.scrollIntoView({ behavior: 'smooth' });

        const quoteDataToSave = {
            ...inputs,
            power: power,
            totalCost: quote.costs.total,
        };
        if(window.saveQuote) {
            window.saveQuote(quoteDataToSave);
        }
    }

    function renderSummary(inputs, power, annualGeneration) {
        const typeMap = { ongrid: 'On-Grid', offgrid: 'Off-Grid', hibrido: 'Híbrido' };
        document.getElementById('summarySystemType').textContent = typeMap[inputs.systemType];
        document.getElementById('summaryPower').textContent = `${power} kWp`;
        document.getElementById('summaryLocation').textContent = `${inputs.commune}, ${inputs.region}`;
        document.getElementById('summaryConsumption').textContent = `${inputs.consumption.toFixed(0)} kWh/mes`;
        document.getElementById('summaryArea').textContent = `~${(power * 10).toFixed(0)} m²`;
        document.getElementById('summaryAnnualGeneration').textContent = `${(annualGeneration / 1000).toFixed(1)} MWh`;
    }

    function renderFinancialAnalysis(financials, costs) {
        document.getElementById('annualSavings').textContent = formatCurrency(financials.annualSavings);
        document.getElementById('paybackPeriod').textContent = `${financials.paybackPeriod.toFixed(1)} años`;
        document.getElementById('roi').textContent = `${financials.roi.toFixed(1)}%`;
        
        const ctx = document.getElementById('costBreakdownChart').getContext('2d');
        if (costChart) costChart.destroy();
        costChart = new Chart(ctx, {
            type: 'doughnut',
            data: {
                labels: ['Equipos', 'Baterías', 'BOS & Estructura', 'Costos Soft', 'Ingeniería/Cert.', 'Mano de Obra'],
                datasets: [{
                    data: [costs.equipment, costs.batteries, costs.bos, costs.soft, costs.eng_cert, costs.labor],
                    backgroundColor: ['#1e3a8a', '#1d4ed8', '#3b82f6', '#60a5fa', '#93c5fd', '#bfdbfe'],
                    borderColor: '#111827',
                    borderWidth: 2
                }]
            },
            options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'right', labels: { color: '#D1D5DB' } } } }
        });
    }

    function renderGenerationChart(generation, consumption) {
        const ctx = document.getElementById('generationChart').getContext('2d');
        if (generationChart) generationChart.destroy();
        generationChart = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: ['Consumo vs. Generación'],
                datasets: [{
                    label: 'Consumo Mensual', data: [consumption],
                    backgroundColor: 'rgba(59, 130, 246, 0.6)', borderColor: 'rgba(59, 130, 246, 1)', borderWidth: 1
                }, {
                    label: 'Generación Estimada', data: [generation],
                    backgroundColor: 'rgba(13, 148, 136, 0.6)', borderColor: 'rgba(13, 148, 136, 1)', borderWidth: 1
                }]
            },
            options: { scales: { 
                y: { beginAtZero: true, grid: { color: 'rgba(255,255,255,0.1)' }, ticks: { color: '#D1D5DB'}, title: { display: true, text: 'kWh', color: '#D1D5DB' } },
                x: { grid: { color: 'rgba(255,255,255,0.1)' }, ticks: { color: '#D1D5DB'} }
             }, responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'top', labels: { color: '#D1D5DB'} } } }
        });
    }

    function renderCosts(costs) {
        document.getElementById('costsTable').innerHTML = `
            <tr class="border-b border-gray-700"><td class="p-3">Equipos (Paneles, Inversor)</td><td class="p-3 text-right">${formatCurrency(costs.equipment)}</td></tr>
            <tr class="border-b border-gray-700"><td class="p-3">Baterías de Litio</td><td class="p-3 text-right">${formatCurrency(costs.batteries)}</td></tr>
            <tr class="border-b border-gray-700"><td class="p-3">Balance del Sistema (BOS) y Estructuras</td><td class="p-3 text-right">${formatCurrency(costs.bos)}</td></tr>
            <tr class="border-b border-gray-700"><td class="p-3">Costos Indirectos (Gestión)</td><td class="p-3 text-right">${formatCurrency(costs.soft)}</td></tr>
            <tr class="border-b border-gray-700"><td class="p-3">Ingeniería, Certificación y Trámites SEC</td><td class="p-3 text-right">${formatCurrency(costs.eng_cert)}</td></tr>
            <tr class="border-b border-gray-700"><td class="p-3">Mano de Obra (Instalación y Puesta en Marcha)</td><td class="p-3 text-right">${formatCurrency(costs.labor)}</td></tr>
            <tr class="font-semibold"><td class="p-3">Subtotal</td><td class="p-3 text-right">${formatCurrency(costs.subtotal)}</td></tr>
            <tr class="font-semibold"><td class="p-3">IVA (19%)</td><td class="p-3 text-right">${formatCurrency(costs.iva)}</td></tr>
        `;
        document.querySelector("#totalCost").textContent = formatCurrency(costs.total);
    }
    
    function renderMaterials(materials) {
        document.getElementById('materialsTable').innerHTML = materials.map(item => `
            <tr class="border-b border-gray-700 hover:bg-gray-800">
                <td class="p-3">${item.name}</td>
                <td class="p-3 text-center">${item.quantity} ${item.unit}</td>
                <td class="p-3 text-right">${formatCurrency(item.unitPrice)}</td>
                <td class="p-3 text-right font-semibold">${formatCurrency(item.unitPrice * item.quantity)}</td>
            </tr>
        `).join('');
    }
    
    function renderAssumptions() {
        const assumptions = [
            "Los costos son estimativos y válidos por 10 días. No incluyen obras civiles mayores ni modificaciones eléctricas complejas no previstas.",
            "La generación estimada es una simulación basada en datos históricos y las condiciones del sitio ingresadas. El rendimiento real puede variar.",
            "El análisis financiero es una proyección simple. No constituye asesoría financiera formal.",
            "La viabilidad estructural del techo o suelo para la instalación debe ser confirmada por un profesional calificado.",
            "La cotización final está sujeta a una visita técnica para confirmar todos los parámetros del proyecto."
        ];
        document.getElementById('assumptionsList').innerHTML = assumptions.map(item => `<li class="text-gray-400">${item}</li>`).join('');
    }

    function renderNormativeChecklist(systemType) {
        let checklist = [
            "Certificación IEC y registro SEC de todos los equipos principales (módulos, inversor).",
            "Cumplimiento de los Pliegos Técnicos Normativos RIC aplicables (N°1, 2, 4, 6, 9).",
            "Diseño estructural conforme a normas chilenas de viento y sismo (NCh432, NCh2369)."
        ];
        if (systemType === 'ongrid' || systemType === 'hibrido') {
            checklist.unshift(
                "Declaración de la instalación (TE4) ante la SEC.",
                "Cumplimiento del Reglamento de la Ley 21.118 y sus modificaciones.",
                "Cumplimiento de la Instrucción Técnica SEC RGR N°02/2024 para sistemas On-Grid."
            );
        }
        document.getElementById('normativeChecklist').innerHTML = checklist.map(item => `
            <li class="flex items-start">
                <svg class="w-6 h-6 text-teal-400 mr-3 flex-shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                <span class="text-gray-300">${item}</span>
            </li>`).join('');
    }
    
    function generateAndHandlePDF(action) {
        const { jsPDF } = window.jspdf;
        const quoteContent = document.getElementById('quoteContent');
        
        const originalBackgroundColor = quoteContent.style.backgroundColor;
        quoteContent.style.backgroundColor = 'white';
        const allText = quoteContent.querySelectorAll('*');
        allText.forEach(el => el.style.color = 'black');


        html2canvas(quoteContent, { scale: 2, useCORS: true, windowWidth: quoteContent.scrollWidth, windowHeight: quoteContent.scrollHeight }).then(canvas => {
            quoteContent.style.backgroundColor = originalBackgroundColor;
            allText.forEach(el => el.style.color = '');

            const imgData = canvas.toDataURL('image/png');
            const pdf = new jsPDF('p', 'mm', 'a4');
            const pdfWidth = pdf.internal.pageSize.getWidth();
            const pdfHeight = pdf.internal.pageSize.getHeight();
            const margin = 10;
            
            const imgWidth = pdfWidth; 
            const pageHeight = pdfHeight - (margin * 2); 
            const imgHeight = canvas.height * (imgWidth - margin*2) / canvas.width;
            let heightLeft = imgHeight;
            let position = margin;

            pdf.addImage(imgData, 'PNG', margin, position, imgWidth - (margin*2), imgHeight);
            heightLeft -= pageHeight;

            while (heightLeft > 0) {
                position = -heightLeft + margin;
                pdf.addPage();
                pdf.addImage(imgData, 'PNG', margin, position, imgWidth - (margin*2), imgHeight);
                heightLeft -= pageHeight;
            }
            
            const pageCount = pdf.internal.getNumberOfPages();
            for (let i = 1; i <= pageCount; i++) {
                pdf.setPage(i);
                pdf.setFontSize(8);
                pdf.setTextColor(128, 128, 128);
                const footerText = `EMPRENDEPYME.CL | GGP MEDIOS Y ELECTRONICA | © 2025 Cotizador Solar Chile | Página ${i} de ${pageCount}`;
                pdf.text(footerText, pdfWidth / 2, pdfHeight - 7, { align: 'center' });
            }
            
            pdf.save(`Cotizacion_Solar_${new Date().toISOString().slice(0,10)}.pdf`);
        });
    }
    
    function runAutomatedTests() {
        const testLog = document.getElementById('testLog');
        testLog.innerHTML = 'Iniciando pruebas...<br>';

        const testCases = [
            { name: "Test 1: On-Grid, Norte Chico", inputs: { systemType: 'ongrid', consumption: 350, region: 'Coquimbo' } },
            { name: "Test 2: Off-Grid, Sur", inputs: { systemType: 'offgrid', consumption: 250, region: 'Los Lagos' } },
            { name: "Test 3: Híbrido, Centro", inputs: { systemType: 'hibrido', consumption: 500, region: 'Metropolitana de Santiago' } },
            { name: "Test 4: On-Grid, Consumo Alto", inputs: { systemType: 'ongrid', consumption: 800, region: 'Valparaíso' } },
            { name: "Test 5: Off-Grid, Norte Grande", inputs: { systemType: 'offgrid', consumption: 150, region: 'Antofagasta' } },
            { name: "Test 6: Híbrido, Consumo Bajo", inputs: { systemType: 'hibrido', consumption: 200, region: 'Maule' } },
            { name: "Test 7: Sistema Grande (>10kW)", inputs: { systemType: 'ongrid', consumption: 1200, region: 'Biobío' } },
            { name: "Test 8: Zona Extrema Sur", inputs: { systemType: 'hibrido', consumption: 300, region: 'Magallanes y de la Antártica Chilena' } },
            { name: "Test 9: Zona Extrema Norte", inputs: { systemType: 'ongrid', consumption: 400, region: 'Arica y Parinacota' } },
            { name: "Test 10: Comercial, On-Grid", inputs: { systemType: 'ongrid', surplusRateType: 'comercial', consumption: 1500, region: 'Metropolitana de Santiago' } },
            { name: "Test 11: Residencial, Híbrido, Sur", inputs: { systemType: 'hibrido', surplusRateType: 'residencial', consumption: 450, region: 'La Araucanía' } },
            { name: "Test 12: Mínimo Consumo", inputs: { systemType: 'ongrid', consumption: 50, region: 'Atacama' } },
        ];

        testCases.forEach((test, index) => {
            const testInputs = {
                consumption: test.inputs.consumption,
                systemType: test.inputs.systemType,
                surplusRateType: test.inputs.surplusRateType || 'residencial',
                region: test.inputs.region,
                roofOrientation: 'norte',
                roofInclination: 'optima',
                shadingLevel: 'ninguna',
            };

            let logEntry = `<div class="mb-2"><span class="font-bold">${test.name}:</span> `;
            try {
                const power = calculateRecommendedPower(testInputs);
                if (power === null) throw new Error("No se pudo recomendar potencia.");
                
                const quote = calculateFinalQuote(power, testInputs);
                if (!quote || !quote.costs || isNaN(quote.costs.total)) throw new Error("Cálculo de cotización fallido.");
                
                logEntry += `<span class="text-green-400">PASS</span> - Potencia: ${power}kWp, Total: ${formatCurrency(quote.costs.total)}</div>`;
            } catch (e) {
                logEntry += `<span class="text-red-500">FAIL</span> - ${e.message}</div>`;
            }
            testLog.innerHTML += logEntry;
        });

        testLog.innerHTML += '<br><strong>Pruebas finalizadas.</strong>';
    }
    </script>
</body>
</html>

