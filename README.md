
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Harvey Colchado | Tumbando a la Corrupción</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap');
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }
        .gradient-brand { background: linear-gradient(135deg, #1e3a8a 0%, #dc2626 100%); }
        .glass { background: rgba(255, 255, 255, 0.95); backdrop-filter: blur(10px); }
    </style>
</head>
<body class="bg-gray-50 text-gray-900">

    <!-- Navegación -->
    <nav class="fixed w-full z-50 glass border-b border-gray-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20">
                <div class="flex items-center">
                    <span class="text-2xl font-black text-blue-900 tracking-tighter">AHORA<span class="text-red-600">NACIÓN</span></span>
                    <div class="ml-4 h-8 w-[2px] bg-gray-300 hidden sm:block"></div>
                    <span class="ml-4 font-bold text-gray-700 hidden sm:block">COLCHADO #1</span>
                </div>
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#inicio" class="text-sm font-semibold hover:text-red-600 transition">Inicio</a>
                    <a href="#propuestas" class="text-sm font-semibold hover:text-red-600 transition">Propuestas</a>
                    <a href="#transparencia" class="text-sm font-semibold hover:text-red-600 transition">Transparencia</a>
                    <a href="#acciones" class="text-sm font-semibold hover:text-red-600 transition">Acciones</a>
                    <a href="#donar" class="bg-red-600 text-white px-6 py-2 rounded-full text-sm font-bold hover:bg-red-700 transition shadow-lg">DONAR AQUÍ</a>
                </div>
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" class="text-gray-700"><i class="fas fa-bars text-2xl"></i></button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="inicio" class="relative pt-32 pb-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 z-10">
                <span class="inline-block py-1 px-3 rounded-md bg-blue-100 text-blue-800 text-xs font-bold mb-4 uppercase tracking-widest">Candidato al Congreso por Lima</span>
                <h1 class="text-5xl md:text-7xl font-black text-gray-900 leading-tight mb-6">
                    Tumbando a la <br><span class="text-red-600 italic">corrupción</span>
                </h1>
                <p class="text-lg text-gray-600 mb-8 max-w-lg">
                    Soy Harvey Colchado. Mi compromiso no ha cambiado: justicia, orden y honestidad para el Perú desde el Congreso. Marca el 1 de Ahora Nación.
                </p>
                <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                    <a href="#donar" class="bg-blue-900 text-white px-8 py-4 rounded-xl font-bold text-center hover:bg-blue-800 transition shadow-xl">Apoyar la campaña</a>
                    <a href="#propuestas" class="border-2 border-gray-900 text-gray-900 px-8 py-4 rounded-xl font-bold text-center hover:bg-gray-900 hover:text-white transition">Ver Propuestas</a>
                </div>
            </div>
            <div class="md:w-1/2 mt-12 md:mt-0 relative">
                <!-- Placeholder para la foto del candidato -->
                <div class="relative w-full h-[500px] bg-gray-200 rounded-3xl overflow-hidden shadow-2xl flex items-center justify-center">
                    <span class="text-gray-400 font-bold">[Foto de Harvey Colchado]</span>
                    <div class="absolute bottom-0 left-0 right-0 p-8 gradient-brand text-white">
                        <div class="flex justify-between items-end">
                            <div>
                                <p class="text-sm opacity-80">Partido Político</p>
                                <p class="text-2xl font-bold">AHORA NACIÓN</p>
                            </div>
                            <div class="text-right">
                                <p class="text-6xl font-black">#1</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Dashboard de Transparencia -->
    <section id="transparencia" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-blue-900 mb-4">Cuentas Claras</h2>
                <p class="text-gray-600">Transparencia total en tiempo real sobre el financiamiento de nuestra campaña.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
                <!-- Card Ingresos -->
                <div class="bg-blue-50 p-8 rounded-2xl border border-blue-100">
                    <div class="flex items-center justify-between mb-4">
                        <div class="p-3 bg-blue-900 text-white rounded-lg"><i class="fas fa-hand-holding-usd"></i></div>
                        <span class="text-xs font-bold text-blue-600 uppercase">Total Recaudado</span>
                    </div>
                    <h3 class="text-3xl font-black text-blue-900">S/ 45,200.00</h3>
                    <div class="mt-4 w-full bg-blue-200 rounded-full h-2">
                        <div class="bg-blue-900 h-2 rounded-full" style="width: 65%"></div>
                    </div>
                    <p class="text-xs text-blue-600 mt-2">65% de la meta mensual</p>
                </div>

                <!-- Card Gastos -->
                <div class="bg-red-50 p-8 rounded-2xl border border-red-100">
                    <div class="flex items-center justify-between mb-4">
                        <div class="p-3 bg-red-600 text-white rounded-lg"><i class="fas fa-receipt"></i></div>
                        <span class="text-xs font-bold text-red-600 uppercase">Total Invertido</span>
                    </div>
                    <h3 class="text-3xl font-black text-red-900">S/ 28,450.00</h3>
                    <p class="text-sm text-gray-500 mt-4">Principales gastos: Publicidad exterior y traslados.</p>
                </div>

                <!-- Card Donantes -->
                <div class="bg-gray-50 p-8 rounded-2xl border border-gray-200">
                    <div class="flex items-center justify-between mb-4">
                        <div class="p-3 bg-gray-800 text-white rounded-lg"><i class="fas fa-users"></i></div>
                        <span class="text-xs font-bold text-gray-600 uppercase">Donantes</span>
                    </div>
                    <h3 class="text-3xl font-black text-gray-900">142</h3>
                    <p class="text-sm text-gray-500 mt-4">Personas que creen en un cambio real.</p>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
                <!-- Tabla Donantes -->
                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 overflow-hidden">
                    <div class="p-6 border-b border-gray-100 flex justify-between items-center">
                        <h4 class="font-bold text-gray-800 italic">Donaciones Recientes</h4>
                        <button class="text-blue-900 text-sm font-bold hover:underline">Ver todo</button>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left">
                            <thead class="bg-gray-50 text-xs font-bold text-gray-500 uppercase">
                                <tr>
                                    <th class="px-6 py-4">Donante</th>
                                    <th class="px-6 py-4">Monto</th>
                                    <th class="px-6 py-4">Fecha</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-100">
                                <tr>
                                    <td class="px-6 py-4 font-medium">Juan P. Garcia</td>
                                    <td class="px-6 py-4 text-green-600 font-bold">S/ 500.00</td>
                                    <td class="px-6 py-4 text-sm text-gray-500">25 Dic, 2025</td>
                                </tr>
                                <tr>
                                    <td class="px-6 py-4 font-medium">Maria Elena T.</td>
                                    <td class="px-6 py-4 text-green-600 font-bold">S/ 100.00</td>
                                    <td class="px-6 py-4 text-sm text-gray-500">24 Dic, 2025</td>
                                </tr>
                                <tr>
                                    <td class="px-6 py-4 font-medium">Anónimo (Persona Jurídica)</td>
                                    <td class="px-6 py-4 text-green-600 font-bold">S/ 2,500.00</td>
                                    <td class="px-6 py-4 text-sm text-gray-500">22 Dic, 2025</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Tabla Gastos -->
                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 overflow-hidden">
                    <div class="p-6 border-b border-gray-100 flex justify-between items-center">
                        <h4 class="font-bold text-gray-800 italic">Gastos de Campaña</h4>
                        <button class="text-blue-900 text-sm font-bold hover:underline">Ver todo</button>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left">
                            <thead class="bg-gray-50 text-xs font-bold text-gray-500 uppercase">
                                <tr>
                                    <th class="px-6 py-4">Concepto</th>
                                    <th class="px-6 py-4">Monto</th>
                                    <th class="px-6 py-4">Categoría</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-100">
                                <tr>
                                    <td class="px-6 py-4 font-medium">Impresión de Volantes (50k)</td>
                                    <td class="px-6 py-4 text-red-600 font-bold">S/ 1,200.00</td>
                                    <td class="px-6 py-4 text-xs bg-gray-100 rounded-full text-center py-1">Material</td>
                                </tr>
                                <tr>
                                    <td class="px-6 py-4 font-medium">Anuncios en Redes Sociales</td>
                                    <td class="px-6 py-4 text-red-600 font-bold">S/ 3,500.00</td>
                                    <td class="px-6 py-4 text-xs bg-gray-100 rounded-full text-center py-1">Digital</td>
                                </tr>
                                <tr>
                                    <td class="px-6 py-4 font-medium">Alquiler de Camioneta (Gira)</td>
                                    <td class="px-6 py-4 text-red-600 font-bold">S/ 4,000.00</td>
                                    <td class="px-6 py-4 text-xs bg-gray-100 rounded-full text-center py-1">Logística</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Propuestas -->
    <section id="propuestas" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-end mb-16">
                <div class="md:w-1/2">
                    <h2 class="text-4xl font-black text-gray-900 mb-4">Nuestras <br><span class="text-blue-900 underline decoration-red-600 decoration-4 underline-offset-8">Propuestas</span></h2>
                    <p class="text-gray-600">No venimos a hablar, venimos a proponer reformas estructurales para limpiar el país.</p>
                </div>
                <div class="hidden md:block">
                    <span class="text-8xl font-black text-gray-200">#1</span>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Propuesta 1 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all border-t-4 border-blue-900 group">
                    <div class="w-12 h-12 bg-blue-100 text-blue-900 rounded-2xl flex items-center justify-center mb-6 text-xl group-hover:bg-blue-900 group-hover:text-white transition">
                        <i class="fas fa-gavel"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Reforma del Sistema de Justicia</h3>
                    <p class="text-gray-600 leading-relaxed text-sm">
                        Creación de una unidad especializada en el Congreso para fiscalizar el nombramiento de magistrados, asegurando que solo los mejores lleguen al poder.
                    </p>
                </div>
                <!-- Propuesta 2 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all border-t-4 border-red-600 group">
                    <div class="w-12 h-12 bg-red-100 text-red-600 rounded-2xl flex items-center justify-center mb-6 text-xl group-hover:bg-red-600 group-hover:text-white transition">
                        <i class="fas fa-shield-alt"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Seguridad Ciudadana Total</h3>
                    <p class="text-gray-600 leading-relaxed text-sm">
                        Fortalecimiento de la PNP con presupuesto directo gestionado por resultados. Eliminación de las trabas burocráticas para la captura de criminales.
                    </p>
                </div>
                <!-- Propuesta 3 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all border-t-4 border-blue-900 group">
                    <div class="w-12 h-12 bg-blue-100 text-blue-900 rounded-2xl flex items-center justify-center mb-6 text-xl group-hover:bg-blue-900 group-hover:text-white transition">
                        <i class="fas fa-search-dollar"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Transparencia en Obra Pública</h3>
                    <p class="text-gray-600 leading-relaxed text-sm">
                        Ley de "Mano Abierta": Toda licitación pública debe ser transmitida en vivo y cada sol gastado debe estar en un portal de datos abiertos.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Acciones / Blog -->
    <section id="acciones" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl font-bold mb-12 text-center">Acciones en Campo</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <!-- Acción 1 -->
                <div class="flex space-x-6 items-start">
                    <div class="flex-shrink-0 w-24 h-24 bg-gray-200 rounded-2xl"></div>
                    <div>
                        <span class="text-red-600 text-xs font-bold uppercase tracking-widest">20 DIC, 2025</span>
                        <h4 class="text-lg font-bold mt-1">Recorrido en el Mercado Central de Lima</h4>
                        <p class="text-sm text-gray-600 mt-2">Conversamos con los comerciantes sobre la extorsión y la falta de seguridad.</p>
                        <a href="#" class="text-blue-900 text-xs font-bold mt-4 inline-block hover:underline">LEER MÁS</a>
                    </div>
                </div>
                <!-- Acción 2 -->
                <div class="flex space-x-6 items-start">
                    <div class="flex-shrink-0 w-24 h-24 bg-gray-200 rounded-2xl"></div>
                    <div>
                        <span class="text-red-600 text-xs font-bold uppercase tracking-widest">18 DIC, 2025</span>
                        <h4 class="text-lg font-bold mt-1">Foro: El Futuro de la Lucha Anticorrupción</h4>
                        <p class="text-sm text-gray-600 mt-2">Presentación de nuestro plan de fiscalización frente a líderes de opinión.</p>
                        <a href="#" class="text-blue-900 text-xs font-bold mt-4 inline-block hover:underline">LEER MÁS</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Donaciones -->
    <section id="donar" class="py-20 gradient-brand text-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h2 class="text-4xl font-black mb-8 italic">Apoya nuestra causa</h2>
            <p class="text-lg opacity-90 mb-12">Esta campaña no depende de grandes grupos económicos, sino de ciudadanos como tú que quieren un Perú libre de corrupción.</p>
            
            <div class="bg-white text-gray-900 p-8 rounded-3xl shadow-2xl">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div class="text-left">
                        <h4 class="font-bold text-xl mb-6">Cuentas Bancarias</h4>
                        <div class="space-y-4">
                            <div class="p-4 bg-gray-50 rounded-xl">
                                <p class="text-xs text-gray-500 uppercase font-bold">BCP - Cuenta Corriente Soles</p>
                                <p class="font-mono text-lg font-bold select-all">193-98472394-0-91</p>
                                <p class="text-xs mt-1">CCI: 0021930098472394091</p>
                            </div>
                            <div class="p-4 bg-gray-50 rounded-xl flex items-center justify-between">
                                <div>
                                    <p class="text-xs text-gray-500 uppercase font-bold">Yape / Plin</p>
                                    <p class="font-mono text-lg font-bold select-all">999 888 777</p>
                                </div>
                                <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center"><i class="fas fa-qrcode text-purple-600"></i></div>
                            </div>
                        </div>
                    </div>
                    <div class="bg-blue-50 rounded-2xl p-6 text-left">
                        <h4 class="font-bold mb-4 flex items-center"><i class="fas fa-info-circle mr-2 text-blue-600"></i> Nota Legal ONPE</h4>
                        <ul class="text-xs text-gray-600 space-y-3">
                            <li class="flex items-start"><i class="fas fa-check text-blue-600 mr-2 mt-1"></i> Solo donaciones de personas naturales peruanas o extranjeras residentes.</li>
                            <li class="flex items-start"><i class="fas fa-check text-blue-600 mr-2 mt-1"></i> El tope máximo por persona es de 120 UIT al año.</li>
                            <li class="flex items-start"><i class="fas fa-check text-blue-600 mr-2 mt-1"></i> Se emitirá el respectivo recibo de aportación para fines de transparencia.</li>
                        </ul>
                        <button class="w-full mt-6 bg-blue-900 text-white py-3 rounded-xl font-bold hover:bg-blue-800 transition">Enviar comprobante</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12 border-t border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-8 md:mb-0">
                    <span class="text-2xl font-black tracking-tighter">AHORA<span class="text-red-600">NACIÓN</span></span>
                    <p class="text-xs text-gray-400 mt-2">Harvey Colchado al Congreso - #1 por Lima</p>
                </div>
                <div class="flex space-x-6 text-2xl">
                    <a href="#" class="hover:text-red-600 transition"><i class="fab fa-facebook"></i></a>
                    <a href="#" class="hover:text-red-600 transition"><i class="fab fa-twitter"></i></a>
                    <a href="#" class="hover:text-red-600 transition"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="hover:text-red-600 transition"><i class="fab fa-tiktok"></i></a>
                </div>
            </div>
            <div class="mt-12 pt-8 border-t border-gray-800 text-center text-xs text-gray-500">
                <p>&copy; 2025 Campaña Electoral Harvey Colchado. Todos los derechos reservados.</p>
                <p class="mt-2">Publicidad Electoral conforme a las normas de la ONPE y el JNE.</p>
            </div>
        </div>
    </footer>

    <script>
        // Lógica simple para el menú móvil
        const btn = document.getElementById('mobile-menu-btn');
        btn.addEventListener('click', () => {
            const menu = document.querySelector('.md\\:flex');
            // Nota: En una app real se implementaría un menú móvil overlay completo
        });

        // Simulación de carga de datos dinámicos si fuera necesario
        console.log("Portal de Transparencia Activo");
    </script>
</body>
</html>
