<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aura Studio · Preview</title>
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'><defs><linearGradient id='g' x1='0%25' y1='0%25' x2='100%25' y2='100%25'><stop offset='0%25' stop-color='%23a87cff'/><stop offset='100%25' stop-color='%23ff5ec4'/></linearGradient></defs><rect width='64' height='64' rx='14' fill='%230a0510'/><text x='32' y='44' font-family='Georgia, serif' font-size='38' font-weight='bold' fill='url(%23g)' text-anchor='middle'>A</text></svg>">

<!-- ⚡ Performance: preconnect a Google Fonts (ahorra ~300ms de handshake) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<!-- ⚡ Fuentes asíncronas con fallback (no bloquean el render) -->
<link rel="preload" as="style" href="https://fonts.googleapis.com/css2?family=Syne:wght@600;700;800&family=Inter:wght@300;400;500;600&family=Italiana&display=swap">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Syne:wght@600;700;800&family=Inter:wght@300;400;500;600&family=Italiana&display=swap" media="print" onload="this.media='all'">
<noscript><link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Syne:wght@600;700;800&family=Inter:wght@300;400;500;600&family=Italiana&display=swap"></noscript>

<style>
/* ============================================
   AURA STUDIO — Design System
   ============================================ */

:root {
  --bg-black: #0a0510;
  --bg-deep: #120820;
  --bg-card: #1a0e2e;
  --bg-card-hover: #221036;
  --lila-soft: #c9a9ff;
  --lila: #a87cff;
  --lila-deep: #6e3ed0;
  --purple-glow: #8a4fff;
  --pink-neon: #ff5ec4;
  --pink-soft: #ffb3e1;
  --pink-deep: #d63a9d;
  --text-primary: #f5ecff;
  --text-secondary: #b8a8d4;
  --text-muted: #7a6b8f;
  --border-soft: rgba(168, 124, 255, 0.18);
  --border-glow: rgba(255, 94, 196, 0.35);
  --font-display: 'Syne', sans-serif;
  --font-script: 'Italiana', serif;
  --font-body: 'Inter', sans-serif;
  --max-width: 1280px;
  --section-pad: clamp(4rem, 10vw, 8rem);
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --transition: 0.5s var(--ease-out);
}

* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }

body {
  font-family: var(--font-body);
  background: var(--bg-black);
  color: var(--text-primary);
  line-height: 1.6;
  overflow-x: hidden;
  font-weight: 300;
  letter-spacing: 0.01em;
  /* ⚡ Fallback de fuente del sistema mientras Google Fonts carga */
  font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
}

body::before {
  content: '';
  position: fixed;
  inset: 0;
  background:
    radial-gradient(ellipse 80% 50% at 15% 0%, rgba(168, 124, 255, 0.18), transparent 60%),
    radial-gradient(ellipse 60% 40% at 85% 30%, rgba(255, 94, 196, 0.12), transparent 60%),
    radial-gradient(ellipse 70% 60% at 50% 100%, rgba(110, 62, 208, 0.15), transparent 65%);
  pointer-events: none;
  z-index: 0;
  /* ⚡ Mejora performance del compositor */
  will-change: auto;
}

body::after {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='3' /%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.5'/%3E%3C/svg%3E");
  opacity: 0.04;
  pointer-events: none;
  z-index: 1;
  mix-blend-mode: overlay;
}

/* ⚡ Ocultar textura noise en móvil — mejora notable de FPS y batería */
@media (max-width: 768px) {
  body::after { display: none; }
}

/* ⚡ Respetar preferencia de reducir movimiento */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  .ring-light, .marquee, .float, .pulse-glow {
    animation: none !important;
  }
}

main, header, footer { position: relative; z-index: 2; }
img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; transition: var(--transition); }
button { font-family: inherit; cursor: pointer; border: none; background: none; color: inherit; }
::selection { background: var(--pink-neon); color: var(--bg-black); }

h1, h2, h3, h4 {
  font-family: var(--font-display);
  font-weight: 700;
  line-height: 1.05;
  letter-spacing: -0.02em;
}

h1 { font-size: clamp(3rem, 8vw, 6.5rem); font-weight: 800; }
h2 { font-size: clamp(2.2rem, 5vw, 4rem); }
h3 { font-size: clamp(1.4rem, 2.5vw, 2rem); font-weight: 600; }

.script {
  font-family: var(--font-script);
  font-weight: 400;
  font-style: italic;
  letter-spacing: 0.02em;
}

.gradient-text {
  background: linear-gradient(135deg, var(--lila-soft) 0%, var(--pink-neon) 60%, var(--lila) 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.eyebrow {
  font-family: var(--font-body);
  font-size: 0.75rem;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: var(--lila-soft);
  font-weight: 500;
}

.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 clamp(1.5rem, 4vw, 3rem);
}

section { padding: var(--section-pad) 0; position: relative; }

/* === NAV === */
.nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  padding: 1.25rem 0;
  background: rgba(10, 5, 16, 0.6);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border-soft);
  transition: var(--transition);
}
.nav-inner {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 clamp(1.5rem, 4vw, 3rem);
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.logo {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.1rem;
  letter-spacing: 0.18em;
  display: flex;
  flex-direction: column;
  line-height: 0.95;
  cursor: pointer;
}
.logo span:last-child {
  font-size: 0.7rem;
  letter-spacing: 0.4em;
  color: var(--lila-soft);
  font-weight: 500;
}
.nav-links {
  display: flex;
  gap: 2.5rem;
  list-style: none;
  align-items: center;
}
.nav-links a {
  font-size: 0.85rem;
  letter-spacing: 0.05em;
  color: var(--text-secondary);
  position: relative;
  padding: 0.5rem 0;
  cursor: pointer;
}
.nav-links a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 1px;
  background: var(--pink-neon);
  transition: width 0.4s var(--ease-out);
}
.nav-links a:hover,
.nav-links a.active { color: var(--text-primary); }
.nav-links a:hover::after,
.nav-links a.active::after { width: 100%; }
.nav-cta {
  padding: 0.7rem 1.4rem !important;
  border: 1px solid var(--lila);
  border-radius: 100px;
  background: linear-gradient(135deg, rgba(168, 124, 255, 0.15), rgba(255, 94, 196, 0.1));
  color: var(--text-primary) !important;
}
.nav-cta::after { display: none; }
.nav-cta:hover {
  background: linear-gradient(135deg, var(--lila), var(--pink-neon));
  border-color: transparent;
  box-shadow: 0 0 30px rgba(255, 94, 196, 0.4);
}
.menu-toggle {
  display: none;
  width: 28px;
  height: 20px;
  position: relative;
  z-index: 200;
}
.menu-toggle span {
  display: block;
  position: absolute;
  width: 100%;
  height: 1.5px;
  background: var(--text-primary);
  transition: var(--transition);
}
.menu-toggle span:nth-child(1) { top: 2px; }
.menu-toggle span:nth-child(2) { top: 50%; transform: translateY(-50%); }
.menu-toggle span:nth-child(3) { bottom: 2px; }
.menu-toggle.active span:nth-child(1) { top: 50%; transform: translateY(-50%) rotate(45deg); }
.menu-toggle.active span:nth-child(2) { opacity: 0; }
.menu-toggle.active span:nth-child(3) { bottom: auto; top: 50%; transform: translateY(-50%) rotate(-45deg); }

/* === BUTTONS === */
.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem 2rem;
  font-family: var(--font-body);
  font-size: 0.9rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  border-radius: 100px;
  transition: var(--transition);
  cursor: pointer;
  position: relative;
  overflow: hidden;
}
.btn-primary {
  background: linear-gradient(135deg, var(--lila) 0%, var(--pink-neon) 100%);
  color: var(--bg-black);
  font-weight: 600;
  box-shadow: 0 8px 32px rgba(168, 124, 255, 0.3);
}
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 12px 40px rgba(255, 94, 196, 0.5); }
.btn-primary::after { content: '→'; font-size: 1.1rem; transition: transform 0.4s var(--ease-out); }
.btn-primary:hover::after { transform: translateX(4px); }
.btn-ghost {
  border: 1px solid var(--border-soft);
  color: var(--text-primary);
  background: rgba(255, 255, 255, 0.02);
  backdrop-filter: blur(10px);
}
.btn-ghost:hover {
  border-color: var(--pink-neon);
  color: var(--pink-neon);
  background: rgba(255, 94, 196, 0.05);
}

