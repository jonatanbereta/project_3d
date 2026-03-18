<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import * as THREE from 'three';

gsap.registerPlugin(ScrollTrigger);

const canvasContainer = ref(null);
const title = ref(null);
let scene, camera, renderer, particles, cube;
let animationFrameId;

// Lazy Loading com Intersection Observer
const setupLazyLoading = () => {
  const lazyElements = document.querySelectorAll('.lazy-load');
  
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('loaded');
        observer.unobserve(entry.target);
      }
    });
  }, {
    rootMargin: '50px'
  });

  lazyElements.forEach(el => observer.observe(el));
};

// Configuração da cena 3D
const init3DScene = () => {
  if (!canvasContainer.value) return;

  // Cena
  scene = new THREE.Scene();
  
  // Câmera
  camera = new THREE.PerspectiveCamera(
    75,
    window.innerWidth / window.innerHeight,
    0.1,
    1000
  );
  camera.position.z = 5;

  // Renderer
  renderer = new THREE.WebGLRenderer({ 
    alpha: true,
    antialias: true,
    powerPreference: 'high-performance' // Otimização
  });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Limita para performance
  canvasContainer.value.appendChild(renderer.domElement);

  // Geometria principal - Cubo icônico
  const geometry = new THREE.BoxGeometry(2, 2, 2);
  const material = new THREE.MeshNormalMaterial({ wireframe: true });
  cube = new THREE.Mesh(geometry, material);
  scene.add(cube);

  // Sistema de partículas
  const particlesGeometry = new THREE.BufferGeometry();
  const particlesCount = 1000;
  const positions = new Float32Array(particlesCount * 3);

  for (let i = 0; i < particlesCount * 3; i++) {
    positions[i] = (Math.random() - 0.5) * 10;
  }

  particlesGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
  const particlesMaterial = new THREE.PointsMaterial({
    size: 0.02,
    color: 0x00ff88,
    transparent: true,
    opacity: 0.6
  });

  particles = new THREE.Points(particlesGeometry, particlesMaterial);
  scene.add(particles);

  // Resize handler
  window.addEventListener('resize', onWindowResize);
};

const onWindowResize = () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
};

// Loop de animação otimizado
const animate = () => {
  animationFrameId = requestAnimationFrame(animate);

  // Rotação suave
  cube.rotation.x += 0.005;
  cube.rotation.y += 0.005;
  
  particles.rotation.y += 0.001;

  renderer.render(scene, camera);
};

// Configuração das animações GSAP
const setupGSAPAnimations = () => {
  // Hero entrance
  gsap.from('.hero-content', {
    duration: 1.5,
    y: 100,
    opacity: 0,
    ease: 'power4.out',
    delay: 0.3
  });

  gsap.from('.hero-content h1', {
    duration: 2,
    scale: 0.8,
    opacity: 0,
    ease: 'elastic.out(1, 0.5)',
    delay: 0.5
  });

  // Parallax no vídeo
  gsap.to('.video-background', {
    scrollTrigger: {
      trigger: '.hero-section',
      start: 'top top',
      end: 'bottom top',
      scrub: 1,
    },
    scale: 1.3,
    opacity: 0.3,
    y: 200
  });

  // Animação da cena 3D ao scroll
  gsap.to(cube.rotation, {
    scrollTrigger: {
      trigger: '.canvas-section',
      start: 'top bottom',
      end: 'bottom top',
      scrub: 2,
    },
    x: Math.PI * 2,
    y: Math.PI * 2
  });

  // Revelação de seções com efeito stagger
  gsap.utils.toArray('.reveal').forEach((section, index) => {
    // Define estado inicial
    gsap.set(section, { opacity: 0, y: 150, scale: 0.95 });
    
    const tl = gsap.timeline({
      scrollTrigger: {
        trigger: section,
        start: 'top 80%',
        toggleActions: 'play none none none',
      }
    });

    tl.to(section, {
      duration: 1.2,
      y: 0,
      opacity: 1,
      scale: 1,
      ease: 'power3.out'
    });

    // Anima elementos filhos
    const children = section.querySelectorAll('.reveal-item');
    if (children.length) {
      gsap.set(children, { opacity: 0, y: 50 });
      tl.to(children, {
        duration: 0.8,
        y: 0,
        opacity: 1,
        stagger: 0.1,
        ease: 'power2.out'
      }, '-=0.8');
    }
  });

  // Efeito de texto split (revelação por letras)
  gsap.utils.toArray('.split-text').forEach(text => {
    const chars = text.textContent.split('');
    text.innerHTML = chars.map(char => 
      `<span class="char">${char === ' ' ? '&nbsp;' : char}</span>`
    ).join('');

    gsap.from(text.querySelectorAll('.char'), {
      scrollTrigger: {
        trigger: text,
        start: 'top 85%',
      },
      duration: 0.05,
      opacity: 0,
      y: 20,
      stagger: 0.03,
      ease: 'power1.out'
    });
  });

  // Parallax em múltiplas camadas
  gsap.utils.toArray('.parallax-layer').forEach((layer, i) => {
    const depth = (i + 1) * 50;
    gsap.to(layer, {
      scrollTrigger: {
        trigger: layer.parentElement,
        start: 'top bottom',
        end: 'bottom top',
        scrub: true,
      },
      y: -depth,
      ease: 'none'
    });
  });
};

