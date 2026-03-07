# Bluppi-Kids
Página web de Ludoteca Bluppi Kids

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bluppi Kids - Un lugar para ser feliz</title>
    <meta name="description" content="Bluppi Kids - Ludoteca infantil donde los niños pueden jugar y disfrutar en un ambiente divertido y seguro">
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        * { font-family: 'Nunito', sans-serif; }
        .gradient-text {
            background: linear-gradient(to right, #9333ea, #ec4899);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .hero-gradient {
            background: linear-gradient(135deg, rgba(147, 51, 234, 0.1), rgba(236, 72, 153, 0.1));
        }
        .btn-gradient {
            background: linear-gradient(to right, #9333ea, #ec4899);
        }
        .btn-gradient:hover {
            background: linear-gradient(to right, #7c3aed, #db2777);
        }
    </style>
</head>
<body class="bg-gradient-to-b from-purple-50 via-white to-yellow-50 min-h-screen">

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm shadow-md">
        <div class="container mx-auto px-4 py-3">
            <div class="flex items-center justify-between">
                <img src="logo-bluppi.png" alt="Bluppi Kids Logo" class="h-14 w-auto">
                
                <!-- Desktop Navigation -->
                <nav class="hidden md:flex items-center gap-8">
                    <a href="#inicio" class="text-gray-700 hover:text-purple-600 font-medium transition-colors">Inicio</a>
                    <a href="#servicios" class="text-gray-700 hover:text-purple-600 font-medium transition-colors">Servicios</a>
                    <a href="#eventos" class="text-gray-700 hover:text-purple-600 font-medium transition-colors">Eventos</a>
                    <a href="#nosotros" class="text-gray-700 hover:text-purple-600 font-medium transition-colors">Nosotros</a>
                    <a href="#contacto" class="text-gray-700 hover:text-purple-600 font-medium transition-colors">Contacto</a>
                    <a href="#contacto" class="btn-gradient text-white font-bold px-6 py-2 rounded-full shadow-lg hover:shadow-xl transition-all">
                        ¡Inscríbete!
                    </a>
                </nav>

                <!-- Mobile menu button -->
                <button id="menuBtn" class="md:hidden p-2 rounded-lg hover:bg-purple-100">
                    <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path id="menuIcon" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>

            <!-- Mobile Navigation -->
            <nav id="mobileMenu" class="hidden md:hidden mt-4 pb-4 flex flex-col gap-4">
                <a href="#inicio" class="text-gray-700 hover:text-purple-600 font-medium">Inicio</a>
                <a href="#servicios" class="text-gray-700 hover:text-purple-600 font-medium">Servicios</a>
                <a href="#eventos" class="text-gray-700 hover:text-purple-600 font-medium">Eventos</a>
                <a href="#nosotros" class="text-gray-700 hover:text-purple-600 font-medium">Nosotros</a>
                <a href="#contacto" class="text-gray-700 hover:text-purple-600 font-medium">Contacto</a>
                <a href="#contacto" class="btn-gradient text-white font-bold px-6 py-2 rounded-full shadow-lg text-center">
                    ¡Inscríbete!
                </a>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="relative overflow-hidden hero-gradient">
        <div class="container mx-auto px-4 py-16 md:py-24 relative">
            <div class="grid md:grid-cols-2 gap-8 items-center">
                <div class="text-center md:text-left">
                    <div class="inline-block px-4 py-2 bg-yellow-100 rounded-full text-yellow-700 font-medium mb-4">
                        🌈 ¡Bienvenidos!
                    </div>
                    <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold text-gray-800 mb-4">
                        <span class="gradient-text">Bluppi Kids</span>
                    </h1>
                    <p class="text-2xl md:text-3xl text-purple-600 font-semibold mb-6">
                        Un lugar para ser feliz
                    </p>
                    <p class="text-lg text-gray-600 mb-8 max-w-lg">
                        Somos una ludoteca donde los niños pueden jugar, aprender y crear recuerdos inolvidables 
                        en un ambiente seguro y lleno de color. ¡Descubre la magia de Bluppi Kids!
                    </p>
                    <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
                        <a href="#servicios" class="btn-gradient text-white font-bold px-8 py-4 rounded-full shadow-lg hover:shadow-xl transition-all text-lg text-center">
                            Conoce nuestros servicios
                        </a>
                        <a href="#contacto" class="border-2 border-purple-400 text-purple-600 hover:bg-purple-50 font-bold px-8 py-4 rounded-full text-lg text-center">
                            Contáctanos
                        </a>
                    </div>
                </div>
                <div class="relative">
                    <div class="absolute -inset-4 bg-gradient-to-r from-purple-400 to-pink-400 rounded-3xl blur-2xl opacity-30"></div>
                    <img src="hero-image.png" alt="Niños jugando en Bluppi Kids" class="relative rounded-3xl shadow-2xl w-full h-auto object-cover">
                </div>
            </div>
        </div>
        <div class="absolute top-20 left-10 text-6xl opacity-20 animate-bounce">🎈</div>
        <div class="absolute bottom-20 right-10 text-6xl opacity-20">⭐</div>
    </section>

    <!-- Objetivo Section -->
    <section class="py-16 bg-gradient-to-r from-purple-600 via-pink-500 to-orange-400 relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
            <div class="absolute top-10 left-10 text-8xl">🌈</div>
            <div class="absolute bottom-10 right-10 text-8xl">⭐</div>
            <div class="absolute top-1/2 left-1/4 text-6xl">🎈</div>
        </div>
        <div class="container mx-auto px-4 relative">
            <div class="max-w-4xl mx-auto text-center">
                <div class="inline-block px-6 py-2 bg-white/20 backdrop-blur-sm rounded-full text-white font-medium mb-6">
                    🎯 Nuestro Objetivo
                </div>
                <h2 class="text-3xl md:text-4xl font-bold text-white mb-8">
                    ¡Bienvenidos a Bluppi Kids!
                </h2>
                <div class="bg-white/95 backdrop-blur-sm rounded-3xl p-8 md:p-10 shadow-2xl">
                    <p class="text-lg md:text-xl text-gray-700 leading-relaxed mb-6">
                        Un local donde los <span class="text-purple-600 font-semibold">niños pueden jugar y disfrutar</span> en un ambiente 
                        <span class="text-pink-500 font-semibold"> divertido y seguro</span> mientras los padres se relajan y disfrutan sin preocupaciones.
                    </p>
                    <p class="text-lg md:text-xl text-gray-700 leading-relaxed mb-6">
                        Aquí podrás encontrar una <span class="text-orange-500 font-semibold">gran variedad de juegos, actividades y aparatos de juegos seguros</span>, 
                        y además podemos ofrecerte un <span class="text-purple-600 font-semibold">espacio exclusivo para celebraciones</span>, 
                        en el que podrás disfrutar a lo grande sin preocuparte de tus hijos.
                    </p>
                    <p class="text-lg md:text-xl text-gray-700 leading-relaxed">
                        Ellos están en manos de <span class="text-pink-500 font-semibold">expertos en cuidado infantil</span>. 
                        ¡Te esperamos para que vivas una experiencia inolvidable! 😊
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Metas Section -->
    <section class="py-16 bg-gradient-to-br from-blue-500 via-purple-500 to-pink-500 relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
            <div class="absolute top-5 right-20 text-8xl">🎯</div>
            <div class="absolute bottom-5 left-20 text-8xl">💫</div>
        </div>
        <div class="container mx-auto px-4 relative">
            <div class="max-w-4xl mx-auto text-center">
                <div class="inline-block px-6 py-2 bg-white/20 backdrop-blur-sm rounded-full text-white font-medium mb-6">
                    🌟 Nuestras Metas
                </div>
                <h2 class="text-3xl md:text-4xl font-bold text-white mb-8">
                    Comprometidos con el desarrollo infantil
                </h2>
                <div class="bg-white/95 backdrop-blur-sm rounded-3xl p-8 md:p-10 shadow-2xl">
                    <p class="text-lg md:text-xl text-gray-700 leading-relaxed mb-6">
                        Nuestra meta es <span class="text-blue-600 font-semibold">proporcionar una oportunidad única</span> para los niños de desarrollar 
                        <span class="text-purple-600 font-semibold"> habilidades sociales, cognitivas y físicas</span> en un ambiente 
                        <span class="text-pink-500 font-semibold"> seguro y enriquecedor</span>.
                    </p>
                    <p class="text-lg md:text-xl text-gray-700 leading-relaxed mb-6">
                        Al ofrecer un espacio para los niños y los padres, Bluppi Kids promueve el 
                        <span class="text-orange-500 font-semibold"> vínculo familiar</span> y la 
                        <span class="text-green-600 font-semibold"> salud infantil</span>.
                    </p>
                    <p class="text-lg md:text-xl text-gray-700 leading-relaxed">
                        Nuestra prioridad es proporcionar un servicio de 
                        <span class="text-blue-600 font-semibold"> calidad</span>, de 
                        <span class="text-purple-600 font-semibold"> confianza</span> y de 
                        <span class="text-pink-500 font-semibold"> respeto</span> hacia nuestros clientes.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="servicios" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">
                    Nuestros <span class="gradient-text">Servicios</span>
                </h2>
                <p class="text-gray-600 text-lg max-w-2xl mx-auto">
                    Ofrecemos una variedad de servicios diseñados para el desarrollo y felicidad de tu pequeño
                </p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Servicio 1 -->
                <div class="group overflow-hidden rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-300 hover:-translate-y-2 bg-white">
                    <div class="h-48 bg-gradient-to-br from-orange-400 to-orange-500 relative overflow-hidden">
                        <img src="service-juegos.png" alt="Juegos y Juguetes" class="w-full h-full object-cover opacity-90 group-hover:scale-110 transition-transform duration-500">
                        <div class="absolute top-4 left-4 text-4xl bg-white/90 rounded-full p-2 shadow-lg">🎮</div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Juegos y Juguetes</h3>
                        <p class="text-gray-600">Amplia variedad de juegos educativos y juguetes para todas las edades. Espacios seguros para jugar y explorar.</p>
                    </div>
                </div>

                <!-- Servicio 2 -->
                <div class="group overflow-hidden rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-300 hover:-translate-y-2 bg-white">
                    <div class="h-48 bg-gradient-to-br from-pink-400 to-pink-500 relative overflow-hidden">
                        <img src="service-talleres.png" alt="Talleres Creativos" class="w-full h-full object-cover opacity-90 group-hover:scale-110 transition-transform duration-500">
                        <div class="absolute top-4 left-4 text-4xl bg-white/90 rounded-full p-2 shadow-lg">🎨</div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Talleres Creativos</h3>
                        <p class="text-gray-600">Talleres de arte, manualidades, música y mucho más. Donde la imaginación no tiene límites.</p>
                    </div>
                </div>

                <!-- Servicio 3 -->
                <div class="group overflow-hidden rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-300 hover:-translate-y-2 bg-white">
                    <div class="h-48 bg-gradient-to-br from-purple-400 to-purple-500 relative overflow-hidden">
                        <img src="service-fiestas.png" alt="Fiestas Infantiles" class="w-full h-full object-cover opacity-90 group-hover:scale-110 transition-transform duration-500">
                        <div class="absolute top-4 left-4 text-4xl bg-white/90 rounded-full p-2 shadow-lg">🎈</div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Fiestas Infantiles</h3>
                        <p class="text-gray-600">Celebra el cumpleaños de tu pequeño con nosotros. Organizamos fiestas temáticas inolvidables.</p>
                    </div>
                </div>

                <!-- Servicio 4 -->
                <div class="group overflow-hidden rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-300 hover:-translate-y-2 bg-white">
                    <div class="h-48 bg-gradient-to-br from-blue-400 to-blue-500 relative overflow-hidden">
                        <img src="hero-image.png" alt="Cuidado Infantil" class="w-full h-full object-cover opacity-90 group-hover:scale-110 transition-transform duration-500">
                        <div class="absolute top-4 left-4 text-4xl bg-white/90 rounded-full p-2 shadow-lg">👶</div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Cuidado Infantil</h3>
                        <p class="text-gray-600">Personal capacitado para el cuidado de tus hijos en un ambiente seguro y amoroso.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Bluppi Kids Section -->
    <section id="nosotros" class="py-20 bg-gradient-to-br from-purple-50 to-pink-50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">
                    ¿Por qué <span class="gradient-text">Bluppi Kids</span>?
                </h2>
                <p class="text-gray-600 text-lg max-w-2xl mx-auto">
                    Somos más que una ludoteca, somos un espacio donde los niños crecen felices
                </p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition-all duration-300 text-center group hover:-translate-y-1">
                    <div class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-green-100 text-3xl mb-4 group-hover:scale-110 transition-transform">🛡️</div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Seguridad</h3>
                    <p class="text-gray-600">Instalaciones seguras con supervisión constante y protocolos de seguridad.</p>
                </div>

                <div class="bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition-all duration-300 text-center group hover:-translate-y-1">
                    <div class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-yellow-100 text-3xl mb-4 group-hover:scale-110 transition-transform">🎉</div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Diversión</h3>
                    <p class="text-gray-600">Actividades lúdicas diseñadas para la felicidad de cada niño.</p>
                </div>

                <div class="bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition-all duration-300 text-center group hover:-translate-y-1">
                    <div class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-blue-100 text-3xl mb-4 group-hover:scale-110 transition-transform">📚</div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Aprendizaje</h3>
                    <p class="text-gray-600">Programas educativos que estimulan el desarrollo infantil.</p>
                </div>

                <div class="bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition-all duration-300 text-center group hover:-translate-y-1">
                    <div class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-purple-100 text-3xl mb-4 group-hover:scale-110 transition-transform">👨‍🏫</div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Profesionales</h3>
                    <p class="text-gray-600">Equipo de educadores y cuidadores certificados.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Schedule and Prices Section -->
    <section class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">
                    Horarios y <span class="gradient-text">Precios</span>
                </h2>
            </div>

            <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                <!-- Horarios -->
                <div class="rounded-2xl shadow-lg overflow-hidden bg-white">
                    <div class="btn-gradient p-6">
                        <h3 class="text-2xl font-bold text-white flex items-center gap-2">🕐 Horarios de Atención</h3>
                    </div>
                    <div class="p-6">
                        <div class="space-y-4">
                            <div class="flex justify-between items-center py-3 border-b border-gray-100">
                                <span class="font-medium text-gray-700">Lunes a Viernes</span>
                                <span class="text-purple-600 font-bold">8:00 AM - 7:00 PM</span>
                            </div>
                            <div class="flex justify-between items-center py-3 border-b border-gray-100">
                                <span class="font-medium text-gray-700">Sábados</span>
                                <span class="text-purple-600 font-bold">9:00 AM - 6:00 PM</span>
                            </div>
                            <div class="flex justify-between items-center py-3">
                                <span class="font-medium text-gray-700">Domingos</span>
                                <span class="text-purple-600 font-bold">10:00 AM - 4:00 PM</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Precios -->
                <div class="rounded-2xl shadow-lg overflow-hidden bg-white">
                    <div class="bg-gradient-to-r from-orange-500 to-yellow-500 p-6">
                        <h3 class="text-2xl font-bold text-white flex items-center gap-2">💰 Nuestros Precios</h3>
                    </div>
                    <div class="p-6">
                        <div class="space-y-4">
                            <div class="flex justify-between items-center py-3 border-b border-gray-100">
                                <span class="font-medium text-gray-700">Media jornada (4 horas)</span>
                                <span class="text-orange-600 font-bold text-lg">$25</span>
                            </div>
                            <div class="flex justify-between items-center py-3 border-b border-gray-100">
                                <span class="font-medium text-gray-700">Jornada completa</span>
                                <span class="text-orange-600 font-bold text-lg">$45</span>
                            </div>
                            <div class="flex justify-between items-center py-3 border-b border-gray-100">
                                <span class="font-medium text-gray-700">Paquete semanal</span>
                                <span class="text-orange-600 font-bold text-lg">$180</span>
                            </div>
                            <div class="flex justify-between items-center py-3">
                                <span class="font-medium text-gray-700">Paquete mensual</span>
                                <span class="text-orange-600 font-bold text-lg">$650</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Promo Banner -->
            <div class="mt-12 max-w-4xl mx-auto">
                <div class="bg-gradient-to-r from-purple-600 via-pink-500 to-orange-500 rounded-2xl p-8 text-white text-center shadow-xl">
                    <h3 class="text-2xl font-bold mb-2">🎉 ¡Promoción Especial!</h3>
                    <p class="text-lg opacity-90">10% de descuento en tu primer mes. ¡Inscríbete hoy!</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="py-20 bg-gradient-to-br from-yellow-50 to-orange-50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">
                    Nuestra <span class="gradient-text">Galería</span>
                </h2>
                <p class="text-gray-600 text-lg">Descubre nuestras instalaciones y actividades</p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6 max-w-6xl mx-auto">
                <img src="hero-image.png" alt="Área de juegos" class="w-full h-64 object-cover rounded-2xl shadow-xl hover:scale-105 transition-transform">
                <img src="service-juegos.png" alt="Juegos y juguetes" class="w-full h-64 object-cover rounded-2xl shadow-xl hover:scale-105 transition-transform">
                <img src="service-talleres.png" alt="Talleres creativos" class="w-full h-64 object-cover rounded-2xl shadow-xl hover:scale-105 transition-transform">
                <img src="service-fiestas.png" alt="Fiestas infantiles" class="w-full h-64 object-cover rounded-2xl shadow-xl hover:scale-105 transition-transform">
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">
                    Lo que dicen los <span class="gradient-text">Padres</span>
                </h2>
            </div>

            <div class="grid md:grid-cols-3 gap-6 max-w-5xl mx-auto">
                <div class="rounded-2xl shadow-lg p-6 bg-white hover:shadow-xl transition-shadow">
                    <div class="flex items-center gap-4 mb-4">
                        <div class="w-14 h-14 rounded-full bg-gradient-to-r from-purple-400 to-pink-400 flex items-center justify-center text-2xl">👩</div>
                        <div>
                            <h4 class="font-bold text-gray-800">María García</h4>
                            <div class="text-yellow-400">⭐⭐⭐⭐⭐</div>
                        </div>
                    </div>
                    <p class="text-gray-600 italic">"Mis hijos aman venir a Bluppi Kids. El personal es muy atento y las instalaciones son increíbles. ¡Totalmente recomendado!"</p>
                </div>

                <div class="rounded-2xl shadow-lg p-6 bg-white hover:shadow-xl transition-shadow">
                    <div class="flex items-center gap-4 mb-4">
                        <div class="w-14 h-14 rounded-full bg-gradient-to-r from-purple-400 to-pink-400 flex items-center justify-center text-2xl">👨</div>
                        <div>
                            <h4 class="font-bold text-gray-800">Carlos Rodríguez</h4>
                            <div class="text-yellow-400">⭐⭐⭐⭐⭐</div>
                        </div>
                    </div>
                    <p class="text-gray-600 italic">"Celebramos el cumpleaños de mi hija aquí y fue una experiencia maravillosa. Todo perfectamente organizado."</p>
                </div>

                <div class="rounded-2xl shadow-lg p-6 bg-white hover:shadow-xl transition-shadow">
                    <div class="flex items-center gap-4 mb-4">
                        <div class="w-14 h-14 rounded-full bg-gradient-to-r from-purple-400 to-pink-400 flex items-center justify-center text-2xl">👩</div>
                        <div>
                            <h4 class="font-bold text-gray-800">Ana Martínez</h4>
                            <div class="text-yellow-400">⭐⭐⭐⭐⭐</div>
                        </div>
                    </div>
                    <p class="text-gray-600 italic">"Los talleres creativos son fantásticos. Mi hijo ha desarrollado su creatividad de manera increíble."</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contacto" class="py-20 bg-gradient-to-br from-purple-50 to-pink-50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">
                    <span class="gradient-text">Contáctanos</span>
                </h2>
                <p class="text-gray-600 text-lg">Estamos aquí para responder todas tus preguntas</p>
            </div>

            <div class="grid md:grid-cols-2 gap-12 max-w-5xl mx-auto">
                <!-- Contact Form -->
                <div class="rounded-2xl shadow-xl p-6 bg-white">
                    <h3 class="text-2xl font-bold text-gray-800 mb-6">Envíanos un mensaje</h3>
                    <form class="space-y-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">Nombre completo</label>
                            <input type="text" placeholder="Tu nombre" class="w-full px-4 py-3 rounded-lg border border-purple-200 focus:border-purple-500 focus:ring-purple-500 outline-none">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">Correo electrónico</label>
                            <input type="email" placeholder="tu@email.com" class="w-full px-4 py-3 rounded-lg border border-purple-200 focus:border-purple-500 focus:ring-purple-500 outline-none">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">Teléfono</label>
                            <input type="tel" placeholder="+1 234 567 8900" class="w-full px-4 py-3 rounded-lg border border-purple-200 focus:border-purple-500 focus:ring-purple-500 outline-none">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">Mensaje</label>
                            <textarea placeholder="¿En qué podemos ayudarte?" rows="4" class="w-full px-4 py-3 rounded-lg border border-purple-200 focus:border-purple-500 focus:ring-purple-500 outline-none resize-none"></textarea>
                        </div>
                        <button type="submit" class="w-full btn-gradient text-white font-bold py-4 rounded-xl shadow-lg hover:shadow-xl transition-all">
                            Enviar mensaje
                        </button>
                    </form>
                </div>

                <!-- Contact Info -->
                <div class="space-y-6">
                    <div class="rounded-2xl shadow-lg p-6 bg-white">
                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 rounded-full bg-purple-100 flex items-center justify-center text-2xl">📍</div>
                            <div>
                                <h4 class="font-bold text-gray-800 text-lg">Dirección</h4>
                                <p class="text-gray-600">Calle de la Alegría 123, Colonia Sonrisas, Ciudad Feliz, CP 12345</p>
                            </div>
                        </div>
                    </div>

                    <div class="rounded-2xl shadow-lg p-6 bg-white">
                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 rounded-full bg-pink-100 flex items-center justify-center text-2xl">📞</div>
                            <div>
                                <h4 class="font-bold text-gray-800 text-lg">Teléfono</h4>
                                <p class="text-gray-600">+1 (234) 567-8900</p>
                                <p class="text-gray-600">+1 (234) 567-8901</p>
                            </div>
                        </div>
                    </div>

                    <div class="rounded-2xl shadow-lg p-6 bg-white">
                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 rounded-full bg-orange-100 flex items-center justify-center text-2xl">✉️</div>
                            <div>
                                <h4 class="font-bold text-gray-800 text-lg">Correo electrónico</h4>
                                <p class="text-gray-600">info@bluppikids.com</p>
                                <p class="text-gray-600">inscripciones@bluppikids.com</p>
                            </div>
                        </div>
                    </div>

                    <div class="rounded-2xl shadow-lg p-6 bg-white">
                        <h4 class="font-bold text-gray-800 text-lg mb-4">Síguenos en redes sociales</h4>
                        <div class="flex gap-4">
                            <a href="#" class="w-12 h-12 rounded-full bg-gradient-to-r from-purple-500 to-pink-500 flex items-center justify-center text-white text-xl hover:shadow-lg transition-shadow">📘</a>
                            <a href="#" class="w-12 h-12 rounded-full bg-gradient-to-r from-pink-500 to-orange-500 flex items-center justify-center text-white text-xl hover:shadow-lg transition-shadow">📸</a>
                            <a href="#" class="w-12 h-12 rounded-full bg-gradient-to-r from-blue-500 to-purple-500 flex items-center justify-center text-white text-xl hover:shadow-lg transition-shadow">🐦</a>
                            <a href="#" class="w-12 h-12 rounded-full bg-gradient-to-r from-green-500 to-teal-500 flex items-center justify-center text-white text-xl hover:shadow-lg transition-shadow">📱</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gradient-to-r from-purple-900 to-pink-900 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid md:grid-cols-4 gap-8">
                <div class="md:col-span-2">
                    <img src="logo-bluppi.png" alt="Bluppi Kids Logo" class="h-16 w-auto mb-4">
                    <p class="text-purple-200 mb-4">
                        Un lugar para ser feliz. Bluppi Kids es una ludoteca dedicada al desarrollo 
                        y felicidad de los niños en un ambiente seguro y lleno de diversión.
                    </p>
                    <p class="text-purple-300 text-sm">
                        © 2024 Bluppi Kids. Todos los derechos reservados.
                    </p>
                </div>

                <div>
                    <h4 class="font-bold text-lg mb-4">Enlaces rápidos</h4>
                    <ul class="space-y-2">
                        <li><a href="#inicio" class="text-purple-200 hover:text-white transition-colors">Inicio</a></li>
                        <li><a href="#servicios" class="text-purple-200 hover:text-white transition-colors">Servicios</a></li>
                        <li><a href="#nosotros" class="text-purple-200 hover:text-white transition-colors">Nosotros</a></li>
                        <li><a href="#contacto" class="text-purple-200 hover:text-white transition-colors">Contacto</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="font-bold text-lg mb-4">Contacto</h4>
                    <ul class="space-y-2 text-purple-200">
                        <li>📍 Calle de la Alegría 123</li>
                        <li>📞 +1 (234) 567-8900</li>
                        <li>✉️ info@bluppikids.com</li>
                    </ul>
                </div>
            </div>

            <div class="mt-8 pt-8 border-t border-purple-700">
                <div class="flex justify-center gap-2">
                    <div class="w-8 h-2 rounded-full bg-red-500"></div>
                    <div class="w-8 h-2 rounded-full bg-orange-500"></div>
                    <div class="w-8 h-2 rounded-full bg-yellow-500"></div>
                    <div class="w-8 h-2 rounded-full bg-green-500"></div>
                    <div class="w-8 h-2 rounded-full bg-blue-500"></div>
                    <div class="w-8 h-2 rounded-full bg-indigo-500"></div>
                    <div class="w-8 h-2 rounded-full bg-purple-500"></div>
                </div>
                <p class="text-center text-purple-300 mt-4 text-sm">
                    Hecho con ❤️ para los niños felices
                </p>
            </div>
        </div>
    </footer>

    <!-- Mobile Menu Script -->
    <script>
        const menuBtn = document.getElementById('menuBtn');
        const mobileMenu = document.getElementById('mobileMenu');
        const menuIcon = document.getElementById('menuIcon');
        
        menuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
            if (mobileMenu.classList.contains('hidden')) {
                menuIcon.setAttribute('d', 'M4 6h16M4 12h16M4 18h16');
            } else {
                menuIcon.setAttribute('d', 'M6 18L18 6M6 6l12 12');
            }
        });
    </script>
</body>
</html>