/* === DECORATIVE === */
.spark { position: absolute; pointer-events: none; opacity: 0.7; }
.spark svg { width: 100%; height: 100%; filter: drop-shadow(0 0 8px currentColor); }
@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-15px) rotate(8deg); }
}
.float { animation: float 6s ease-in-out infinite; }

.section-header { text-align: center; max-width: 720px; margin: 0 auto 4rem; }
.section-header .eyebrow { display: inline-block; margin-bottom: 1.25rem; }
.section-header h2 { margin-bottom: 1rem; }
.section-header p { color: var(--text-secondary); font-size: 1.05rem; max-width: 560px; margin: 0 auto; }

.reveal { opacity: 0; transform: translateY(40px); transition: opacity 0.9s var(--ease-out), transform 0.9s var(--ease-out); }
.reveal.visible { opacity: 1; transform: translateY(0); }

/* === HERO === */
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding-top: 8rem;
  padding-bottom: 4rem;
  position: relative;
  overflow: hidden;
}
.hero-grid {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 4rem;
  align-items: center;
  position: relative;
}
.hero-content { position: relative; z-index: 3; }
.hero h1 { margin: 1.5rem 0 2rem; letter-spacing: -0.035em; }
.hero h1 .script {
  display: block;
  font-family: var(--font-script);
  font-weight: 400;
  font-style: italic;
  letter-spacing: 0.01em;
  color: var(--pink-soft);
  font-size: 0.85em;
  margin-top: 0.2em;
}
.hero p.lead { font-size: 1.15rem; color: var(--text-secondary); max-width: 480px; margin-bottom: 2.5rem; line-height: 1.7; }
.hero-cta { display: flex; gap: 1rem; flex-wrap: wrap; }
.hero-visual {
  position: relative;
  aspect-ratio: 4/5;
  border-radius: 24px;
  overflow: hidden;
  background: linear-gradient(135deg, var(--bg-card), var(--bg-deep));
  border: 1px solid var(--border-soft);
}
.hero-visual::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 30% 20%, rgba(255, 94, 196, 0.4), transparent 50%),
    radial-gradient(circle at 70% 80%, rgba(168, 124, 255, 0.5), transparent 50%);
  z-index: 1;
}
.hero-visual-inner { position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; z-index: 2; }
.ring-light {
  width: 70%;
  aspect-ratio: 1;
  border-radius: 50%;
  background: radial-gradient(circle, transparent 55%, rgba(255, 94, 196, 0.3) 56%, rgba(168, 124, 255, 0.4) 62%, transparent 75%);
  position: relative;
  animation: spin 30s linear infinite;
  /* ⚡ GPU acceleration */
  will-change: transform;
  transform: translateZ(0);
}
.ring-light::before {
  content: '';
  position: absolute;
  inset: 8%;
  border-radius: 50%;
  border: 2px solid;
  border-color: rgba(255, 94, 196, 0.6) transparent rgba(168, 124, 255, 0.6) transparent;
}
.ring-light::after { content: ''; position: absolute; inset: 18%; border-radius: 50%; background: radial-gradient(circle, rgba(255, 179, 225, 0.15), transparent 70%); }
@keyframes spin { to { transform: rotate(360deg); } }

.hero-stats {
  margin-top: 4rem;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  padding-top: 3rem;
  border-top: 1px solid var(--border-soft);
}
.stat { display: flex; flex-direction: column; gap: 0.25rem; }
.stat-num {
  font-family: var(--font-display);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  color: var(--pink-neon);
  letter-spacing: -0.02em;
  line-height: 1;
}
.stat-label { font-size: 0.8rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--text-muted); }

/* === MARQUEE === */
.marquee-section {
  padding: 3rem 0;
  border-top: 1px solid var(--border-soft);
  border-bottom: 1px solid var(--border-soft);
  overflow: hidden;
  background: rgba(18, 8, 32, 0.3);
}
.marquee-label { text-align: center; margin-bottom: 1.75rem; color: var(--text-muted); font-size: 0.72rem; letter-spacing: 0.4em; text-transform: uppercase; }
.marquee {
  display: flex;
  gap: 4rem;
  animation: marquee 30s linear infinite;
  white-space: nowrap;
  width: max-content;
  /* ⚡ GPU acceleration */
  will-change: transform;
  transform: translateZ(0);
}
.marquee span { font-family: var(--font-display); font-size: 1.5rem; letter-spacing: 0.3em; color: var(--text-muted); font-weight: 600; opacity: 0.5; transition: var(--transition); }
.marquee span:hover { color: var(--pink-soft); opacity: 1; }
@keyframes marquee { to { transform: translateX(-50%); } }

/* === SERVICE CARDS === */
.services-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem; }
.service-card {
  background: linear-gradient(180deg, var(--bg-card), var(--bg-deep));
  border: 1px solid var(--border-soft);
  border-radius: 20px;
  padding: 2.5rem 2rem;
  transition: var(--transition);
  position: relative;
  overflow: hidden;
}
.service-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--pink-neon), transparent);
  opacity: 0;
  transition: var(--transition);
}
.service-card:hover {
  transform: translateY(-6px);
  border-color: var(--border-glow);
  background: linear-gradient(180deg, var(--bg-card-hover), var(--bg-deep));
}
.service-card:hover::before { opacity: 1; }
.service-icon {
  width: 52px; height: 52px;
  border-radius: 14px;
  background: linear-gradient(135deg, rgba(168, 124, 255, 0.2), rgba(255, 94, 196, 0.15));
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 1.75rem;
  color: var(--pink-soft);
  border: 1px solid var(--border-soft);
}
.service-icon svg { width: 24px; height: 24px; }
.service-card h3 { margin-bottom: 0.75rem; font-size: 1.25rem; }
.service-card p { color: var(--text-secondary); font-size: 0.95rem; line-height: 1.7; }
.service-num {
  position: absolute;
  top: 1.5rem; right: 1.5rem;
  font-family: var(--font-display);
  font-size: 0.85rem;
  color: var(--text-muted);
  letter-spacing: 0.1em;
}

/* === PROCESS === */
.process { background: linear-gradient(180deg, transparent, rgba(18, 8, 32, 0.6), transparent); position: relative; }
.process-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2rem; position: relative; }
.process-step {
  background: rgba(26, 14, 46, 0.5);
  border: 1px solid var(--border-soft);
  border-radius: 20px;
  padding: 2.5rem 2rem;
  backdrop-filter: blur(10px);
  position: relative;
}
.process-step .step-num {
  font-family: var(--font-display);
  font-size: 3.5rem;
  font-weight: 800;
  line-height: 1;
  background: linear-gradient(135deg, var(--lila-soft), var(--pink-neon));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 1rem;
}
.process-step h3 { font-size: 1.4rem; margin-bottom: 0.5rem; }
.process-step .step-sub { color: var(--lila-soft); font-size: 0.85rem; letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 1.5rem; }
.process-step ul { list-style: none; display: flex; flex-direction: column; gap: 0.85rem; }
.process-step li { display: flex; gap: 0.75rem; color: var(--text-secondary); font-size: 0.95rem; line-height: 1.5; }
.process-step li::before { content: '◆'; color: var(--pink-neon); font-size: 0.7rem; margin-top: 0.4rem; flex-shrink: 0; }

/* === CTA BANNER === */
.cta-banner { margin: var(--section-pad) auto; max-width: var(--max-width); }
.cta-banner-inner {
  background: linear-gradient(135deg, var(--lila-deep), var(--pink-deep));
  border-radius: 28px;
  padding: clamp(3rem, 6vw, 5rem);
  text-align: center;
  position: relative;
  overflow: hidden;
}
.cta-banner-inner::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 20% 30%, rgba(255, 255, 255, 0.15), transparent 50%),
    radial-gradient(circle at 80% 70%, rgba(255, 94, 196, 0.3), transparent 50%);
  pointer-events: none;
}
.cta-banner-inner > * { position: relative; }
.cta-banner h2 { color: var(--text-primary); margin-bottom: 1rem; max-width: 720px; margin-left: auto; margin-right: auto; }
.cta-banner p { color: var(--pink-soft); font-size: 1.1rem; margin-bottom: 2.5rem; max-width: 560px; margin-left: auto; margin-right: auto; }
.cta-banner .btn-primary { background: var(--text-primary); color: var(--bg-black); }
.cta-banner .btn-primary:hover { background: var(--bg-black); color: var(--text-primary); }