onMounted(() => {
  init3DScene();
  animate();
  setupGSAPAnimations();
  setupLazyLoading();
});

onBeforeUnmount(() => {
  // Cleanup para evitar memory leaks
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId);
  }
  
  if (renderer) {
    renderer.dispose();
  }
  
  window.removeEventListener('resize', onWindowResize);
  ScrollTrigger.getAll().forEach(trigger => trigger.kill());
});
</script>

<template>
  <div class="site-container">
    <!-- Navbar fixa -->
    <header class="navbar">
      <div class="logo">ROCKSTAR</div>
      <nav>
        <span>JOGOS</span>
        <span>NOTÍCIAS</span>
        <span>SUPORTE</span>
      </nav>
    </header>

    <!-- Hero Section com vídeo -->
    <section class="hero-section">
      <div class="video-container">
        <video autoplay muted loop playsinline class="video-background">
          <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
        </video>
      </div>
      <div class="hero-content">
        <h1 ref="title">GRAND THEFT AUTO VI</h1>
        <p class="hero-subtitle">Chegando em 2025</p>
        <button class="cta-button">ASSISTIR TRAILER</button>
      </div>
    </section>

    <!-- Seção com Canvas 3D -->
    <section class="canvas-section reveal">
      <div ref="canvasContainer" class="canvas-container"></div>
      <div class="canvas-overlay">
        <h2 class="split-text">EXPERIÊNCIA IMERSIVA</h2>
        <p class="reveal-item">Uma nova era de mundo aberto</p>
      </div>
    </section>

    <!-- Seção de conteúdo 1 -->
    <section class="content-section reveal parallax-container">
      <div class="parallax-layer">
        <h2 class="split-text">BEM-VINDO A VICE CITY</h2>
      </div>
      <div class="parallax-layer reveal-item">
        <p class="section-description">
          Uma evolução massiva na experiência de mundo aberto. Explore a cidade mais vibrante e detalhada já criada.
        </p>
      </div>
      <div class="grid-container lazy-load">
        <div class="grid-item reveal-item">
          <div class="image-placeholder">
            <span>VISUAL 01</span>
          </div>
        </div>
        <div class="grid-item reveal-item">
          <div class="image-placeholder">
            <span>VISUAL 02</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Seção de conteúdo 2 -->
    <section class="content-section reveal dark-section">
      <h2 class="split-text">PERSONAGENS INESQUECÍVEIS</h2>
      <div class="character-grid lazy-load">
        <div class="character-card reveal-item">
          <div class="character-image">
            <span>LUCIA</span>
          </div>
          <h3>Protagonista Principal</h3>
          <p>Uma história épica de crime e redenção</p>
        </div>
        <div class="character-card reveal-item">
          <div class="character-image">
            <span>JASON</span>
          </div>
          <h3>Parceiro de Crime</h3>
          <p>Juntos em uma jornada sem volta</p>
        </div>
      </div>
    </section>

    <!-- Seção de features -->
    <section class="features-section reveal">
      <h2 class="split-text">RECURSOS INOVADORES</h2>
      <div class="features-grid lazy-load">
        <div class="feature-item reveal-item">
          <div class="feature-icon">🌆</div>
          <h3>Mundo Aberto Dinâmico</h3>
          <p>Cada esquina conta uma história</p>
        </div>
        <div class="feature-item reveal-item">
          <div class="feature-icon">🚗</div>
          <h3>Veículos Realistas</h3>
          <p>Física e controle aprimorados</p>
        </div>
        <div class="feature-item reveal-item">
          <div class="feature-icon">🎮</div>
          <h3>Gameplay Revolucionário</h3>
          <p>Mecânicas nunca vistas antes</p>
        </div>
        <div class="feature-item reveal-item">
          <div class="feature-icon">🌴</div>
          <h3>Ambiente Vivo</h3>
          <p>NPCs com rotinas reais</p>
        </div>
      </div>
    </section>

    <!-- Footer CTA -->
    <section class="footer-cta reveal">
      <h2 class="split-text">PREPARE-SE PARA A REVOLUÇÃO</h2>
      <button class="cta-button large">PRÉ-ENCOMENDAR AGORA</button>
    </section>

    <footer class="site-footer">
      <p>&copy; 2025 Rockstar Games. Demonstração criada para fins educacionais.</p>
    </footer>
  </div>
