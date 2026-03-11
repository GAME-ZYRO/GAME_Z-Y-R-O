<!doctype html>
<html lang="es" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GAME Z Y R O - Tu Destino Gaming</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&amp;family=Rajdhani:wght@400;500;700&amp;display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; }
    
    @keyframes rgbGlow {
      0% { box-shadow: 0 0 20px #ff0040, 0 0 40px #ff0040; }
      33% { box-shadow: 0 0 20px #00ff88, 0 0 40px #00ff88; }
      66% { box-shadow: 0 0 20px #00d4ff, 0 0 40px #00d4ff; }
      100% { box-shadow: 0 0 20px #ff0040, 0 0 40px #ff0040; }
    }
    
    @keyframes slideIn {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.7; }
    }
    
    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    
    @keyframes fadeInScale {
      from { opacity: 0; transform: scale(0.95); }
      to { opacity: 1; transform: scale(1); }
    }
    
    .rgb-glow { animation: rgbGlow 3s infinite; }
    .slide-in { animation: slideIn 0.6s ease-out forwards; }
    .pulse-glow { animation: pulse 2s infinite; }
    .float-animation { animation: float 3s ease-in-out infinite; }
    .fade-in-scale { animation: fadeInScale 0.3s ease-out; }
    
    .product-card {
      transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    .product-card:hover {
      transform: translateY(-12px) scale(1.02);
    }
    
    .gradient-text {
      background: linear-gradient(135deg, #ff0040, #00ff88, #00d4ff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    
    .cyber-border {
      position: relative;
    }
    .cyber-border::before {
      content: '';
      position: absolute;
      inset: 0;
      padding: 2px;
      background: linear-gradient(135deg, #ff0040, #00ff88, #00d4ff, #ff0040);
      border-radius: inherit;
      mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
      mask-composite: xor;
      -webkit-mask-composite: xor;
    }
    
    .nav-link {
      position: relative;
      overflow: hidden;
    }
    .nav-link::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: -100%;
      width: 100%;
      height: 2px;
      background: linear-gradient(90deg, #ff0040, #00ff88);
      transition: left 0.3s ease;
    }
    .nav-link:hover::after {
      left: 0;
    }
    
    .hexagon-bg {
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='28' height='49' viewBox='0 0 28 49'%3E%3Cg fill-rule='evenodd'%3E%3Cg fill='%23ff0040' fill-opacity='0.03'%3E%3Cpath d='M13.99 9.25l13 7.5v15l-13 7.5L1 31.75v-15l12.99-7.5zM3 17.9v12.7l10.99 6.34 11-6.35V17.9l-11-6.34L3 17.9zM0 15l12.98-7.5V0h-2v6.35L0 12.69v2.3zm0 18.5L12.98 41v8h-2v-6.85L0 35.81v-2.3zM15 0v7.5L27.99 15H28v-2.31h-.01L17 6.35V0h-2zm0 49v-8l12.99-7.5H28v2.31h-.01L17 42.15V49h-2z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
    }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full bg-gray-950 text-white overflow-auto">
  <div id="app" class="w-full min-h-full hexagon-bg">
   <!-- Navigation -->
   <nav class="fixed top-0 left-0 right-0 z-50 bg-gray-950/95 backdrop-blur-md border-b border-gray-800">
    <div class="max-w-7xl mx-auto px-4 py-4">
     <div class="flex items-center justify-between">
      <div class="flex items-center gap-3">
       <div class="w-12 h-12 rounded-lg bg-gradient-to-br from-red-500 via-purple-500 to-cyan-500 flex items-center justify-center rgb-glow relative overflow-hidden">
        <svg class="w-7 h-7" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="12 2 22 7 22 17 12 22 2 17 2 7 12 2" class="text-white" stroke="white" /> <circle cx="12" cy="12" r="3" fill="white" />
        </svg>
       </div>
       <div>
        <h1 id="logo-text" class="text-2xl font-black tracking-wider gradient-text" style="font-family: 'Orbitron', sans-serif;">GAME Z Y R O</h1>
        <p class="text-[10px] text-gray-400 tracking-widest uppercase">Premium Gaming Store</p>
       </div>
      </div>
      <div class="hidden md:flex items-center gap-8">
       <a href="#inicio" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition-colors py-2">Inicio</a> <a href="#productos" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition-colors py-2">Productos</a> <a href="#calidad" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition-colors py-2">Calidad</a> <a href="#contacto" class="nav-link text-sm font-medium text-gray-300 hover:text-white transition-colors py-2">Contacto</a>
      </div>
      <div class="flex items-center gap-4">
       <button class="relative p-2 text-gray-400 hover:text-white transition-colors" id="cart-btn"> <i data-lucide="shopping-cart" class="w-6 h-6"></i> <span class="absolute -top-1 -right-1 w-5 h-5 bg-red-500 rounded-full text-xs flex items-center justify-center font-bold">0</span> </button> <button class="md:hidden p-2 text-gray-400 hover:text-white"> <i data-lucide="menu" class="w-6 h-6"></i> </button>
      </div>
     </div>
    </div>
   </nav><!-- Hero Section -->
   <section id="inicio" class="relative pt-24 pb-20 overflow-hidden">
    <div class="absolute inset-0 bg-gradient-to-br from-red-900/20 via-transparent to-cyan-900/20"></div>
    <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] bg-gradient-to-r from-red-500/10 to-cyan-500/10 rounded-full blur-3xl"></div>
    <div class="relative max-w-7xl mx-auto px-4 py-20 text-center">
     <div class="slide-in" style="animation-delay: 0.1s;">
      <span class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-gradient-to-r from-red-500/20 to-cyan-500/20 border border-red-500/30 text-sm font-medium mb-6"> <i data-lucide="sparkles" class="w-4 h-4 text-cyan-400"></i> <span id="quality-badge" class="text-gray-300">Productos de Alta Calidad Premium</span> </span>
     </div>
     <h2 id="hero-title" class="slide-in text-5xl md:text-7xl font-black mb-6 leading-tight" style="font-family: 'Orbitron', sans-serif; animation-delay: 0.2s;"><span class="text-white">Tu Destino</span><br><span class="gradient-text">Gaming Definitivo</span></h2>
     <p id="hero-subtitle" class="slide-in text-xl text-gray-400 max-w-2xl mx-auto mb-10" style="font-family: 'Rajdhani', sans-serif; animation-delay: 0.3s;">Descubre la mejor selección de periféricos y equipos gaming con tecnología LED RGB de última generación y materiales de primera calidad</p>
     <div class="slide-in flex flex-col sm:flex-row gap-4 justify-center" style="animation-delay: 0.4s;">
      <a href="#productos" class="cyber-border inline-flex items-center justify-center gap-2 px-8 py-4 rounded-lg bg-gradient-to-r from-red-600 to-red-500 text-white font-bold text-lg hover:from-red-500 hover:to-red-400 transition-all duration-300"> <i data-lucide="shopping-bag" class="w-5 h-5"></i> Ver Productos </a> <a href="#calidad" class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-lg bg-gray-800/50 border border-gray-700 text-white font-bold text-lg hover:bg-gray-700/50 transition-all duration-300"> <i data-lucide="shield-check" class="w-5 h-5"></i> Nuestra Calidad </a>
     </div>
    </div><!-- Floating Icons -->
    <div class="absolute top-32 left-10 float-animation opacity-20" style="animation-delay: 0s;">
     <i data-lucide="keyboard" class="w-16 h-16 text-red-500"></i>
    </div>
    <div class="absolute top-48 right-16 float-animation opacity-20" style="animation-delay: 0.5s;">
     <i data-lucide="mouse" class="w-12 h-12 text-cyan-500"></i>
    </div>
    <div class="absolute bottom-32 left-20 float-animation opacity-20" style="animation-delay: 1s;">
     <i data-lucide="monitor" class="w-14 h-14 text-emerald-500"></i>
    </div>
   </section><!-- Features Bar -->
   <section class="border-y border-gray-800 bg-gray-900/50">
    <div class="max-w-7xl mx-auto px-4 py-8">
     <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
      <div class="flex items-center gap-3">
       <div class="w-12 h-12 rounded-xl bg-red-500/20 flex items-center justify-center">
        <i data-lucide="truck" class="w-6 h-6 text-red-400"></i>
       </div>
       <div>
        <p class="font-bold text-white">Envío Gratis</p>
        <p class="text-sm text-gray-500">En pedidos +50€</p>
       </div>
      </div>
      <div class="flex items-center gap-3">
       <div class="w-12 h-12 rounded-xl bg-emerald-500/20 flex items-center justify-center">
        <i data-lucide="shield-check" class="w-6 h-6 text-emerald-400"></i>
       </div>
       <div>
        <p class="font-bold text-white">Garantía 2 Años</p>
        <p class="text-sm text-gray-500">En todos los productos</p>
       </div>
      </div>
      <div class="flex items-center gap-3">
       <div class="w-12 h-12 rounded-xl bg-cyan-500/20 flex items-center justify-center">
        <i data-lucide="headphones" class="w-6 h-6 text-cyan-400"></i>
       </div>
       <div>
        <p class="font-bold text-white">Soporte 24/7</p>
        <p class="text-sm text-gray-500">Siempre disponibles</p>
       </div>
      </div>
      <div class="flex items-center gap-3">
       <div class="w-12 h-12 rounded-xl bg-purple-500/20 flex items-center justify-center">
        <i data-lucide="refresh-cw" class="w-6 h-6 text-purple-400"></i>
       </div>
       <div>
        <p class="font-bold text-white">Devolución Fácil</p>
        <p class="text-sm text-gray-500">30 días sin preguntas</p>
       </div>
      </div>
     </div>
    </div>
   </section><!-- Products Section -->
   <section id="productos" class="py-20">
    <div class="max-w-7xl mx-auto px-4">
     <div class="text-center mb-16">
      <span class="inline-block px-4 py-1 rounded-full bg-cyan-500/20 text-cyan-400 text-sm font-medium mb-4">CATÁLOGO</span>
      <h3 class="text-4xl md:text-5xl font-black mb-4" style="font-family: 'Orbitron', sans-serif;"><span class="gradient-text">Nuestros Productos</span></h3>
      <p class="text-gray-400 text-lg max-w-2xl mx-auto">Equipamiento gaming de alta gama con iluminación RGB personalizable y materiales premium</p>
     </div><!-- Category Filter -->
     <div class="flex flex-wrap justify-center gap-3 mb-12">
      <button class="category-btn active px-6 py-3 rounded-full bg-gradient-to-r from-red-600 to-red-500 text-white font-medium transition-all" data-category="all"> Todos </button> <button class="category-btn px-6 py-3 rounded-full bg-gray-800 text-gray-400 hover:text-white hover:bg-gray-700 font-medium transition-all" data-category="teclados"> Teclados </button> <button class="category-btn px-6 py-3 rounded-full bg-gray-800 text-gray-400 hover:text-white hover:bg-gray-700 font-medium transition-all" data-category="ratones"> Ratones </button> <button class="category-btn px-6 py-3 rounded-full bg-gray-800 text-gray-400 hover:text-white hover:bg-gray-700 font-medium transition-all" data-category="sillas"> Sillas </button> <button class="category-btn px-6 py-3 rounded-full bg-gray-800 text-gray-400 hover:text-white hover:bg-gray-700 font-medium transition-all" data-category="pc"> PCs </button> <button class="category-btn px-6 py-3 rounded-full bg-gray-800 text-gray-400 hover:text-white hover:bg-gray-700 font-medium transition-all" data-category="moviles"> Móviles </button> <button class="category-btn px-6 py-3 rounded-full bg-gray-800 text-gray-400 hover:text-white hover:bg-gray-700 font-medium transition-all" data-category="alfombrillas"> Alfombrillas </button>
     </div><!-- Products Grid -->
     <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
      <!-- Products will be inserted here -->
     </div>
    </div>
   </section><!-- Quality Section -->
   <section id="calidad" class="py-20 bg-gradient-to-b from-gray-900/50 to-transparent">
    <div class="max-w-7xl mx-auto px-4">
     <div class="grid md:grid-cols-2 gap-12 items-center">
      <div>
       <span class="inline-block px-4 py-1 rounded-full bg-emerald-500/20 text-emerald-400 text-sm font-medium mb-4">COMPROMISO</span>
       <h3 id="quality-title" class="text-4xl font-black mb-6" style="font-family: 'Orbitron', sans-serif;"><span class="gradient-text">Calidad Premium Garantizada</span></h3>
       <p id="quality-description" class="text-gray-400 text-lg mb-8 leading-relaxed">En GAME Z Y R O nos comprometemos a ofrecerte solo productos de la más alta calidad. Cada artículo pasa por rigurosos controles de calidad para asegurar tu satisfacción total.</p>
       <div class="space-y-4">
        <div class="flex items-start gap-4">
         <div class="w-10 h-10 rounded-lg bg-red-500/20 flex items-center justify-center flex-shrink-0">
          <i data-lucide="check-circle" class="w-5 h-5 text-red-400"></i>
         </div>
         <div>
          <h4 class="font-bold text-white mb-1">Materiales Premium</h4>
          <p class="text-gray-500 text-sm">Utilizamos solo componentes de primera calidad en todos nuestros productos</p>
         </div>
        </div>
        <div class="flex items-start gap-4">
         <div class="w-10 h-10 rounded-lg bg-emerald-500/20 flex items-center justify-center flex-shrink-0">
          <i data-lucide="check-circle" class="w-5 h-5 text-emerald-400"></i>
         </div>
         <div>
          <h4 class="font-bold text-white mb-1">Testado por Gamers</h4>
          <p class="text-gray-500 text-sm">Cada producto es probado exhaustivamente por jugadores profesionales</p>
         </div>
        </div>
        <div class="flex items-start gap-4">
         <div class="w-10 h-10 rounded-lg bg-cyan-500/20 flex items-center justify-center flex-shrink-0">
          <i data-lucide="check-circle" class="w-5 h-5 text-cyan-400"></i>
         </div>
         <div>
          <h4 class="font-bold text-white mb-1">Tecnología LED RGB</h4>
          <p class="text-gray-500 text-sm">Iluminación de última generación con millones de colores personalizables</p>
         </div>
        </div>
       </div>
      </div>
      <div class="relative">
       <div class="aspect-square rounded-3xl bg-gradient-to-br from-gray-800 to-gray-900 border border-gray-700 p-8 flex items-center justify-center cyber-border">
        <div class="text-center">
         <div class="w-32 h-32 mx-auto mb-6 rounded-2xl bg-gradient-to-br from-red-500/30 via-emerald-500/30 to-cyan-500/30 flex items-center justify-center rgb-glow">
          <i data-lucide="award" class="w-16 h-16 text-white"></i>
         </div>
         <h4 class="text-3xl font-black gradient-text mb-2" style="font-family: 'Orbitron', sans-serif;">100%</h4>
         <p class="text-gray-400">Satisfacción Garantizada</p>
        </div>
       </div>
       <div class="absolute -top-4 -right-4 w-24 h-24 bg-gradient-to-br from-red-500 to-red-600 rounded-2xl flex items-center justify-center transform rotate-12 shadow-2xl">
        <div class="transform -rotate-12 text-center">
         <p class="text-2xl font-black">2</p>
         <p class="text-xs font-bold">AÑOS</p>
        </div>
       </div>
      </div>
     </div>
    </div>
   </section><!-- Contact Section -->
   <section id="contacto" class="py-20">
    <div class="max-w-4xl mx-auto px-4">
     <div class="text-center mb-12">
      <span class="inline-block px-4 py-1 rounded-full bg-purple-500/20 text-purple-400 text-sm font-medium mb-4">CONTACTO</span>
      <h3 class="text-4xl font-black mb-4" style="font-family: 'Orbitron', sans-serif;"><span class="gradient-text">¿Tienes Preguntas?</span></h3>
      <p class="text-gray-400 text-lg">Estamos aquí para ayudarte. Contáctanos y te responderemos lo antes posible.</p>
     </div>
     <div class="bg-gray-900/50 rounded-3xl border border-gray-800 p-8 cyber-border">
      <form id="contact-form" class="space-y-6">
       <div class="grid md:grid-cols-2 gap-6">
        <div>
         <label for="name" class="block text-sm font-medium text-gray-400 mb-2">Nombre</label> <input type="text" id="name" class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="Tu nombre">
        </div>
        <div>
         <label for="email" class="block text-sm font-medium text-gray-400 mb-2">Email</label> <input type="email" id="email" class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="tu@email.com">
        </div>
       </div>
       <div>
        <label for="message" class="block text-sm font-medium text-gray-400 mb-2">Mensaje</label> <textarea id="message" rows="4" class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors resize-none" placeholder="¿En qué podemos ayudarte?"></textarea>
       </div><button type="submit" class="w-full py-4 rounded-xl bg-gradient-to-r from-red-600 to-red-500 text-white font-bold text-lg hover:from-red-500 hover:to-red-400 transition-all duration-300 flex items-center justify-center gap-2"> <i data-lucide="send" class="w-5 h-5"></i> Enviar Mensaje </button>
      </form>
      <div id="form-success" class="hidden text-center py-8">
       <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-emerald-500/20 flex items-center justify-center">
        <i data-lucide="check-circle" class="w-8 h-8 text-emerald-400"></i>
       </div>
       <h4 class="text-xl font-bold text-white mb-2">¡Mensaje Enviado!</h4>
       <p class="text-gray-400">Te responderemos lo antes posible.</p>
      </div>
     </div>
    </div>
   </section><!-- Footer -->
   <footer class="border-t border-gray-800 bg-gray-900/50 py-12">
    <div class="max-w-7xl mx-auto px-4">
     <div class="grid md:grid-cols-4 gap-8 mb-8">
      <div>
       <div class="flex items-center gap-3 mb-4">
        <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-red-500 via-emerald-500 to-cyan-500 flex items-center justify-center">
         <i data-lucide="gamepad-2" class="w-5 h-5 text-white"></i>
        </div><span id="footer-logo" class="text-xl font-black gradient-text" style="font-family: 'Orbitron', sans-serif;">GAME Z Y R O</span>
       </div>
       <p class="text-gray-500 text-sm">Tu destino gaming definitivo. Productos de alta calidad para gamers exigentes.</p>
      </div>
      <div>
       <h5 class="font-bold text-white mb-4">Productos</h5>
       <ul class="space-y-2 text-gray-500 text-sm">
        <li><a href="#" class="hover:text-white transition-colors">Teclados Gaming</a></li>
        <li><a href="#" class="hover:text-white transition-colors">Ratones Gaming</a></li>
        <li><a href="#" class="hover:text-white transition-colors">Sillas Gaming</a></li>
        <li><a href="#" class="hover:text-white transition-colors">PCs Gaming</a></li>
       </ul>
      </div>
      <div>
       <h5 class="font-bold text-white mb-4">Soporte</h5>
       <ul class="space-y-2 text-gray-500 text-sm">
        <li><a href="#" class="hover:text-white transition-colors">Centro de Ayuda</a></li>
        <li><a href="#" class="hover:text-white transition-colors">Devoluciones</a></li>
        <li><a href="#" class="hover:text-white transition-colors">Garantía</a></li>
        <li><a href="#" class="hover:text-white transition-colors">Contacto</a></li>
       </ul>
      </div>
      <div>
       <h5 class="font-bold text-white mb-4">Síguenos</h5>
       <div class="flex gap-3">
        <a href="#" class="w-10 h-10 rounded-lg bg-gray-800 flex items-center justify-center text-gray-400 hover:text-white hover:bg-gray-700 transition-all"> <i data-lucide="twitter" class="w-5 h-5"></i> </a> <a href="#" class="w-10 h-10 rounded-lg bg-gray-800 flex items-center justify-center text-gray-400 hover:text-white hover:bg-gray-700 transition-all"> <i data-lucide="instagram" class="w-5 h-5"></i> </a> <a href="#" class="w-10 h-10 rounded-lg bg-gray-800 flex items-center justify-center text-gray-400 hover:text-white hover:bg-gray-700 transition-all"> <i data-lucide="youtube" class="w-5 h-5"></i> </a> <a href="#" class="w-10 h-10 rounded-lg bg-gray-800 flex items-center justify-center text-gray-400 hover:text-white hover:bg-gray-700 transition-all"> <i data-lucide="twitch" class="w-5 h-5"></i> </a>
       </div>
      </div>
     </div>
     <div class="border-t border-gray-800 pt-8 text-center text-gray-500 text-sm">
      <p>© 2026 GAME Z Y R O. Todos los derechos reservados. Productos de alta calidad para gamers.</p>
     </div>
    </div>
   </footer>
  </div>
  <script>
    // Product Data
    const products = [
      // Teclados
      { id: 1, name: "Teclado Mech Pro 65%", category: "teclados", price: 89.99, rating: 4.9, reviews: 234, badge: "Más Vendido", features: ["RGB", "Hot-Swap", "65%"], icon: "keyboard" },
      { id: 2, name: "Teclado Storm 75%", category: "teclados", price: 119.99, rating: 4.8, reviews: 189, badge: "Nuevo", features: ["RGB", "Wireless", "75%"], icon: "keyboard" },
      { id: 3, name: "Teclado Ultimate TKL", category: "teclados", price: 149.99, rating: 4.9, reviews: 312, badge: "", features: ["RGB", "Aluminio", "TKL"], icon: "keyboard" },
      { id: 4, name: "Teclado Master 100%", category: "teclados", price: 169.99, rating: 4.7, reviews: 156, badge: "Premium", features: ["RGB", "Macro", "Full"], icon: "keyboard" },
      // Ratones
      { id: 5, name: "Ratón Viper Pro", category: "ratones", price: 79.99, rating: 4.9, reviews: 445, badge: "Top Ventas", features: ["16K DPI", "RGB", "Wireless"], icon: "mouse" },
      { id: 6, name: "Ratón Phantom X", category: "ratones", price: 59.99, rating: 4.7, reviews: 289, badge: "", features: ["12K DPI", "RGB", "Ergonómico"], icon: "mouse" },
      { id: 7, name: "Ratón Thunder Elite", category: "ratones", price: 99.99, rating: 4.8, reviews: 178, badge: "Pro", features: ["25K DPI", "RGB", "Ultra-ligero"], icon: "mouse" },
      // Sillas
      { id: 8, name: "Silla Titan Pro", category: "sillas", price: 349.99, rating: 4.9, reviews: 567, badge: "Premium", features: ["Ergonómica", "4D Arms", "Lumbar"], icon: "armchair" },
      { id: 9, name: "Silla Racer Elite", category: "sillas", price: 249.99, rating: 4.7, reviews: 423, badge: "", features: ["Racing", "Reclinable", "Acolchada"], icon: "armchair" },
      { id: 10, name: "Silla Comfort Max", category: "sillas", price: 299.99, rating: 4.8, reviews: 234, badge: "Nuevo", features: ["Mesh", "Transpirable", "Ajustable"], icon: "armchair" },
      // PCs
      { id: 11, name: "PC Destroyer RTX", category: "pc", price: 1899.99, rating: 5.0, reviews: 89, badge: "Beast", features: ["RTX 4080", "i9", "32GB"], icon: "monitor" },
      { id: 12, name: "PC Storm Gaming", category: "pc", price: 1299.99, rating: 4.8, reviews: 156, badge: "", features: ["RTX 4070", "i7", "16GB"], icon: "monitor" },
      { id: 13, name: "PC Starter Pro", category: "pc", price: 899.99, rating: 4.7, reviews: 234, badge: "Económico", features: ["RTX 4060", "i5", "16GB"], icon: "monitor" },
      // Ordenadores/Portátiles
      { id: 14, name: "Laptop Fury 17", category: "pc", price: 1599.99, rating: 4.9, reviews: 112, badge: "Portátil", features: ["RTX 4070", "17\"", "144Hz"], icon: "laptop" },
      // Móviles
      { id: 15, name: "Gaming Phone X1", category: "moviles", price: 899.99, rating: 4.8, reviews: 267, badge: "Gaming", features: ["144Hz", "Snapdragon", "RGB"], icon: "smartphone" },
      { id: 16, name: "Phone Pro Gamer", category: "moviles", price: 799.99, rating: 4.7, reviews: 189, badge: "", features: ["120Hz", "12GB RAM", "5G"], icon: "smartphone" },
      // Alfombrillas
      { id: 17, name: "Alfombrilla XL RGB", category: "alfombrillas", price: 49.99, rating: 4.8, reviews: 534, badge: "Popular", features: ["90x40cm", "RGB", "Antideslizante"], icon: "rectangle-horizontal" },
      { id: 18, name: "Alfombrilla Speed Pro", category: "alfombrillas", price: 29.99, rating: 4.6, reviews: 678, badge: "", features: ["45x40cm", "Micro-textura", "Bordes cosidos"], icon: "rectangle-horizontal" },
      { id: 19, name: "Alfombrilla Control XXL", category: "alfombrillas", price: 59.99, rating: 4.9, reviews: 345, badge: "XXL", features: ["120x60cm", "RGB", "Base goma"], icon: "rectangle-horizontal" },
    ];

    // Default Config
    const defaultConfig = {
      store_name: "GAME Z Y R O",
      slogan: "Tu Destino Gaming Definitivo",
      quality_text: "Productos de Alta Calidad Premium",
      primary_color: "#dc2626",
      secondary_color: "#10b981",
      accent_color: "#06b6d4",
      background_color: "#030712",
      text_color: "#ffffff"
    };

    let currentCategory = 'all';
    let cart = [];

    // Render Products
    function renderProducts(category = 'all') {
      const grid = document.getElementById('products-grid');
      const filtered = category === 'all' ? products : products.filter(p => p.category === category);
      
      grid.innerHTML = filtered.map((product, index) => `
        <div class="product-card bg-gray-900/80 rounded-2xl border border-gray-800 overflow-hidden group" style="animation: slideIn 0.5s ease-out ${index * 0.05}s forwards; opacity: 0;" data-category="${product.category}">
          <div class="relative aspect-square bg-gradient-to-br from-gray-800 to-gray-900 p-8 flex items-center justify-center cursor-pointer" onclick="openProductDetail(${product.id}, '${product.name}', '${product.category}', ${product.price}, '${product.icon}')">
            ${product.badge ? `<span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-gradient-to-r from-red-600 to-red-500 text-xs font-bold">${product.badge}</span>` : ''}
            <div class="w-24 h-24 rounded-2xl bg-gradient-to-br from-red-500/20 via-emerald-500/20 to-cyan-500/20 flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
              <i data-lucide="${product.icon}" class="w-12 h-12 text-gray-300"></i>
            </div>
            <div class="absolute inset-0 bg-gradient-to-t from-gray-900 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end justify-center pb-4">
              <span class="text-white font-bold text-sm flex items-center gap-1"><i data-lucide="eye" class="w-4 h-4"></i> Ver Detalles</span>
            </div>
          </div>
          <div class="p-5">
            <div class="flex flex-wrap gap-1 mb-3">
              ${product.features.map(f => `<span class="px-2 py-0.5 rounded-full bg-gray-800 text-gray-400 text-xs">${f}</span>`).join('')}
            </div>
            <h4 class="font-bold text-white mb-2 line-clamp-1">${product.name}</h4>
            <div class="flex items-center gap-2 mb-3">
              <div class="flex items-center gap-1">
                <i data-lucide="star" class="w-4 h-4 text-yellow-500 fill-yellow-500"></i>
                <span class="text-sm font-medium text-white">${product.rating}</span>
              </div>
              <span class="text-gray-600">•</span>
              <span class="text-sm text-gray-500">${product.reviews} reseñas</span>
            </div>
            <div class="flex items-center justify-between">
              <span class="text-2xl font-black gradient-text">${product.price.toFixed(2)}€</span>
              <button onclick="addToCart(${product.id})" class="w-10 h-10 rounded-xl bg-gradient-to-r from-red-600 to-red-500 flex items-center justify-center text-white hover:from-red-500 hover:to-red-400 transition-all duration-300 group-hover:scale-110">
                <i data-lucide="plus" class="w-5 h-5"></i>
              </button>
            </div>
          </div>
        </div>
      `).join('');
      
      lucide.createIcons();
    }

    // Add to Cart
    function addToCart(productId) {
      const product = products.find(p => p.id === productId);
      if (product) {
        cart.push(product);
        updateCartCount();
        showNotification(`${product.name} añadido al carrito`);
      }
    }

    // Update Cart Count
    function updateCartCount() {
      const cartBadge = document.querySelector('[data-lucide="shopping-cart"]').nextElementSibling;
      cartBadge.textContent = cart.length;
    }

    // Show Notification
    function showNotification(message) {
      const notification = document.createElement('div');
      notification.className = 'fixed bottom-4 right-4 px-6 py-4 bg-gradient-to-r from-emerald-600 to-emerald-500 text-white rounded-xl shadow-2xl z-50 flex items-center gap-3 slide-in';
      notification.innerHTML = `<i data-lucide="check-circle" class="w-5 h-5"></i><span class="font-medium">${message}</span>`;
      document.body.appendChild(notification);
      lucide.createIcons();
      
      setTimeout(() => {
        notification.style.opacity = '0';
        notification.style.transform = 'translateY(20px)';
        notification.style.transition = 'all 0.3s ease';
        setTimeout(() => notification.remove(), 300);
      }, 3000);
    }

    // Category Filter
    document.querySelectorAll('.category-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.category-btn').forEach(b => {
          b.classList.remove('active', 'bg-gradient-to-r', 'from-red-600', 'to-red-500', 'text-white');
          b.classList.add('bg-gray-800', 'text-gray-400');
        });
        btn.classList.add('active', 'bg-gradient-to-r', 'from-red-600', 'to-red-500', 'text-white');
        btn.classList.remove('bg-gray-800', 'text-gray-400');
        
        currentCategory = btn.dataset.category;
        renderProducts(currentCategory);
      });
    });

    // Contact Form
    document.getElementById('contact-form').addEventListener('submit', (e) => {
      e.preventDefault();
      document.getElementById('contact-form').classList.add('hidden');
      document.getElementById('form-success').classList.remove('hidden');
      lucide.createIcons();
    });

    // Smooth Scroll
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const target = document.querySelector(this.getAttribute('href'));
        if (target) {
          target.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      });
    });

    // Apply Config
    async function applyConfig(config) {
      const logoText = document.getElementById('logo-text');
      const footerLogo = document.getElementById('footer-logo');
      const heroTitle = document.getElementById('hero-title');
      const qualityBadge = document.getElementById('quality-badge');
      
      if (logoText) logoText.textContent = config.store_name || defaultConfig.store_name;
      if (footerLogo) footerLogo.textContent = config.store_name || defaultConfig.store_name;
      if (qualityBadge) qualityBadge.textContent = config.quality_text || defaultConfig.quality_text;
      
      if (heroTitle) {
        const slogan = config.slogan || defaultConfig.slogan;
        const parts = slogan.split(' ');
        const midpoint = Math.ceil(parts.length / 2);
        heroTitle.innerHTML = `<span class="text-white">${parts.slice(0, midpoint).join(' ')}</span><br><span class="gradient-text">${parts.slice(midpoint).join(' ')}</span>`;
      }
    }

    // Initialize Element SDK
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange: applyConfig,
        mapToCapabilities: (config) => ({
          recolorables: [
            {
              get: () => config.primary_color || defaultConfig.primary_color,
              set: (value) => { config.primary_color = value; window.elementSdk.setConfig({ primary_color: value }); }
            },
            {
              get: () => config.secondary_color || defaultConfig.secondary_color,
              set: (value) => { config.secondary_color = value; window.elementSdk.setConfig({ secondary_color: value }); }
            },
            {
              get: () => config.accent_color || defaultConfig.accent_color,
              set: (value) => { config.accent_color = value; window.elementSdk.setConfig({ accent_color: value }); }
            },
            {
              get: () => config.background_color || defaultConfig.background_color,
              set: (value) => { config.background_color = value; window.elementSdk.setConfig({ background_color: value }); }
            },
            {
              get: () => config.text_color || defaultConfig.text_color,
              set: (value) => { config.text_color = value; window.elementSdk.setConfig({ text_color: value }); }
            }
          ],
          borderables: [],
          fontEditable: undefined,
          fontSizeable: undefined
        }),
        mapToEditPanelValues: (config) => new Map([
          ["store_name", config.store_name || defaultConfig.store_name],
          ["slogan", config.slogan || defaultConfig.slogan],
          ["quality_text", config.quality_text || defaultConfig.quality_text]
        ])
      });
    }

    // Initialize
    document.addEventListener('DOMContentLoaded', () => {
      renderProducts();
      lucide.createIcons();
      
      // Cart functionality
      document.getElementById('cart-btn').addEventListener('click', openCartModal);
    });

    // Cart Modal
    function openCartModal() {
      if (cart.length === 0) {
        showNotification('Tu carrito está vacío');
        return;
      }
      
      const modal = document.createElement('div');
      modal.className = 'fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4 fade-in-scale';
      
      const cartItems = cart.map((item, index) => `
        <div class="flex items-center justify-between bg-gray-800 p-4 rounded-lg border border-gray-700">
          <div>
            <p class="font-bold text-white">${item.name}</p>
            <p class="text-sm text-gray-400">${item.price.toFixed(2)}€</p>
          </div>
          <button onclick="removeFromCart(${index})" class="p-2 text-gray-400 hover:text-red-400 transition-colors">
            <i data-lucide="trash-2" class="w-5 h-5"></i>
          </button>
        </div>
      `).join('');
      
      const total = cart.reduce((sum, item) => sum + item.price, 0).toFixed(2);
      
      modal.innerHTML = `
        <div class="bg-gray-900 rounded-3xl border border-gray-800 max-w-2xl w-full max-h-[90vh] overflow-y-auto">
          <div class="sticky top-0 bg-gray-900 border-b border-gray-800 p-6 flex items-center justify-between">
            <h2 class="text-2xl font-black gradient-text" style="font-family: 'Orbitron', sans-serif;">Tu Carrito</h2>
            <button onclick="this.closest('.fixed').remove()" class="p-2 text-gray-400 hover:text-white transition-colors">
              <i data-lucide="x" class="w-6 h-6"></i>
            </button>
          </div>
          
          <div class="p-6 space-y-4">
            ${cartItems}
          </div>
          
          <div class="border-t border-gray-800 p-6 bg-gray-800/50">
            <div class="text-lg font-bold text-white mb-6">Total: <span class="gradient-text">${total}€</span></div>
            <button onclick="proceedToCheckout()" class="w-full py-4 rounded-xl bg-gradient-to-r from-red-600 to-red-500 text-white font-bold hover:from-red-500 hover:to-red-400 transition-all duration-300 flex items-center justify-center gap-2">
              <i data-lucide="arrow-right" class="w-5 h-5"></i> Ir al Pago
            </button>
          </div>
        </div>
      `;
      
      document.body.appendChild(modal);
      modal.addEventListener('click', (e) => {
        if (e.target === modal) modal.remove();
      });
      lucide.createIcons();
    }

    function removeFromCart(index) {
      cart.splice(index, 1);
      updateCartCount();
      openCartModal();
    }

    function proceedToCheckout() {
      const checkoutModal = document.createElement('div');
      checkoutModal.className = 'fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4 fade-in-scale';
      
      checkoutModal.innerHTML = `
        <div class="bg-gray-900 rounded-3xl border border-gray-800 max-w-2xl w-full max-h-[90vh] overflow-y-auto">
          <div class="sticky top-0 bg-gray-900 border-b border-gray-800 p-6 flex items-center justify-between">
            <h2 class="text-2xl font-black gradient-text" style="font-family: 'Orbitron', sans-serif;">Información de Envío</h2>
            <button onclick="this.closest('.fixed').remove()" class="p-2 text-gray-400 hover:text-white transition-colors">
              <i data-lucide="x" class="w-6 h-6"></i>
            </button>
          </div>
          
          <form id="checkout-form" class="p-6 space-y-6">
            <div class="grid md:grid-cols-2 gap-6">
              <div>
                <label class="block text-sm font-medium text-gray-400 mb-2">Nombre Completo</label>
                <input type="text" required class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="Juan García">
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-400 mb-2">Email</label>
                <input type="email" required class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="tu@email.com">
              </div>
            </div>
            
            <div class="grid md:grid-cols-2 gap-6">
              <div>
                <label class="block text-sm font-medium text-gray-400 mb-2">Teléfono</label>
                <input type="tel" required class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="+34 612 345 678">
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-400 mb-2">Código Postal</label>
                <input type="text" required class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="28001">
              </div>
            </div>
            
            <div>
              <label class="block text-sm font-medium text-gray-400 mb-2">Dirección</label>
              <input type="text" required class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="Calle Principal, 123">
            </div>
            
            <div>
              <label class="block text-sm font-medium text-gray-400 mb-2">Ciudad</label>
              <input type="text" required class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="Madrid">
            </div>
            
            <div>
              <label class="block text-sm font-medium text-gray-400 mb-2">Comunidad Autónoma</label>
              <input type="text" required class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 transition-colors" placeholder="Madrid">
            </div>
            
            <div class="bg-gray-800/50 border border-gray-700 rounded-xl p-4">
              <p class="text-sm text-gray-400 mb-4">Total del pedido: <span class="text-xl font-bold gradient-text">${cart.reduce((sum, item) => sum + item.price, 0).toFixed(2)}€</span></p>
              <button type="submit" class="w-full py-3 rounded-xl bg-gradient-to-r from-red-600 to-red-500 text-white font-bold hover:from-red-500 hover:to-red-400 transition-all duration-300">
                Confirmar Pedido
              </button>
            </div>
          </form>
        </div>
      `;
      
      document.body.appendChild(checkoutModal);
      
      checkoutModal.querySelector('#checkout-form').addEventListener('submit', (e) => {
        e.preventDefault();
        checkoutModal.remove();
        cart = [];
        updateCartCount();
        showNotification('¡Pedido confirmado! Te enviaremos un email de confirmación pronto. 🎮');
      });
      
      checkoutModal.addEventListener('click', (e) => {
        if (e.target === checkoutModal) checkoutModal.remove();
      });
      lucide.createIcons();
    }

    // Product Detail Modal
    function openProductDetail(productId, name, category, price, icon) {
      const detailModal = document.createElement('div');
      detailModal.className = 'fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4 fade-in-scale';
      
      const categoryNames = {
        teclados: 'Teclado Gaming',
        ratones: 'Ratón Gaming',
        sillas: 'Silla Gaming',
        pc: 'PC/Ordenador Gaming',
        moviles: 'Móvil Gaming',
        alfombrillas: 'Alfombrilla Gaming'
      };
      
      const descriptions = {
        teclados: 'Teclado mecánico con switches de última generación, iluminación RGB personalizable y una construcción premium de aluminio y ABS. Ideal para gaming competitivo y typing confortables largas sesiones.',
        ratones: 'Ratón gaming de alta precisión con sensor óptico avanzado, múltiples botones programables y ergonomía perfecta para diestros. Iluminación RGB sincronizable.',
        sillas: 'Silla gaming ergonómica con soporte lumbar ajustable, reposabrazos 4D, reclinación hasta 180° y base de acero reforzada. Cuero PU de alta calidad.',
        pc: 'PC gaming de alto rendimiento construido con componentes de última generación, refrigeración líquida y sistema RGB sincronizable. Entrega con SO instalado.',
        moviles: 'Smartphone gaming con pantalla de 144Hz, procesador tope de gama, batería de larga duración y sistema de refrigeración integrado para sesiones gaming intensas.',
        alfombrillas: 'Alfombrilla XXL de tela con base antideslizante, bordes cosidos reforzados e iluminación RGB sincronizable. Superficie optimizada para mouse y teclado.'
      };
      
      detailModal.innerHTML = `
        <div class="bg-gray-900 rounded-3xl border border-gray-800 max-w-2xl w-full max-h-[90vh] overflow-y-auto">
          <div class="sticky top-0 bg-gray-900 border-b border-gray-800 p-6 flex items-center justify-between">
            <h2 class="text-2xl font-black gradient-text" style="font-family: 'Orbitron', sans-serif;">${categoryNames[category] || 'Producto'}</h2>
            <button onclick="this.closest('.fixed').remove()" class="p-2 text-gray-400 hover:text-white transition-colors">
              <i data-lucide="x" class="w-6 h-6"></i>
            </button>
          </div>
          
          <div class="p-8 space-y-8">
            <!-- Visualización del producto -->
            <div class="w-full aspect-square bg-gradient-to-br from-gray-800 to-gray-900 rounded-2xl border border-gray-800 flex items-center justify-center">
              <div class="w-32 h-32 rounded-3xl bg-gradient-to-br from-red-500/30 via-emerald-500/30 to-cyan-500/30 flex items-center justify-center rgb-glow">
                <i data-lucide="${icon}" class="w-20 h-20 text-white"></i>
              </div>
            </div>
            
            <!-- Información del producto -->
            <div class="space-y-6">
              <div>
                <h3 class="text-3xl font-black text-white mb-2" style="font-family: 'Orbitron', sans-serif;">${name}</h3>
                <div class="flex items-center gap-3">
                  <div class="flex items-center gap-1">
                    <i data-lucide="star" class="w-5 h-5 text-yellow-500 fill-yellow-500"></i>
                    <span class="font-bold text-white">4.9</span>
                  </div>
                  <span class="text-gray-600">•</span>
                  <span class="text-gray-400">500+ reseñas</span>
                </div>
              </div>
              
              <div class="py-6 border-t border-b border-gray-800">
                <p class="text-2xl font-black gradient-text">${price.toFixed(2)}€</p>
              </div>
              
              <div class="bg-gray-800/50 rounded-xl p-6 border border-gray-700">
                <h4 class="font-bold text-white mb-3">Descripción del Producto</h4>
                <p class="text-gray-300 leading-relaxed">${descriptions[category] || 'Producto gaming de alta calidad premium.'}</p>
              </div>
              
              <div class="grid md:grid-cols-2 gap-4">
                <div class="bg-gray-800/50 rounded-xl p-4 border border-gray-700">
                  <p class="text-sm text-gray-400 mb-2">Envío</p>
                  <p class="font-bold text-white">Gratis en +50€</p>
                </div>
                <div class="bg-gray-800/50 rounded-xl p-4 border border-gray-700">
                  <p class="text-sm text-gray-400 mb-2">Garantía</p>
                  <p class="font-bold text-white">2 años completa</p>
                </div>
              </div>
              
              <button onclick="addToCart(${productId}); this.closest('.fixed').remove(); showNotification('Añadido al carrito');" class="w-full py-4 rounded-xl bg-gradient-to-r from-red-600 to-red-500 text-white font-bold text-lg hover:from-red-500 hover:to-red-400 transition-all duration-300 flex items-center justify-center gap-2">
                <i data-lucide="shopping-bag" class="w-5 h-5"></i> Añadir al Carrito
              </button>
            </div>
          </div>
        </div>
      `;
      
      document.body.appendChild(detailModal);
      detailModal.addEventListener('click', (e) => {
        if (e.target === detailModal) detailModal.remove();
      });
      lucide.createIcons();
    }
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9d9b7825f783cbb8',t:'MTc3MzA3Mzg4MC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