/* === PAGE HEADER === */
.page-header { padding-top: 11rem; padding-bottom: 5rem; text-align: center; position: relative; }
.page-header h1 { font-size: clamp(3rem, 7vw, 5.5rem); margin-bottom: 1.25rem; }
.page-header p { color: var(--text-secondary); font-size: 1.15rem; max-width: 620px; margin: 0 auto; }

/* === ABOUT === */
.about-intro { display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: center; }
.about-intro-text h2 { margin-bottom: 1.5rem; }
.about-intro-text p { color: var(--text-secondary); font-size: 1.05rem; line-height: 1.85; margin-bottom: 1.25rem; }
.about-visual {
  aspect-ratio: 4/5;
  border-radius: 24px;
  background: linear-gradient(135deg, var(--lila-deep), var(--pink-deep));
  position: relative;
  overflow: hidden;
  border: 1px solid var(--border-soft);
}
.about-visual::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 70% 30%, rgba(255, 179, 225, 0.4), transparent 50%),
    radial-gradient(circle at 30% 80%, rgba(168, 124, 255, 0.6), transparent 60%);
}
.about-visual-quote {
  position: absolute;
  bottom: 2.5rem; left: 2.5rem; right: 2.5rem;
  font-family: var(--font-script);
  font-size: clamp(1.4rem, 2.5vw, 2rem);
  line-height: 1.3;
  color: var(--text-primary);
  z-index: 2;
}
.about-visual-quote::before {
  content: '"';
  font-size: 5rem;
  position: absolute;
  top: -3rem; left: -1rem;
  color: var(--pink-soft);
  opacity: 0.6;
  line-height: 1;
}

.values-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1.5rem; }
.value-card {
  text-align: center;
  padding: 2.5rem 1.5rem;
  border: 1px solid var(--border-soft);
  border-radius: 18px;
  background: rgba(26, 14, 46, 0.4);
  transition: var(--transition);
}
.value-card:hover { background: rgba(34, 16, 54, 0.6); border-color: var(--border-glow); transform: translateY(-4px); }
.value-card .value-icon {
  width: 56px; height: 56px;
  margin: 0 auto 1.5rem;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(255, 94, 196, 0.2), rgba(168, 124, 255, 0.2));
  display: flex; align-items: center; justify-content: center;
  border: 1px solid var(--border-soft);
}
.value-card h3 { font-size: 1.1rem; margin-bottom: 0.75rem; }
.value-card p { color: var(--text-secondary); font-size: 0.9rem; line-height: 1.6; }

.team-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 1.5rem; }
.team-card { text-align: center; }
.team-photo {
  aspect-ratio: 1;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--lila-deep), var(--pink-deep));
  margin-bottom: 1rem;
  position: relative;
  overflow: hidden;
  border: 2px solid var(--border-soft);
  transition: var(--transition);
}
.team-photo::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 50% 30%, rgba(255, 179, 225, 0.4), transparent 60%);
}
.team-photo-initial {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-display);
  font-size: 2.2rem;
  font-weight: 700;
  color: var(--text-primary);
}
.team-card:hover .team-photo { border-color: var(--pink-neon); transform: scale(1.03); }
.team-card h3 { font-size: 0.95rem; margin-bottom: 0.25rem; font-family: var(--font-body); font-weight: 500; letter-spacing: 0; }
.team-card .role { font-size: 0.78rem; color: var(--lila-soft); letter-spacing: 0.1em; text-transform: uppercase; }

/* === SERVICES DETAIL === */
.service-detail {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: center;
  margin-bottom: 6rem;
}
.service-detail:nth-child(even) .service-detail-text { order: 2; }
.service-detail-text .eyebrow { display: block; margin-bottom: 1rem; }
.service-detail-text h2 { margin-bottom: 1.5rem; }
.service-detail-text > p { color: var(--text-secondary); font-size: 1.05rem; line-height: 1.85; margin-bottom: 1.75rem; }
.feature-list { list-style: none; display: flex; flex-direction: column; gap: 0.85rem; margin-bottom: 2rem; }
.feature-list li { display: flex; gap: 0.85rem; color: var(--text-secondary); font-size: 0.98rem; }
.feature-list li::before {
  content: '';
  width: 18px; height: 18px;
  flex-shrink: 0;
  margin-top: 0.2rem;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--lila), var(--pink-neon));
  position: relative;
}
.service-visual {
  aspect-ratio: 1;
  border-radius: 24px;
  background: linear-gradient(135deg, var(--bg-card), var(--bg-deep));
  border: 1px solid var(--border-soft);
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}
.service-visual::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 30% 20%, rgba(255, 94, 196, 0.3), transparent 50%),
    radial-gradient(circle at 70% 80%, rgba(168, 124, 255, 0.4), transparent 60%);
}
.service-visual-icon {
  width: 50%;
  aspect-ratio: 1;
  position: relative;
  z-index: 2;
  color: var(--pink-soft);
  opacity: 0.85;
}
.service-visual-icon svg {
  width: 100%; height: 100%;
  filter: drop-shadow(0 0 30px rgba(255, 94, 196, 0.4));
}

/* === COMING SOON === */
.coming-soon {
  text-align: center;
  padding: 5rem 2rem;
  border: 1px dashed var(--border-soft);
  border-radius: 24px;
  background: rgba(18, 8, 32, 0.4);
  max-width: 720px;
  margin: 0 auto;
  position: relative;
  overflow: hidden;
}
.coming-soon::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at center, rgba(255, 94, 196, 0.1), transparent 70%);
  pointer-events: none;
}
.coming-soon-tag {
  display: inline-block;
  padding: 0.5rem 1.25rem;
  background: linear-gradient(135deg, var(--lila), var(--pink-neon));
  color: var(--bg-black);
  font-size: 0.7rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  font-weight: 600;
  border-radius: 100px;
  margin-bottom: 2rem;
  position: relative;
}
.coming-soon h2 { font-size: clamp(2rem, 4vw, 3rem); margin-bottom: 1.5rem; position: relative; }
.coming-soon p { color: var(--text-secondary); font-size: 1.05rem; max-width: 480px; margin: 0 auto 2rem; line-height: 1.7; position: relative; }

/* === CONTACT === */
.contact-grid { display: grid; grid-template-columns: 1.1fr 0.9fr; gap: 5rem; align-items: start; }
.contact-form {
  background: linear-gradient(180deg, var(--bg-card), var(--bg-deep));
  border: 1px solid var(--border-soft);
  border-radius: 24px;
  padding: clamp(2rem, 4vw, 3.5rem);
}
.form-group { margin-bottom: 1.5rem; }
.form-group label {
  display: block;
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--lila-soft);
  margin-bottom: 0.6rem;
  font-weight: 500;
}
.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  padding: 0.95rem 1.1rem;
  background: rgba(10, 5, 16, 0.5);
  border: 1px solid var(--border-soft);
  border-radius: 12px;
  color: var(--text-primary);
  font-family: var(--font-body);
  font-size: 0.95rem;
  transition: var(--transition);
}
.form-group input::placeholder,
.form-group textarea::placeholder { color: var(--text-muted); }
.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--pink-neon);
  background: rgba(10, 5, 16, 0.8);
  box-shadow: 0 0 0 4px rgba(255, 94, 196, 0.1);
}
.form-group textarea { min-height: 130px; resize: vertical; font-family: var(--font-body); }
.contact-form .btn { width: 100%; justify-content: center; margin-top: 0.5rem; }

.contact-info-card {
  padding: 2rem;
  background: rgba(26, 14, 46, 0.5);
  border: 1px solid var(--border-soft);
  border-radius: 20px;
  margin-bottom: 1.25rem;
  transition: var(--transition);
  display: flex;
  gap: 1.25rem;
  align-items: flex-start;
}
.contact-info-card:hover {
  border-color: var(--border-glow);
  background: rgba(34, 16, 54, 0.6);
  transform: translateX(4px);
}
.contact-info-icon {
  width: 44px; height: 44px;
  border-radius: 12px;
  background: linear-gradient(135deg, rgba(168, 124, 255, 0.2), rgba(255, 94, 196, 0.15));
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
  color: var(--pink-soft);
  border: 1px solid var(--border-soft);
}
.contact-info-icon svg { width: 20px; height: 20px; }
.contact-info-card h4 {
  font-family: var(--font-display);
  font-size: 1rem;
  margin-bottom: 0.35rem;
  letter-spacing: 0;
  text-transform: none;
  color: var(--text-primary);
  font-weight: 600;
}
.contact-info-card p, .contact-info-card a { color: var(--text-secondary); font-size: 0.92rem; line-height: 1.5; }
.contact-info-card a:hover { color: var(--pink-neon); }