</template>

<style scoped>
/* Reset e Base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.site-container {
  background-color: #000;
  color: #fff;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  overflow-x: hidden;
}

/* Navbar */
.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  padding: 25px 50px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 1000;
  background: linear-gradient(to bottom, rgba(0,0,0,0.9), transparent);
  backdrop-filter: blur(10px);
}

.logo {
  font-size: 1.5rem;
  font-weight: 900;
  letter-spacing: 2px;
  color: #fff;
}

nav {
  display: flex;
  gap: 40px;
  font-size: 0.9rem;
  font-weight: 600;
}

nav span {
  cursor: pointer;
  transition: color 0.3s;
  letter-spacing: 1px;
}

nav span:hover {
  color: #00ff88;
}

/* Hero Section */
.hero-section {
  position: relative;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.video-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.video-background {
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: brightness(0.7);
}

.hero-content {
  position: relative;
  z-index: 10;
  text-align: center;
  padding: 20px;
}

.hero-content h1 {
  font-size: clamp(3rem, 8vw, 7rem);
  font-weight: 900;
  letter-spacing: -3px;
  margin-bottom: 20px;
  text-shadow: 0 10px 40px rgba(0,0,0,0.8);
  background: linear-gradient(135deg, #fff 0%, #00ff88 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: 1.5rem;
  letter-spacing: 4px;
  margin-bottom: 30px;
  opacity: 0.9;
}

/* Canvas 3D Section */
.canvas-section {
  position: relative;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: radial-gradient(circle at center, #0a0a0a, #000);
}

.canvas-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

.canvas-overlay {
  position: relative;
  z-index: 10;
  text-align: center;
  pointer-events: none;
}

.canvas-overlay h2 {
  font-size: clamp(2.5rem, 6vw, 5rem);
  font-weight: 900;
  margin-bottom: 20px;
  letter-spacing: -2px;
}

/* Content Sections */
.content-section {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 100px 50px;
  position: relative;
}

.parallax-container {
  background: linear-gradient(180deg, #000 0%, #0a0520 50%, #000 100%);
}

.dark-section {
  background: #050505;
}

.content-section h2 {
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 900;
  margin-bottom: 30px;
  text-align: center;
  letter-spacing: -2px;
}

.section-description {
  font-size: 1.3rem;
  max-width: 700px;
  text-align: center;
  line-height: 1.8;
  opacity: 0.9;
  margin-bottom: 60px;
}

/* Grid Layouts */
.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 40px;
  width: 100%;
  max-width: 1200px;
  margin-top: 40px;
}

.grid-item {
  aspect-ratio: 16/9;
  overflow: hidden;
  border-radius: 10px;
}

.image-placeholder {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  font-weight: 700;
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

.grid-item:hover .image-placeholder {
  transform: scale(1.05);
}

/* Character Grid */
.character-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 60px;
  width: 100%;
  max-width: 1000px;
  margin-top: 60px;
}

.character-card {
  text-align: center;
  transition: transform 0.3s ease;
}

.character-card:hover {
  transform: translateY(-10px);
}

.character-image {
  width: 100%;
  aspect-ratio: 3/4;
  background: linear-gradient(135deg, #1a1a1a, #3a3a3a);
  border-radius: 15px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  font-weight: 900;
  color: #00ff88;
}

.character-card h3 {
  font-size: 1.5rem;
  margin-bottom: 10px;
}

.character-card p {
  opacity: 0.7;
  font-size: 1rem;
}

/* Features Section */
.features-section {
  background: linear-gradient(180deg, #000 0%, #0f0f0f 100%);
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 50px;
  width: 100%;
  max-width: 1200px;
  margin-top: 60px;
}

.feature-item {
  text-align: center;
  padding: 40px 20px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.3s ease;
}

.feature-item:hover {
  background: rgba(0, 255, 136, 0.05);
  border-color: rgba(0, 255, 136, 0.2);
  transform: translateY(-5px);
}

.feature-icon {
  font-size: 4rem;
  margin-bottom: 20px;
}

.feature-item h3 {
  font-size: 1.3rem;
  margin-bottom: 15px;
  font-weight: 700;
}

.feature-item p {
  opacity: 0.7;
  font-size: 0.95rem;
  line-height: 1.6;
}

/* Buttons */
.cta-button {
  padding: 18px 50px;
  background: linear-gradient(135deg, #fff, #e0e0e0);
  color: #000;
  border: none;
  font-weight: 900;
  font-size: 1rem;
  letter-spacing: 2px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border-radius: 50px;
  text-transform: uppercase;
  box-shadow: 0 10px 40px rgba(255, 255, 255, 0.2);
}

.cta-button:hover {
  transform: scale(1.05);
  box-shadow: 0 15px 60px rgba(255, 255, 255, 0.3);
}

.cta-button.large {
  padding: 25px 70px;
  font-size: 1.2rem;
}

/* Footer CTA */
.footer-cta {
  min-height: 60vh;
  background: radial-gradient(circle at center, #0f0f0f, #000);
}

/* Site Footer */
.site-footer {
  padding: 40px;
  text-align: center;
  background: #000;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  opacity: 0.5;
  font-size: 0.9rem;
}

/* Lazy Load Animation */
.lazy-load {
  opacity: 0;
  transition: opacity 0.6s ease;
}

.lazy-load.loaded {
  opacity: 1;
}

/* Split Text Characters */
.char {
  display: inline-block;
}

/* Parallax Layers */
.parallax-layer {
  will-change: transform;
}

/* Reveal Items */
.reveal {
  will-change: transform, opacity;
}

.reveal-item {
  will-change: transform, opacity;
}

/* Performance Optimizations */
.video-background,
.canvas-container,
.parallax-layer {
  will-change: transform;
  transform: translateZ(0);
  backface-visibility: hidden;
}

/* Responsive */
@media (max-width: 768px) {
  .navbar {
    padding: 20px 25px;
  }

  nav {
    gap: 20px;
    font-size: 0.8rem;
  }

  .hero-content h1 {
    font-size: 3rem;
  }

  .content-section {
    padding: 60px 25px;
  }

  .grid-container,
  .character-grid,
  .features-grid {
    grid-template-columns: 1fr;
    gap: 30px;
  }

  .feature-item {
    padding: 30px 15px;
  }
}

/* Smooth Scrolling */
html {
  scroll-behavior: smooth;
}
</style>