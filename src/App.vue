<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const servicios = [
  {
    titulo: 'Atención 24/7 en tu habitación',
    desc: 'Un médico disponible a cualquier hora, directo en tu habitación de hotel. Sin traslados, sin esperas.',
    icono: '🏨'
  },
  {
    titulo: 'Consulta médica inmediata',
    desc: 'Diagnóstico y tratamiento para malestares durante tu estancia, con profesionales certificados.',
    icono: '🩺'
  },
  {
    titulo: 'Telemedicina',
    desc: 'Conéctate con un médico desde tu dispositivo cuando lo necesites, estés donde estés.',
    icono: '📱'
  },
  {
    titulo: 'Seguimiento personalizado',
    desc: 'Acompañamiento continuo para que tu recuperación sea rápida y segura.',
    icono: '💙'
  }
]

const pasos = [
  { num: '1', titulo: 'Solicita', desc: 'Escanea el código QR o llama desde tu habitación.' },
  { num: '2', titulo: 'Conecta', desc: 'Un médico se comunica contigo en minutos.' },
  { num: '3', titulo: 'Recibe atención', desc: 'Consulta en tu habitación o por videollamada.' }
]
</script>

<template>
  <div class="page">
    <!-- NAVBAR -->
    <header class="navbar">
      <div class="container nav-inner">
        <a href="#" class="brand">
          <span class="brand-icon">✚</span>
          <span class="brand-text">
            <strong>Domédica</strong>
            <small>Un médico siempre cerca de ti</small>
          </span>
        </a>

        <nav class="nav-links" :class="{ open: menuOpen }">
          <a href="#servicios" @click="menuOpen = false">Servicios</a>
          <a href="#como-funciona" @click="menuOpen = false">Cómo funciona</a>
          <a href="#contacto" @click="menuOpen = false">Contacto</a>
          <a href="#contacto" class="btn btn-primary nav-cta" @click="menuOpen = false">Solicitar atención</a>
        </nav>

        <button class="hamburger" @click="menuOpen = !menuOpen" aria-label="Menú">
          <span></span><span></span><span></span>
        </button>
      </div>
    </header>

    <!-- HERO -->
    <section class="hero">
      <div class="container hero-inner">
        <div class="hero-text">
          <span class="badge">Atención médica 24/7</span>
          <h1>¿Un malestar durante tu estancia?</h1>
          <p class="lead">
            Un médico siempre cerca de ti. Atención profesional directa en tu
            habitación, sin traslados y sin esperas.
          </p>
          <div class="hero-actions">
            <a href="#contacto" class="btn btn-primary">Solicitar atención</a>
            <a href="#servicios" class="btn btn-ghost">Conocer servicios</a>
          </div>
        </div>
        <div class="hero-card">
          <div class="hero-card-icon">✚</div>
          <h3>Nuestros Servicios</h3>
          <p>Atención 24/7 en tu habitación</p>
          <ul>
            <li>Médicos certificados</li>
            <li>Respuesta en minutos</li>
            <li>Cobertura en hoteles</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- SERVICIOS -->
    <section id="servicios" class="section">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Servicios</span>
          <h2>Cuidado médico donde lo necesites</h2>
          <p>Soluciones de salud diseñadas para tu comodidad y tranquilidad.</p>
        </div>
        <div class="grid">
          <article v-for="s in servicios" :key="s.titulo" class="card">
            <div class="card-icon">{{ s.icono }}</div>
            <h3>{{ s.titulo }}</h3>
            <p>{{ s.desc }}</p>
          </article>
        </div>
      </div>
    </section>

    <!-- CÓMO FUNCIONA -->
    <section id="como-funciona" class="section section-alt">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Cómo funciona</span>
          <h2>Atención en 3 simples pasos</h2>
        </div>
        <div class="steps">
          <div v-for="p in pasos" :key="p.num" class="step">
            <div class="step-num">{{ p.num }}</div>
            <h3>{{ p.titulo }}</h3>
            <p>{{ p.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA / CONTACTO -->
    <section id="contacto" class="cta">
      <div class="container cta-inner">
        <h2>¿Necesitas un médico ahora?</h2>
        <p>Estamos disponibles las 24 horas, los 7 días de la semana.</p>
        <div class="cta-actions">
          <a href="tel:+529122932225" class="btn btn-light">📞 (912) 293-2225</a>
          <a href="mailto:contacto@domedica.mx" class="btn btn-outline-light">Escríbenos</a>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
      <div class="container footer-inner">
        <div class="brand brand-footer">
          <span class="brand-icon">✚</span>
          <span class="brand-text">
            <strong>Domédica</strong>
            <small>Un médico siempre cerca de ti</small>
          </span>
        </div>
        <p class="footer-copy">© 2026 Domédica. Todos los derechos reservados.</p>
      </div>
    </footer>
  </div>
</template>

<style>
/* ---- Paleta de marca Domédica ---- */
:root {
  --azul-profundo: #133e68;
  --azul-navy: #305065;
  --verde-salvia: #607f70;
  --gris-oscuro: #575756;
  --gris-claro: #999999;
  --beige: #f4efeb;
  --blanco: #ffffff;
}

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: 'Montserrat', 'Segoe UI', system-ui, sans-serif;
  color: var(--gris-oscuro);
  line-height: 1.6;
  background: var(--blanco);
}

.container { width: min(1140px, 90%); margin: 0 auto; }

h1, h2, h3 { color: var(--azul-profundo); line-height: 1.2; }

/* ---- Botones ---- */
.btn {
  display: inline-block;
  padding: 0.85rem 1.6rem;
  border-radius: 8px;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.2s ease;
  cursor: pointer;
}
.btn-primary { background: var(--azul-profundo); color: #fff; }
.btn-primary:hover { background: var(--azul-navy); transform: translateY(-2px); }
.btn-ghost { color: var(--azul-profundo); border: 2px solid var(--azul-profundo); }
.btn-ghost:hover { background: var(--azul-profundo); color: #fff; }
.btn-light { background: #fff; color: var(--azul-profundo); }
.btn-light:hover { transform: translateY(-2px); }
.btn-outline-light { color: #fff; border: 2px solid rgba(255,255,255,0.7); }
.btn-outline-light:hover { background: rgba(255,255,255,0.15); }

/* ---- Navbar ---- */
.navbar {
  position: sticky; top: 0; z-index: 50;
  background: #fff;
  box-shadow: 0 2px 12px rgba(19,62,104,0.08);
}
.nav-inner { display: flex; align-items: center; justify-content: space-between; padding: 0.9rem 0; }
.brand { display: flex; align-items: center; gap: 0.6rem; text-decoration: none; }
.brand-icon {
  display: grid; place-items: center;
  width: 40px; height: 40px;
  background: var(--azul-profundo); color: #fff;
  border-radius: 10px; font-size: 1.3rem; font-weight: 700;
}
.brand-text strong { display: block; color: var(--azul-profundo); font-size: 1.15rem; }
.brand-text small { color: var(--gris-claro); font-size: 0.72rem; }

.nav-links { display: flex; align-items: center; gap: 1.6rem; }
.nav-links a { color: var(--gris-oscuro); text-decoration: none; font-weight: 500; }
.nav-links a:hover { color: var(--azul-profundo); }
.nav-cta { color: #fff; }

.hamburger { display: none; flex-direction: column; gap: 5px; background: none; border: none; cursor: pointer; }
.hamburger span { width: 26px; height: 3px; background: var(--azul-profundo); border-radius: 2px; }

/* ---- Hero ---- */
.hero {
  background: linear-gradient(135deg, var(--azul-profundo) 0%, var(--azul-navy) 100%);
  color: #fff;
  padding: 5rem 0;
}
.hero-inner { display: grid; grid-template-columns: 1.2fr 0.8fr; gap: 3rem; align-items: center; }
.hero-text h1 { color: #fff; font-size: clamp(2rem, 5vw, 3.2rem); margin: 1rem 0; }
.badge {
  display: inline-block; background: rgba(255,255,255,0.15);
  padding: 0.35rem 0.9rem; border-radius: 30px; font-size: 0.85rem; font-weight: 600;
}
.lead { font-size: 1.15rem; opacity: 0.92; margin-bottom: 2rem; }
.hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; }

.hero-card {
  background: #fff; color: var(--gris-oscuro);
  padding: 2rem; border-radius: 16px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.25);
}
.hero-card-icon {
  width: 54px; height: 54px; display: grid; place-items: center;
  background: var(--azul-profundo); color: #fff; border-radius: 12px;
  font-size: 1.6rem; margin-bottom: 1rem;
}
.hero-card h3 { margin-bottom: 0.4rem; }
.hero-card ul { list-style: none; margin-top: 1rem; }
.hero-card li { padding: 0.4rem 0 0.4rem 1.6rem; position: relative; }
.hero-card li::before {
  content: '✓'; position: absolute; left: 0;
  color: var(--verde-salvia); font-weight: 700;
}

/* ---- Secciones ---- */
.section { padding: 5rem 0; }
.section-alt { background: var(--beige); }
.section-head { text-align: center; max-width: 640px; margin: 0 auto 3rem; }
.eyebrow {
  color: var(--verde-salvia); font-weight: 700;
  text-transform: uppercase; letter-spacing: 1px; font-size: 0.85rem;
}
.section-head h2 { font-size: clamp(1.6rem, 4vw, 2.4rem); margin: 0.5rem 0; }

.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.5rem; }
.card {
  background: #fff; padding: 2rem; border-radius: 14px;
  border: 1px solid #eee; transition: all 0.25s ease;
}
.card:hover { transform: translateY(-6px); box-shadow: 0 16px 40px rgba(19,62,104,0.12); border-color: transparent; }
.card-icon {
  width: 56px; height: 56px; display: grid; place-items: center;
  background: var(--beige); border-radius: 12px; font-size: 1.7rem; margin-bottom: 1rem;
}
.card h3 { font-size: 1.15rem; margin-bottom: 0.5rem; }

/* ---- Pasos ---- */
.steps { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 2rem; }
.step { text-align: center; }
.step-num {
  width: 64px; height: 64px; margin: 0 auto 1rem;
  display: grid; place-items: center;
  background: var(--azul-profundo); color: #fff;
  border-radius: 50%; font-size: 1.6rem; font-weight: 700;
}

/* ---- CTA ---- */
.cta {
  background: var(--azul-navy); color: #fff;
  padding: 4.5rem 0; text-align: center;
}
.cta h2 { color: #fff; font-size: clamp(1.6rem, 4vw, 2.4rem); }
.cta p { opacity: 0.9; margin: 0.8rem 0 2rem; }
.cta-actions { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }

/* ---- Footer ---- */
.footer { background: var(--azul-profundo); color: #fff; padding: 2.5rem 0; }
.footer-inner { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 1rem; }
.brand-footer .brand-text strong { color: #fff; }
.brand-footer .brand-text small { color: rgba(255,255,255,0.6); }
.footer-copy { color: rgba(255,255,255,0.6); font-size: 0.9rem; }

/* ---- Responsive ---- */
@media (max-width: 860px) {
  .hero-inner { grid-template-columns: 1fr; }
  .hamburger { display: flex; }
  .nav-links {
    position: absolute; top: 100%; left: 0; right: 0;
    background: #fff; flex-direction: column; align-items: flex-start;
    padding: 1rem 5%; gap: 1rem;
    box-shadow: 0 10px 20px rgba(0,0,0,0.1);
    display: none;
  }
  .nav-links.open { display: flex; }
  .nav-cta { width: 100%; text-align: center; }
}
</style>