.form-success { display: none; text-align: center; padding: 3rem 1rem; }
.form-success.show { display: block; }
.form-success svg { width: 60px; height: 60px; margin: 0 auto 1.5rem; color: var(--pink-neon); }
.form-success h3 { margin-bottom: 0.75rem; font-size: 1.5rem; }
.form-success p { color: var(--text-secondary); }

/* === WHATSAPP FLOAT === */
.whatsapp-float {
  position: fixed;
  bottom: 2rem; right: 2rem;
  width: 56px; height: 56px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--lila), var(--pink-neon));
  display: flex; align-items: center; justify-content: center;
  z-index: 90;
  box-shadow: 0 8px 32px rgba(255, 94, 196, 0.4);
  transition: var(--transition);
  color: var(--bg-black);
}
.whatsapp-float:hover { transform: scale(1.1) rotate(-8deg); box-shadow: 0 12px 40px rgba(255, 94, 196, 0.6); }
.whatsapp-float svg { width: 26px; height: 26px; }

/* === FOOTER === */
.footer {
  border-top: 1px solid var(--border-soft);
  padding: 5rem 0 2.5rem;
  background: linear-gradient(180deg, transparent, rgba(18, 8, 32, 0.5));
  position: relative;
  z-index: 2;
}
.footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 3rem; margin-bottom: 3.5rem; }
.footer-brand .logo { margin-bottom: 1.25rem; font-size: 1.3rem; }
.footer-brand p { color: var(--text-secondary); font-size: 0.95rem; max-width: 320px; line-height: 1.7; }
.footer h4 {
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--lila-soft);
  margin-bottom: 1.25rem;
}
.footer ul { list-style: none; display: flex; flex-direction: column; gap: 0.7rem; }
.footer a { color: var(--text-secondary); font-size: 0.92rem; cursor: pointer; }
.footer a:hover { color: var(--pink-neon); }
.footer-bottom {
  border-top: 1px solid var(--border-soft);
  padding-top: 1.75rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.82rem;
  color: var(--text-muted);
  flex-wrap: wrap;
  gap: 1rem;
}

/* === PAGE STATES === */
.page { display: none; }
.page.active { display: block; }

/* === PREVIEW BANNER === */
.preview-banner {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 200;
  background: linear-gradient(90deg, var(--lila-deep), var(--pink-deep));
  color: var(--text-primary);
  text-align: center;
  padding: 0.5rem 1rem;
  font-size: 0.75rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  font-weight: 500;
}
.preview-banner + .nav { top: 32px; }
body { padding-top: 32px; }

/* === RESPONSIVE === */
@media (max-width: 968px) {
  .nav-links {
    position: fixed;
    top: 0; right: -100%;
    width: 80%; max-width: 360px;
    height: 100vh;
    background: var(--bg-deep);
    border-left: 1px solid var(--border-soft);
    flex-direction: column;
    justify-content: center;
    padding: 3rem 2rem;
    gap: 2rem;
    transition: right 0.5s var(--ease-out);
  }
  .nav-links.active { right: 0; }
  .nav-links a { font-size: 1.1rem; }
  .menu-toggle { display: block; }
  .hero-grid, .about-intro, .service-detail, .contact-grid {
    grid-template-columns: 1fr !important;
    gap: 3rem !important;
  }
  .service-detail:nth-child(even) .service-detail-text { order: 0; }
  .services-grid, .process-grid, .values-grid { grid-template-columns: repeat(2, 1fr); }
  .team-grid { grid-template-columns: repeat(3, 1fr); }
  .footer-grid { grid-template-columns: 1fr 1fr; gap: 2.5rem; }
  .hero-stats { grid-template-columns: 1fr; gap: 1.5rem; }

  /* ⚡ Fix: limitar altura de bloques visuales decorativos en móvil */
  .about-visual,
  .hero-visual {
    aspect-ratio: auto !important;
    height: 260px !important;
    max-height: 260px !important;
    min-height: auto !important;
  }
  .service-visual {
    aspect-ratio: auto !important;
    height: 220px !important;
    max-height: 220px !important;
    min-height: auto !important;
  }
  .about-visual-quote {
    font-size: 1.05rem !important;
    bottom: 1.25rem;
    left: 1.5rem;
    right: 1.5rem;
    line-height: 1.3;
  }
  .about-visual-quote::before {
    font-size: 3rem;
    top: -1.5rem;
    left: -0.5rem;
  }
}

/* ⚡ En pantallas muy pequeñas, aún más compactos */
@media (max-width: 560px) {
  .about-visual,
  .hero-visual {
    height: 220px !important;
    max-height: 220px !important;
  }
  .service-visual {
    height: 180px !important;
    max-height: 180px !important;
  }
  .about-visual-quote {
    font-size: 0.95rem !important;
  }
  .about-visual-quote::before {
    font-size: 2.5rem;
  }
}

@media (max-width: 560px) {
  .services-grid, .process-grid, .values-grid { grid-template-columns: 1fr; }
  .team-grid { grid-template-columns: repeat(2, 1fr); }
  .footer-grid { grid-template-columns: 1fr; }
  .hero-cta { flex-direction: column; width: 100%; }
  .hero-cta .btn { width: 100%; justify-content: center; }
  .footer-bottom { justify-content: center; text-align: center; }
  .whatsapp-float { bottom: 1.25rem; right: 1.25rem; }
}
</style>
</head>
<body>

<!-- Preview banner -->
<div class="preview-banner">
  ✦ Preview · Versión de previsualización local · Aura Studio
</div>

<!-- NAV -->
<nav class="nav">
  <div class="nav-inner">
    <a class="logo" data-page="inicio">
      <span>AURA</span>
      <span>STUDIO</span>
    </a>
    <ul class="nav-links">
      <li><a data-page="nosotros" class="active">Nosotros</a></li>
      <li><a data-page="inicio">Inicio</a></li>
      <li><a data-page="servicios">Servicios</a></li>
      <li><a data-page="contacto">Contacto</a></li>
      <li><a data-page="contacto" class="nav-cta">Agenda asesoría</a></li>
    </ul>
    <button class="menu-toggle" aria-label="Menú">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>

<main>

<!-- ============ INICIO ============ -->
<div class="page" id="page-inicio">

<section class="hero">
  <div class="container">
    <div class="hero-grid">
      <div class="hero-content">
        <span class="eyebrow reveal">✦ Estudio de contenido premium</span>
        <h1 class="reveal">
          Esencia hecha
          <span class="script gradient-text">contenido.</span>
        </h1>
        <p class="lead reveal">
          Creamos experiencias visuales que convierten marcas en recuerdos inolvidables.
          Estrategia, estética y narrativa con propósito.
        </p>
        <div class="hero-cta reveal">
          <a data-page="contacto" class="btn btn-primary">Agenda una asesoría</a>
          <a data-page="servicios" class="btn btn-ghost">Ver servicios</a>
        </div>
      </div>
      <div class="hero-visual reveal">
        <div class="hero-visual-inner">
          <div class="ring-light"></div>
        </div>
        <div class="spark float" style="top: 12%; right: 10%; width: 32px; height: 32px; color: var(--pink-soft);">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 0L13.5 10.5L24 12L13.5 13.5L12 24L10.5 13.5L0 12L10.5 10.5L12 0Z"/></svg>
        </div>
        <div class="spark float" style="bottom: 18%; left: 8%; width: 22px; height: 22px; color: var(--lila-soft); animation-delay: 1.5s;">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 0L13.5 10.5L24 12L13.5 13.5L12 24L10.5 13.5L0 12L10.5 10.5L12 0Z"/></svg>
        </div>
      </div>
    </div>

    <div class="hero-stats reveal">
      <div class="stat"><span class="stat-num">+146%</span><span class="stat-label">Interacción</span></div>
      <div class="stat"><span class="stat-num">+210%</span><span class="stat-label">Alcance</span></div>
      <div class="stat"><span class="stat-num">+185%</span><span class="stat-label">Conversiones</span></div>
    </div>
  </div>
</section>

<section class="marquee-section">
  <p class="marquee-label">Marcas que confiarán en nosotros</p>
  <div class="marquee">
    <span>BLUSH.</span><span>MUNA</span><span>NÓMADE</span><span>VELA</span><span>LUNAR</span>
    <span>BLUSH.</span><span>MUNA</span><span>NÓMADE</span><span>VELA</span><span>LUNAR</span>
  </div>
</section>

<section>
  <div class="container">
    <div class="section-header">
      <span class="eyebrow reveal">✦ Servicios</span>
      <h2 class="reveal">Servicios que <span class="script gradient-text">elevan</span> tu marca</h2>
      <p class="reveal">Combinamos estrategia, narrativa y producción visual para crear experiencias que se sienten y se recuerdan.</p>
    </div>

    <div class="services-grid">
      <div class="service-card reveal">
        <span class="service-num">01</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 9h18M8 13l3 3 5-5"/></svg></div>
        <h3>Producción de contenido</h3>
        <p>Fotografía, video y formatos editoriales que cuentan tu marca con intención.</p>
      </div>
      <div class="service-card reveal">
        <span class="service-num">02</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M3 17l6-6 4 4 8-8"/><path d="M17 7h4v4"/></svg></div>
        <h3>Estrategia digital</h3>
        <p>Planificación de contenido, calendarios y narrativa con foco en conversión.</p>
      </div>
      <div class="service-card reveal">
        <span class="service-num">03</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="12" cy="12" r="9"/><path d="M12 3v18M3 12h18"/></svg></div>
        <h3>Dirección creativa</h3>
        <p>Concepto, guion visual y dirección de arte para campañas memorables.</p>
      </div>
      <div class="service-card reveal">
        <span class="service-num">04</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 2L15 8.5L22 9.5L17 14.5L18.5 22L12 18L5.5 22L7 14.5L2 9.5L9 8.5L12 2Z"/></svg></div>
        <h3>Branding visual</h3>
        <p>Identidad gráfica, paletas, tipografías y sistemas que hacen tu marca reconocible.</p>
      </div>
      <div class="service-card reveal">
        <span class="service-num">05</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="6" y="3" width="12" height="18" rx="2"/><path d="M9 7l4 3-4 3V7z" fill="currentColor"/></svg></div>
        <h3>Reels y TikTok</h3>
        <p>Contenido vertical pensado para captar atención y crecer en redes verticales.</p>
      </div>
      <div class="service-card reveal">
        <span class="service-num">06</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="4"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="0.8" fill="currentColor"/></svg></div>
        <h3>Gestión visual para redes</h3>
        <p>Curaduría, programación y crecimiento de tus perfiles con estética cohesiva.</p>
      </div>
    </div>
  </div>
</section>

<section class="process">
  <div class="container">
    <div class="section-header">
      <span class="eyebrow reveal">✦ Nuestro proceso</span>
      <h2 class="reveal">Mapa de ruta de <span class="script gradient-text">construcción</span></h2>
      <p class="reveal">Estrategia, diseño y optimización para crear experiencias digitales que convierten.</p>
    </div>
    <div class="process-grid">
      <div class="process-step reveal">
        <div class="step-num">01</div>
        <h3>Cimientos</h3>
        <p class="step-sub">La estrategia que lo sostiene</p>
        <ul>
          <li>Briefing estratégico y definición de audiencia</li>
          <li>Posicionamiento y diferenciador</li>
          <li>Arquitectura tecnológica de tu presencia</li>
        </ul>
      </div>
      <div class="process-step reveal">
        <div class="step-num">02</div>
        <h3>Construcción</h3>
        <p class="step-sub">Diseño y experiencia que convierten</p>
        <ul>
          <li>Arquitectura UX y diseño UI premium</li>
          <li>Creación de contenido y storytelling</li>
          <li>Integración de IA y automatización</li>
        </ul>
      </div>
      <div class="process-step reveal">
        <div class="step-num">03</div>
        <h3>Crecimiento</h3>
        <p class="step-sub">Optimización y resultados que escalan</p>
        <ul>
          <li>Testing técnico y lanzamiento estratégico</li>
          <li>Medición SEO y análisis de comportamiento</li>
          <li>Optimización continua de resultados</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<div class="container">
  <div class="cta-banner">
    <div class="cta-banner-inner reveal">
      <h2>Convertimos tu marca en una experiencia visual que se siente y se recuerda.</h2>
      <p>Agenda una asesoría gratuita y descubre cómo elevar tu presencia digital.</p>
      <a data-page="contacto" class="btn btn-primary">Hablemos de tu marca</a>
    </div>
  </div>
</div>

</div>

<!-- ============ NOSOTROS ============ -->
<div class="page active" id="page-nosotros">

<section class="page-header">
  <div class="container">
    <span class="eyebrow reveal">✦ Sobre nosotros</span>
    <h1 class="reveal">Somos estrategia, creatividad y <span class="script gradient-text">estética con propósito.</span></h1>
    <p class="reveal">Transformamos ideas en contenido que conecta y posiciona marcas de moda y belleza.</p>
  </div>
</section>

<section>
  <div class="container">
    <div class="about-intro">
      <div class="about-intro-text reveal">
        <span class="eyebrow" style="display: block; margin-bottom: 1rem;">✦ Nuestra esencia</span>
        <h2>Marcas que <span class="script gradient-text">se sienten</span> reales.</h2>
        <p>Aura Studio no crea contenido genérico. Combinamos estrategia, narrativa, producción visual y estética premium para construir experiencias que hacen que las marcas se sientan vivas.</p>
        <p>Trabajamos con marcas emergentes de moda y belleza, emprendimientos digitales y negocios visual-first que buscan elevar su presencia en Instagram, TikTok y plataformas digitales.</p>
        <p>Cada proyecto es una conversación entre identidad y emoción. Diseñamos para que el cliente no solo te vea: te recuerde.</p>
      </div>
      <div class="about-visual reveal">
        <p class="about-visual-quote">Convertimos tu marca en una experiencia visual que se siente y se recuerda.</p>
        <div class="spark float" style="top: 10%; left: 12%; width: 28px; height: 28px; color: var(--pink-soft);">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 0L13.5 10.5L24 12L13.5 13.5L12 24L10.5 13.5L0 12L10.5 10.5L12 0Z"/></svg>
        </div>
        <div class="spark float" style="top: 30%; right: 8%; width: 18px; height: 18px; color: var(--lila-soft); animation-delay: 2s;">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 0L13.5 10.5L24 12L13.5 13.5L12 24L10.5 13.5L0 12L10.5 10.5L12 0Z"/></svg>
        </div>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="container">
    <div class="section-header">
      <span class="eyebrow reveal">✦ Lo que nos define</span>
      <h2 class="reveal">Nuestros <span class="script gradient-text">valores</span></h2>
      <p class="reveal">Cuatro pilares que guían cada decisión creativa y estratégica que tomamos.</p>
    </div>
    <div class="values-grid">
      <div class="value-card reveal">
        <div class="value-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" style="color: var(--pink-soft);"><circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="6"/><circle cx="12" cy="12" r="2" fill="currentColor"/></svg></div>
        <h3>Estrategia</h3>
        <p>Cada visual responde a un objetivo. Diseñamos con propósito, no con tendencia.</p>
      </div>
      <div class="value-card reveal">
        <div class="value-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" style="color: var(--pink-soft);"><path d="M12 2l3 7h7l-5.5 4.5L18 21l-6-4-6 4 1.5-7.5L2 9h7l3-7z"/></svg></div>
        <h3>Estética</h3>
        <p>Lo bello también convierte. Cuidamos cada detalle visual hasta el último pixel.</p>
      </div>
      <div class="value-card reveal">
        <div class="value-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" style="color: var(--pink-soft);"><path d="M20 12c0 4.4-3.6 8-8 8s-8-3.6-8-8 3.6-8 8-8c2 0 3.8.7 5.2 1.9"/><path d="M17 4l3 3-3 3"/></svg></div>
        <h3>Narrativa</h3>
        <p>Las marcas que perduran son las que cuentan historias. Construimos las tuyas.</p>
      </div>
      <div class="value-card reveal">
        <div class="value-icon"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" style="color: var(--pink-soft);"><path d="M3 17l6-6 4 4 8-8"/><path d="M17 7h4v4"/></svg></div>
        <h3>Resultados</h3>
        <p>Medimos lo que importa: alcance, interacción y conversión real.</p>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="container">
    <div class="section-header">
      <span class="eyebrow reveal">✦ El equipo</span>
      <h2 class="reveal">Las mentes detrás de <span class="script gradient-text">Aura</span></h2>
      <p class="reveal">Un equipo multidisciplinario unido por la pasión por crear marcas memorables.</p>
    </div>
    <div class="team-grid">
      <div class="team-card reveal"><div class="team-photo"><span class="team-photo-initial">AT</span></div><h3>Andrea Catalina Trujillo</h3><span class="role">Fundadora</span></div>
      <div class="team-card reveal"><div class="team-photo"><span class="team-photo-initial">GB</span></div><h3>Gabriela Brand</h3><span class="role">Dirección Creativa</span></div>
      <div class="team-card reveal"><div class="team-photo"><span class="team-photo-initial">NF</span></div><h3>Natalia Fernández</h3><span class="role">Estrategia</span></div>
      <div class="team-card reveal"><div class="team-photo"><span class="team-photo-initial">AR</span></div><h3>Andrea Riaño Pachón</h3><span class="role">Producción Visual</span></div>
      <div class="team-card reveal"><div class="team-photo"><span class="team-photo-initial">MH</span></div><h3>María José Hernández</h3><span class="role">Contenido</span></div>
    </div>
  </div>
</section>

<section>
  <div class="container">
    <div class="section-header">
      <span class="eyebrow reveal">✦ Casos de éxito</span>
      <h2 class="reveal">Próximos <span class="script gradient-text">proyectos</span></h2>
    </div>
    <div class="coming-soon reveal">
      <span class="coming-soon-tag">Próximamente</span>
      <h2>Casos de éxito en camino.</h2>
      <p>Estamos preparando una galería de proyectos que muestra cómo elevamos marcas reales. Mientras tanto, hablemos del tuyo.</p>
      <a data-page="contacto" class="btn btn-primary">Sé el primero</a>
    </div>
  </div>
</section>

<div class="container">
  <div class="cta-banner">
    <div class="cta-banner-inner reveal">
      <h2>¿Listo para que tu marca se sienta inolvidable?</h2>
      <p>Conversemos sobre tu proyecto. Una asesoría inicial gratuita basta para empezar.</p>
      <a data-page="contacto" class="btn btn-primary">Agenda tu asesoría</a>
    </div>
  </div>
</div>

</div>

<!-- ============ SERVICIOS ============ -->
<div class="page" id="page-servicios">

<section class="page-header">
  <div class="container">
    <span class="eyebrow reveal">✦ Servicios</span>
    <h1 class="reveal">Servicios que <span class="script gradient-text">transforman</span> tu marca</h1>
    <p class="reveal">Seis disciplinas combinadas con propósito para llevar tu presencia digital al siguiente nivel.</p>
  </div>
</section>

<section style="padding-top: 0;">
  <div class="container">
    <div class="services-grid">
      <a href="#produccion" class="service-card reveal" style="text-decoration: none;">
        <span class="service-num">01</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 9h18M8 13l3 3 5-5"/></svg></div>
        <h3>Producción de contenido</h3>
        <p>Fotografía, video y formatos editoriales.</p>
      </a>
      <a href="#estrategia" class="service-card reveal" style="text-decoration: none;">
        <span class="service-num">02</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M3 17l6-6 4 4 8-8"/><path d="M17 7h4v4"/></svg></div>
        <h3>Estrategia digital</h3>
        <p>Planificación, calendarios y narrativa.</p>
      </a>
      <a href="#direccion" class="service-card reveal" style="text-decoration: none;">
        <span class="service-num">03</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="12" cy="12" r="9"/><path d="M12 3v18M3 12h18"/></svg></div>
        <h3>Dirección creativa</h3>
        <p>Concepto y guion visual con propósito.</p>
      </a>
      <a href="#branding" class="service-card reveal" style="text-decoration: none;">
        <span class="service-num">04</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 2L15 8.5L22 9.5L17 14.5L18.5 22L12 18L5.5 22L7 14.5L2 9.5L9 8.5L12 2Z"/></svg></div>
        <h3>Branding visual</h3>
        <p>Identidad gráfica y sistemas de marca.</p>
      </a>
      <a href="#reels" class="service-card reveal" style="text-decoration: none;">
        <span class="service-num">05</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="6" y="3" width="12" height="18" rx="2"/><path d="M9 7l4 3-4 3V7z" fill="currentColor"/></svg></div>
        <h3>Reels y TikTok</h3>
        <p>Contenido vertical para crecer en redes.</p>
      </a>
      <a href="#gestion" class="service-card reveal" style="text-decoration: none;">
        <span class="service-num">06</span>
        <div class="service-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="4"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="0.8" fill="currentColor"/></svg></div>
        <h3>Gestión visual para redes</h3>
        <p>Curaduría y crecimiento de perfiles.</p>
      </a>
    </div>
  </div>
</section>

<section id="produccion">
  <div class="container">
    <div class="service-detail">
      <div class="service-detail-text reveal">
        <span class="eyebrow">✦ 01 — Producción</span>
        <h2>Producción de <span class="script gradient-text">contenido</span></h2>
        <p>Capturamos la esencia de tu marca a través de fotografía, video y formatos editoriales pensados para cada canal. Cada toma tiene intención narrativa.</p>
        <ul class="feature-list">
          <li>Fotografía de producto, lifestyle y editorial</li>
          <li>Video corporativo, behind the scenes y branded content</li>
          <li>Dirección de talento y modelos en set</li>
          <li>Edición premium con look cohesivo de marca</li>
        </ul>
        <a data-page="contacto" class="btn btn-ghost">Cotizar producción</a>
      </div>
      <div class="service-visual reveal">
        <div class="service-visual-icon">
          <svg viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="15" y="25" width="70" height="55" rx="6"/>
            <circle cx="50" cy="52" r="14"/>
            <circle cx="50" cy="52" r="7" fill="currentColor"/>
            <rect x="35" y="18" width="30" height="10" rx="2"/>
            <circle cx="72" cy="36" r="2" fill="currentColor"/>
          </svg>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="estrategia" style="background: rgba(18, 8, 32, 0.3);">
  <div class="container">
    <div class="service-detail">
      <div class="service-detail-text reveal">
        <span class="eyebrow">✦ 02 — Estrategia</span>
        <h2>Estrategia <span class="script gradient-text">digital</span></h2>
        <p>Planificamos tu presencia digital con objetivos claros: alcance, conversión y posicionamiento. Sin improvisaciones, todo medible.</p>
        <ul class="feature-list">
          <li>Auditoría digital y benchmark competitivo</li>
          <li>Calendario editorial mensual con narrativa</li>
          <li>Definición de KPIs y objetivos por canal</li>
          <li>Plan de crecimiento orgánico y de pauta</li>
        </ul>
        <a data-page="contacto" class="btn btn-ghost">Diseñar estrategia</a>
      </div>
      <div class="service-visual reveal">
        <div class="service-visual-icon">
          <svg viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M15 75 L35 55 L50 65 L75 35 L85 45"/>
            <circle cx="35" cy="55" r="4" fill="currentColor"/>
            <circle cx="50" cy="65" r="4" fill="currentColor"/>
            <circle cx="75" cy="35" r="4" fill="currentColor"/>
            <path d="M75 25 L85 25 L85 35"/>
            <line x1="15" y1="85" x2="85" y2="85"/>
            <line x1="15" y1="85" x2="15" y2="20"/>
          </svg>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="direccion">
  <div class="container">
    <div class="service-detail">
      <div class="service-detail-text reveal">
        <span class="eyebrow">✦ 03 — Dirección</span>
        <h2>Dirección <span class="script gradient-text">creativa</span></h2>
        <p>Concepto, mood, paleta, props y guion visual. Antes de producir, diseñamos cómo tu marca va a sentirse en cada pieza.</p>
        <ul class="feature-list">
          <li>Concepto creativo y mood boards</li>
          <li>Guion visual y storyboards para campañas</li>
          <li>Dirección de arte en sesiones y rodajes</li>
          <li>Coherencia visual de marca a través de canales</li>
        </ul>
        <a data-page="contacto" class="btn btn-ghost">Iniciar dirección</a>
      </div>
      <div class="service-visual reveal">
        <div class="service-visual-icon">
          <svg viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="50" cy="50" r="35"/>
            <circle cx="50" cy="50" r="22"/>
            <circle cx="50" cy="50" r="10" fill="currentColor"/>
            <line x1="50" y1="10" x2="50" y2="90"/>
            <line x1="10" y1="50" x2="90" y2="50"/>
          </svg>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="branding" style="background: rgba(18, 8, 32, 0.3);">
  <div class="container">
    <div class="service-detail">
      <div class="service-detail-text reveal">
        <span class="eyebrow">✦ 04 — Branding</span>
        <h2>Branding <span class="script gradient-text">visual</span></h2>
        <p>Construimos sistemas de marca completos: logo, paleta, tipografías, iconografía y plantillas. Identidad reconocible desde el primer scroll.</p>
        <ul class="feature-list">
          <li>Diseño de logo y sistema de identidad</li>
          <li>Manual de marca y guías de uso</li>
          <li>Paleta cromática, tipografías y elementos gráficos</li>
          <li>Plantillas para redes, presentaciones y empaques</li>
        </ul>
        <a data-page="contacto" class="btn btn-ghost">Crear identidad</a>
      </div>
      <div class="service-visual reveal">
        <div class="service-visual-icon">
          <svg viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M50 15 L60 40 L88 42 L65 60 L72 87 L50 73 L28 87 L35 60 L12 42 L40 40 Z"/>
            <circle cx="50" cy="50" r="6" fill="currentColor"/>
          </svg>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="reels">
  <div class="container">
    <div class="service-detail">
      <div class="service-detail-text reveal">
        <span class="eyebrow">✦ 05 — Reels y TikTok</span>
        <h2>Reels y <span class="script gradient-text">TikTok</span></h2>
        <p>Contenido vertical pensado para captar atención en los primeros 3 segundos y convertir scrolls en seguidores y clientes.</p>
        <ul class="feature-list">
          <li>Guion, grabación y edición de reels</li>
          <li>Tendencias de audio y formato adaptadas a tu marca</li>
          <li>Hooks, transiciones y CTAs efectivos</li>
          <li>Producción en serie para mantener consistencia</li>
        </ul>
        <a data-page="contacto" class="btn btn-ghost">Producir reels</a>
      </div>
      <div class="service-visual reveal">
        <div class="service-visual-icon">
          <svg viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="30" y="10" width="40" height="80" rx="6"/>
            <path d="M42 35 L42 65 L65 50 Z" fill="currentColor"/>
            <circle cx="50" cy="83" r="2" fill="currentColor"/>
          </svg>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="gestion" style="background: rgba(18, 8, 32, 0.3);">
  <div class="container">
    <div class="service-detail">
      <div class="service-detail-text reveal">
        <span class="eyebrow">✦ 06 — Gestión visual</span>
        <h2>Gestión visual para <span class="script gradient-text">redes</span></h2>
        <p>Curaduría diaria, programación y comunidad. Tu marca con presencia constante y estética cohesiva, sin que tengas que pensarlo.</p>
        <ul class="feature-list">
          <li>Curaduría visual del feed y stories</li>
          <li>Programación automatizada de publicaciones</li>
          <li>Gestión de comunidad y respuesta a DMs</li>
          <li>Reportes mensuales de crecimiento y métricas</li>
        </ul>
        <a data-page="contacto" class="btn btn-ghost">Delegar gestión</a>
      </div>
      <div class="service-visual reveal">
        <div class="service-visual-icon">
          <svg viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="15" y="15" width="70" height="70" rx="14"/>
            <circle cx="50" cy="50" r="16"/>
            <circle cx="72" cy="28" r="3" fill="currentColor"/>
          </svg>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="container">
  <div class="cta-banner">
    <div class="cta-banner-inner reveal">
      <h2>¿No sabes por dónde empezar?</h2>
      <p>Agenda una asesoría gratuita y diseñamos juntos el plan ideal para tu marca.</p>
      <a data-page="contacto" class="btn btn-primary">Agenda tu asesoría</a>
    </div>
  </div>
</div>

</div>

<!-- ============ CONTACTO ============ -->
<div class="page" id="page-contacto">

<section class="page-header">
  <div class="container">
    <span class="eyebrow reveal">✦ Hablemos</span>
    <h1 class="reveal">Hablemos de <span class="script gradient-text">tu marca</span></h1>
    <p class="reveal">Cuéntanos tu proyecto y construyamos algo inolvidable juntos. Te respondemos en menos de 24 horas.</p>
  </div>
</section>

<section style="padding-top: 0;" id="formulario">
  <div class="container">
    <div class="contact-grid">
      <div class="contact-form reveal">
        <form id="contactForm">
          <div class="form-group">
            <label for="nombre">Nombre completo</label>
            <input type="text" id="nombre" name="nombre" placeholder="Tu nombre" required>
          </div>
          <div class="form-group">
            <label for="email">Correo electrónico</label>
            <input type="email" id="email" name="email" placeholder="tu@correo.com" required>
          </div>
          <div class="form-group">
            <label for="marca">Nombre de tu marca</label>
            <input type="text" id="marca" name="marca" placeholder="Tu marca o proyecto">
          </div>
          <div class="form-group">
            <label for="servicio">¿Qué te interesa?</label>
            <select id="servicio" name="servicio" required>
              <option value="">Selecciona un servicio</option>
              <option value="produccion">Producción de contenido</option>
              <option value="estrategia">Estrategia digital</option>
              <option value="direccion">Dirección creativa</option>
              <option value="branding">Branding visual</option>
              <option value="reels">Reels y TikTok</option>
              <option value="gestion">Gestión visual para redes</option>
              <option value="varios">Varios / Asesoría completa</option>
            </select>
          </div>
          <div class="form-group">
            <label for="mensaje">Cuéntanos sobre tu proyecto</label>
            <textarea id="mensaje" name="mensaje" placeholder="¿Qué buscas lograr? ¿Qué te falta hoy? Cuéntanos todo lo que quieras." required></textarea>
          </div>
          <button type="submit" class="btn btn-primary">Enviar mensaje</button>
        </form>
        <div id="formSuccess" class="form-success">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <circle cx="12" cy="12" r="10"/>
            <path d="M8 12l3 3 5-6"/>
          </svg>
          <h3>¡Casi listo!</h3>
          <p>Abrimos tu correo con el mensaje pre-rellenado. Solo dale enviar y nos pondremos en contacto en menos de 24 horas.</p>
        </div>
      </div>

      <div>
        <a href="https://wa.me/573057721115?text=Hola%20Aura%20Studio%2C%20me%20interesa%20conocer%20m%C3%A1s%20sobre%20sus%20servicios." target="_blank" rel="noopener" class="contact-info-card reveal" style="text-decoration: none;">
          <div class="contact-info-icon">
            <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.5 3.5A11.8 11.8 0 0012 0C5.4 0 0 5.4 0 12c0 2.1.6 4.2 1.6 6L0 24l6.2-1.6a12 12 0 005.8 1.5h.1c6.6 0 12-5.4 12-12 0-3.2-1.2-6.2-3.6-8.4z"/></svg>
          </div>
          <div>
            <h4>WhatsApp</h4>
            <p>Respuesta inmediata en horario laboral.</p>
            <span style="color: var(--pink-soft); font-size: 0.92rem;">+57 305 772 1115</span>
          </div>
        </a>

        <a href="mailto:aurastudiocontent4@gmail.com" class="contact-info-card reveal" style="text-decoration: none;">
          <div class="contact-info-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M2 7l10 7 10-7"/></svg>
          </div>
          <div>
            <h4>Correo electrónico</h4>
            <p>Para propuestas y briefings detallados.</p>
            <span style="color: var(--pink-soft); font-size: 0.92rem;">aurastudiocontent4@gmail.com</span>
          </div>
        </a>

        <a href="https://instagram.com/auracontentstudio4" target="_blank" rel="noopener" class="contact-info-card reveal" style="text-decoration: none;">
          <div class="contact-info-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor"/></svg>
          </div>
          <div>
            <h4>Instagram</h4>
            <p>Mira nuestro trabajo y conversemos por DM.</p>
            <span style="color: var(--pink-soft); font-size: 0.92rem;">@auracontentstudio4</span>
          </div>
        </a>

        <div class="contact-info-card reveal">
          <div class="contact-info-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 22s-8-7.5-8-13a8 8 0 0116 0c0 5.5-8 13-8 13z"/><circle cx="12" cy="9" r="3"/></svg>
          </div>
          <div>
            <h4>Ubicación</h4>
            <p>Bogotá, Colombia</p>
            <span style="color: var(--text-secondary); font-size: 0.92rem;">Trabajamos también de forma remota.</span>
          </div>
        </div>

        <div class="contact-info-card reveal">
          <div class="contact-info-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
          </div>
          <div>
            <h4>Horario</h4>
            <p>Lunes a viernes</p>
            <span style="color: var(--text-secondary); font-size: 0.92rem;">9:00 AM – 6:00 PM (COT)</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="container">
  <div class="cta-banner">
    <div class="cta-banner-inner reveal">
      <h2>Aura Studio · Esencia hecha contenido.</h2>
      <p>Convertimos tu marca en una experiencia visual que se siente y se recuerda.</p>
      <a data-page="servicios" class="btn btn-primary">Explorar servicios</a>
    </div>
  </div>
</div>

</div>

</main>

<!-- FOOTER -->
<footer class="footer">
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <div class="logo"><span>AURA</span><span>STUDIO</span></div>
        <p>Estrategia, narrativa y estética premium para marcas de moda y belleza que quieren sentirse reales.</p>
      </div>
      <div>
        <h4>Navegación</h4>
        <ul>
          <li><a data-page="nosotros">Nosotros</a></li>
          <li><a data-page="inicio">Inicio</a></li>
          <li><a data-page="servicios">Servicios</a></li>
          <li><a data-page="contacto">Contacto</a></li>
        </ul>
      </div>
      <div>
        <h4>Servicios</h4>
        <ul>
          <li><a data-page="servicios">Producción de contenido</a></li>
          <li><a data-page="servicios">Estrategia digital</a></li>
          <li><a data-page="servicios">Dirección creativa</a></li>
          <li><a data-page="servicios">Branding visual</a></li>
        </ul>
      </div>
      <div>
        <h4>Contacto</h4>
        <ul>
          <li><a href="https://wa.me/573057721115" target="_blank" rel="noopener">WhatsApp</a></li>
          <li><a href="https://instagram.com/auracontentstudio4" target="_blank" rel="noopener">Instagram</a></li>
          <li><a href="mailto:aurastudiocontent4@gmail.com">Correo</a></li>
          <li>Bogotá, Colombia</li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 Aura Studio. Todos los derechos reservados.</span>
      <span>Diseño con propósito ✦</span>
    </div>
  </div>
</footer>

<a href="https://wa.me/573057721115?text=Hola%20Aura%20Studio%2C%20me%20interesa%20conocer%20m%C3%A1s%20sobre%20sus%20servicios." target="_blank" rel="noopener" class="whatsapp-float" aria-label="WhatsApp">
  <svg viewBox="0 0 24 24" fill="currentColor">
    <path d="M20.5 3.5A11.8 11.8 0 0012 0C5.4 0 0 5.4 0 12c0 2.1.6 4.2 1.6 6L0 24l6.2-1.6a12 12 0 005.8 1.5h.1c6.6 0 12-5.4 12-12 0-3.2-1.2-6.2-3.6-8.4zM12 21.8c-1.8 0-3.6-.5-5.2-1.4l-.4-.2-3.7 1 1-3.6-.2-.4A9.7 9.7 0 012.2 12c0-5.4 4.4-9.8 9.8-9.8 2.6 0 5.1 1 7 2.9a9.8 9.8 0 012.9 7c0 5.4-4.4 9.7-9.9 9.7zm5.4-7.3l-2-.6c-.3-.1-.5 0-.7.3l-.7.9c-.2.3-.4.3-.7.2-.4-.2-1.6-.6-3-1.9-1.1-1-1.8-2.2-2-2.6-.2-.4 0-.5.2-.7l.5-.6.3-.5c.1-.2 0-.4-.1-.5L8.5 6.4c-.2-.5-.4-.5-.6-.5h-.5c-.2 0-.5.1-.8.4-.3.3-1 1-1 2.5s1.1 2.9 1.2 3.1c.1.2 2.1 3.3 5.2 4.6.7.3 1.3.5 1.7.6.7.2 1.4.2 1.9.1.6-.1 1.7-.7 1.9-1.4.3-.7.3-1.2.2-1.4 0-.1-.2-.2-.5-.3z"/>
  </svg>
</a>

<script>
// === Single-page navigation ===
function showPage(pageName) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  const target = document.getElementById('page-' + pageName);
  if (target) target.classList.add('active');

  document.querySelectorAll('.nav-links a[data-page]').forEach(a => {
    a.classList.toggle('active', a.dataset.page === pageName);
  });

  window.scrollTo({ top: 0, behavior: 'instant' });

  // Re-trigger reveals on the new page
  setTimeout(() => {
    target.querySelectorAll('.reveal').forEach(el => {
      el.classList.remove('visible');
      observer.observe(el);
    });
  }, 50);
}

document.addEventListener('click', (e) => {
  const link = e.target.closest('[data-page]');
  if (link) {
    e.preventDefault();
    showPage(link.dataset.page);
    document.querySelector('.menu-toggle')?.classList.remove('active');
    document.querySelector('.nav-links')?.classList.remove('active');
    document.body.style.overflow = '';
  }
});

// === Mobile menu ===
const menuToggle = document.querySelector('.menu-toggle');
const navLinks = document.querySelector('.nav-links');
if (menuToggle && navLinks) {
  menuToggle.addEventListener('click', () => {
    menuToggle.classList.toggle('active');
    navLinks.classList.toggle('active');
    document.body.style.overflow = navLinks.classList.contains('active') ? 'hidden' : '';
  });
}

// === Reveal on scroll (⚡ optimizado con passive y rootMargin) ===
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry, i) => {
    if (entry.isIntersecting) {
      // requestAnimationFrame para sincronizar con el render del navegador
      requestAnimationFrame(() => {
        setTimeout(() => entry.target.classList.add('visible'), i * 80);
      });
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.12, rootMargin: '0px 0px -60px 0px' });

document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

// === Nav scroll background (⚡ throttle con requestAnimationFrame) ===
const nav = document.querySelector('.nav');
if (nav) {
  let ticking = false;
  window.addEventListener('scroll', () => {
    if (!ticking) {
      requestAnimationFrame(() => {
        nav.style.background = window.pageYOffset > 100
          ? 'rgba(10, 5, 16, 0.85)'
          : 'rgba(10, 5, 16, 0.6)';
        ticking = false;
      });
      ticking = true;
    }
  }, { passive: true });
}

// === Contact form: open Gmail with pre-filled data ===
const form = document.getElementById('contactForm');
const formSuccess = document.getElementById('formSuccess');
if (form) {
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const nombre = document.getElementById('nombre').value.trim();
    const email = document.getElementById('email').value.trim();
    const marca = document.getElementById('marca').value.trim();
    const servicio = document.getElementById('servicio').value;
    const mensaje = document.getElementById('mensaje').value.trim();

    const labels = {
      produccion: 'Producción de contenido',
      estrategia: 'Estrategia digital',
      direccion: 'Dirección creativa',
      branding: 'Branding visual',
      reels: 'Reels y TikTok',
      gestion: 'Gestión visual para redes',
      varios: 'Varios / Asesoría completa'
    };
    const servicioLabel = labels[servicio] || servicio;

    const destinatario = 'aurastudiocontent4@gmail.com';
    const asunto = `Nuevo contacto desde la web — ${marca || nombre}`;
    const cuerpo = `Hola Aura Studio,\n\nSoy ${nombre} y me interesa hablar con ustedes.\n\n— Marca / proyecto: ${marca || '(sin especificar)'}\n— Servicio de interés: ${servicioLabel}\n— Mi correo: ${email}\n\nMensaje:\n${mensaje}\n\n¡Gracias!`;

    const gmailUrl = `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(destinatario)}&su=${encodeURIComponent(asunto)}&body=${encodeURIComponent(cuerpo)}`;
    window.open(gmailUrl, '_blank');

    setTimeout(() => {
      window.location.href = `mailto:${destinatario}?subject=${encodeURIComponent(asunto)}&body=${encodeURIComponent(cuerpo)}`;
    }, 500);

    form.style.display = 'none';
    if (formSuccess) {
      formSuccess.classList.add('show');
      formSuccess.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }
  });
}
</script>
</body>
</html>
