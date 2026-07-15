<script setup lang="ts">
// Quick Solutions - Landing Page
const scrollToContact = () => {
  document.getElementById('contacto')?.scrollIntoView({ behavior: 'smooth' });
};
</script>

<template>
  <div class="smooth-scroll-wrapper">
    <!-- HERO SECTION -->
    <section class="hero">
      <div class="hero-bg" style="background-image: url('https://images.unsplash.com/photo-1494412519320-aa313f227815?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');"></div>
      <div class="hero-overlay"></div>
      
      <nav class="nav">
        <div class="logo">QUICK SOLUTIONS</div>
        <a href="#" @click.prevent="scrollToContact" class="btn-contact">Auditoría Gratuita</a>
      </nav>

      <div class="hero-content">
        <div class="reveal-text">
          <h1 class="display-title">INGENIERÍA <br/> LOGÍSTICA</h1>
        </div>
        <p class="hero-subtitle">
          Protegemos su patrimonio y flujo de caja eliminando ineficiencias aduaneras.<br/>
          Implementamos la metodología de Ingeniería de Flujo Aduanero Continuo (IFAC)<br/>
          para corporaciones de gran volumen.
        </p>
      </div>

      <div class="scroll-indicator">
        <div class="mouse"></div>
        <span>Desliza para descubrir</span>
      </div>
    </section>

    <!-- MARQUEE -->
    <div class="marquee-container">
      <div class="marquee">
        <span>LOGÍSTICA INTERNACIONAL &mdash; ADUANAS PREDICTIVAS &mdash; INGENIERÍA IFAC &mdash; BLINDAJE CORPORATIVO &mdash; CADENA MULTIMODAL &mdash; REDUCCIÓN DE RETENCIONES &mdash; </span>
        <span>LOGÍSTICA INTERNACIONAL &mdash; ADUANAS PREDICTIVAS &mdash; INGENIERÍA IFAC &mdash; BLINDAJE CORPORATIVO &mdash; CADENA MULTIMODAL &mdash; REDUCCIÓN DE RETENCIONES &mdash; </span>
      </div>
    </div>

    <!-- GALLERY (PILLARS OF IFAC) -->
    <section class="gallery" id="metodologia">
      <div class="gallery-header">
        <h2 class="section-title">METODOLOGÍA <br/> IFAC</h2>
        <p class="section-desc">
          No somos una agencia masiva reactiva. Somos arquitectos de la cadena de suministros que transforman la incertidumbre en rentabilidad a través de 3 pilares de ingeniería.
        </p>
      </div>

      <div class="gallery-grid">
        <div class="gallery-item large">
          <div class="image-wrapper">
            <img src="https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80" alt="Auditoría y Control" />
            <div class="item-overlay">
              <h3>Pilar 1: Control Previo Anticipado</h3>
              <p>Auditoría técnica en origen antes del embarque. Reducimos incidencias y retenciones portuarias en más del 90% mediante gestión predictiva.</p>
            </div>
          </div>
        </div>
        <div class="gallery-item">
          <div class="image-wrapper">
            <img src="https://images.unsplash.com/photo-1601584115197-04ecc0da31d7?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80" alt="Sincronización Multimodal" />
            <div class="item-overlay">
              <h3>Pilar 2: Cadena Multimodal</h3>
              <p>Seguimiento en tiempo real, candados satelitales y custodia armada. Optimizamos tiempos de tránsito terrestre hasta en un 32%.</p>
            </div>
          </div>
        </div>
        <div class="gallery-item wide">
          <div class="image-wrapper">
            <img src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?ixlib=rb-4.0.3&auto=format&fit=crop&w=2011&q=80" alt="Blindaje Financiero" />
            <div class="item-overlay">
              <h3>Pilar 3: Riesgos Financieros</h3>
              <p>Precalculamos tasas y tributos para eliminar gastos imprevistos. Transformamos la logística de un centro de costos a un activo medible.</p>
            </div>
          </div>
        </div>
        <div class="gallery-item" style="grid-column: span 12; margin-top: 4rem; aspect-ratio: 21 / 9;">
          <div class="image-wrapper">
            <img src="https://images.unsplash.com/photo-1578575437130-527eed3abbec?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80" alt="Auditoría Logística Gratuita" />
            <div class="item-overlay">
              <h3>El Siguiente Paso hacia la Certeza</h3>
              <p>Cada dólar invertido en IFAC ahorra hasta $10 en sobrecostos. Reserve su sesión estratégica hoy.</p>
              <a href="#" @click.prevent="scrollToContact" class="btn-cta" style="margin-top: 1rem; display: inline-block; padding: 0.75rem 1.5rem; background: #0077ff; color: #fff; text-decoration: none; border-radius: 4px; font-weight: 600;">Reservar Diagnóstico</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer id="contacto" class="legal-footer">
      <div class="footer-grid">
        <!-- Branding / Contact -->
        <div class="footer-col brand-col">
          <h2 class="footer-logo">QUICK SOLUTIONS</h2>
          <p class="contact-email"><a href="mailto:info@quicksolutions.com">info@quicksolutions.com</a></p>
          <div class="phones">
            <a href="tel:+593980759162">098 075 9162</a>
          </div>
          <p class="copyright">&copy; 2026 QUICKSOLUTIONS S.A.S. Todos los derechos reservados.</p>
        </div>

        <!-- Verification Summary Quick -->
        <div class="footer-col legal-data">
          <h4>Datos Corporativos</h4>
          <div class="data-grid">
            <div class="data-item">
              <span class="label">Razón Social</span>
              <span class="value">QUICKSOLUTIONS S.A.S.</span>
            </div>
            <div class="data-item">
              <span class="label">RUC</span>
              <span class="value">0993380311001</span>
            </div>
            <div class="data-item span-2">
              <span class="label">Representantes Legales</span>
              <span class="value">Abdo Casierra Hember Israel <br/> Bazan Sanchez Jefferson Antonio</span>
            </div>
            <div class="data-item">
              <span class="label">Obligado Contabilidad</span>
              <span class="value">SÍ</span>
            </div>
            <div class="data-item">
              <span class="label">Régimen</span>
              <span class="value">GENERAL (Sociedades)</span>
            </div>
            <div class="data-item span-2">
              <span class="label">Actividad SRI Principal</span>
              <span class="value">Servicios logísticos, organización de transporte, agentes de aduanas y estiba.</span>
            </div>
          </div>
        </div>

        <!-- Address / Location -->
        <div class="footer-col address-col">
          <h4>Domicilio Principal</h4>
          <p>
            Provincia: Guayas<br>
            Cantón / Parroquia: Guayaquil<br>
            Barrio Guayaquil, Calle 15C NE Dr. Miguel Ángel Jijón Terán, Lote 5<br>
            Intersección: 1ra Herradura 15C NE<br>
            Ciudadela La Garzota 1, Manzana 81, Oficina 5, Piso 1<br>
            <strong>Referencia:</strong> Detrás del Hotel Puerto Pacífico.
          </p>
          <div class="tax-badges">
            <span class="badge">RUC Activo</span>
            <span class="badge">Logística & Aduanas</span>
            <span class="badge">Operador Corporativo</span>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p class="developer-credit">
          Diseñado para Operaciones de Alto Nivel<br/>
          <span style="font-size: 0.75rem; opacity: 0.7; margin-top: 0.5rem; display: inline-block;">Hecho por <a href="https://github.com/MrKanx" target="_blank" rel="noopener noreferrer">Kankox</a></span>
        </p>
      </div>
    </footer>
  </div>
</template>

<style lang="scss" scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;800&family=Roboto:wght@300;400;500;700&display=swap');

$font-display: 'Montserrat', sans-serif;
$font-body: 'Roboto', sans-serif;
$color-bg: #030d17; // Deep navy
$color-card: #0a192f; // Corporate slate
$color-text: #e6f1ff; // Crisp white-blue
$color-accent: #0077ff; // Corporate bold blue
$color-secondary: #00d2ff; // Bright cyan
$color-muted: #8892b0; // Slate gray

.smooth-scroll-wrapper {
  background-color: $color-bg;
  color: $color-text;
  font-family: $font-body;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

/* HERO SECTION */
.hero {
  position: relative;
  height: 100vh;
  width: 100vw;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 2rem 4rem;
  box-sizing: border-box;
  overflow: hidden;

  .hero-bg {
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    background-size: cover;
    background-position: center;
    transform: scale(1.05);
    animation: slowZoom 20s infinite alternate linear;
    z-index: 1;
    filter: grayscale(30%);
  }

  .hero-overlay {
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    background: linear-gradient(180deg, rgba($color-bg, 0.4) 0%, rgba($color-bg, 0.95) 100%);
    z-index: 2;
  }

  .nav {
    position: relative;
    z-index: 10;
    display: flex;
    justify-content: space-between;
    align-items: center;

    .logo {
      font-family: $font-display;
      font-weight: 800;
      font-size: 1.5rem;
      letter-spacing: 0.05em;
      color: #fff;
      text-transform: uppercase;
      border-left: 4px solid $color-accent;
      padding-left: 0.5rem;
    }

    .btn-contact {
      border: 1px solid rgba(255,255,255,0.2);
      padding: 0.75rem 1.5rem;
      border-radius: 4px;
      color: $color-text;
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 600;
      transition: all 0.3s ease;
      backdrop-filter: blur(5px);

      &:hover {
        background: $color-accent;
        color: #fff;
        border-color: $color-accent;
        box-shadow: 0 4px 15px rgba($color-accent, 0.4);
      }
    }
  }

  .hero-content {
    position: relative;
    z-index: 10;
    margin-bottom: 10vh;
    max-width: 900px;

    .reveal-text {
      overflow: hidden;
      .display-title {
        font-family: $font-display;
        font-size: clamp(3rem, 9vw, 7.5rem);
        font-weight: 800;
        line-height: 1;
        margin: 0;
        text-transform: uppercase;
        letter-spacing: -0.02em;
        animation: revealUp 1s cubic-bezier(0.77, 0, 0.175, 1) forwards;
        color: #fff;
      }
    }

    .hero-subtitle {
      margin-top: 1.5rem;
      font-size: clamp(1.1rem, 2vw, 1.4rem);
      font-weight: 400;
      opacity: 0;
      animation: fadeIn 1s ease 1s forwards;
      color: #ccd6f6;
      line-height: 1.6;
      border-left: 2px solid $color-accent;
      padding-left: 1.5rem;
    }
  }

  .scroll-indicator {
    position: absolute;
    bottom: 2rem;
    left: 50%;
    transform: translateX(-50%);
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.8rem;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    opacity: 0.6;
    font-weight: 600;

    .mouse {
      width: 20px;
      height: 30px;
      border: 2px solid $color-muted;
      border-radius: 12px;
      position: relative;

      &::after {
        content: '';
        position: absolute;
        top: 5px;
        left: 50%;
        transform: translateX(-50%);
        width: 2px;
        height: 6px;
        background: $color-secondary;
        border-radius: 2px;
        animation: scrollWheel 2s infinite ease-in-out;
      }
    }
  }
}

/* MARQUEE */
.marquee-container {
  padding: 2.5rem 0;
  background: #061120;
  border-top: 1px solid rgba($color-accent, 0.2);
  border-bottom: 1px solid rgba($color-accent, 0.2);
  color: #fff;
  overflow: hidden;
  white-space: nowrap;

  .marquee {
    display: inline-block;
    animation: marqueeMove 30s linear infinite;
    
    span {
      font-family: $font-display;
      font-weight: 600;
      font-size: 1.8rem;
      padding-right: 3rem;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      color: $color-muted;
      
      &:nth-child(even) {
        color: $color-secondary;
      }
    }
  }
}

/* GALLERY (PILLARS) */
.gallery {
  padding: 8vw 4rem;

  .gallery-header {
    margin-bottom: 4rem;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 2rem;
    flex-wrap: wrap;

    .section-title {
      font-family: $font-display;
      font-size: clamp(2.5rem, 6vw, 5rem);
      line-height: 1;
      margin: 0;
      color: #fff;
      font-weight: 800;
      text-transform: uppercase;
    }

    .section-desc {
      max-width: 500px;
      font-size: 1.15rem;
      color: $color-muted;
      line-height: 1.6;
    }
  }

  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 2rem;

    .gallery-item {
      position: relative;
      overflow: hidden;
      border-radius: 4px;
      cursor: pointer;
      aspect-ratio: 4 / 3;
      border: 1px solid rgba(255, 255, 255, 0.05);

      &.large {
        grid-column: span 7;
        aspect-ratio: 16 / 10;
      }
      &.wide {
        grid-column: span 12;
        aspect-ratio: 21 / 9;
        margin-top: 2rem;
      }
      &:not(.large):not(.wide) {
        grid-column: span 5;
        margin-top: 5vw;
        aspect-ratio: 4 / 5;
      }

      .image-wrapper {
        width: 100%;
        height: 100%;
        position: relative;
        background: $color-card;

        img {
          width: 100%;
          height: 100%;
          object-fit: cover;
          opacity: 0.8;
          transition: transform 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94), opacity 0.5s ease;
          filter: contrast(1.1);
        }

        .item-overlay {
          position: absolute;
          inset: 0;
          background: linear-gradient(to top, rgba($color-bg, 0.95) 5%, rgba($color-bg, 0.4) 60%, transparent 100%);
          display: flex;
          flex-direction: column;
          justify-content: flex-end;
          padding: 2.5rem;
          opacity: 0.9;
          transition: background 0.4s ease;

          h3 {
            font-family: $font-display;
            font-size: 1.8rem;
            margin: 0 0 0.75rem;
            color: #fff;
            font-weight: 700;
          }
          p {
            margin: 0;
            font-size: 1.05rem;
            color: #a8b2d1;
            line-height: 1.5;
            max-width: 90%;
          }
        }
      }

      &:hover {
        border-color: rgba($color-accent, 0.5);
        box-shadow: 0 10px 30px rgba(0,0,0,0.4);

        .image-wrapper img {
          transform: scale(1.05);
          opacity: 1;
        }
        .item-overlay {
          background: linear-gradient(to top, rgba($color-bg, 0.98) 10%, rgba($color-bg, 0.6) 80%, rgba(0,0,0,0.2) 100%);
        }
      }
    }
  }
}

/* FOOTER */
.legal-footer {
  background: darken($color-bg, 2%);
  padding: 6rem 4rem 2rem;
  border-top: 1px solid rgba(255,255,255,0.05);

  .footer-grid {
    display: grid;
    grid-template-columns: 1.2fr 1.8fr 1.2fr;
    gap: 4rem;

    .footer-col {
      h4 {
        font-family: $font-display;
        font-size: 1.2rem;
        margin-bottom: 1.5rem;
        color: #fff;
        font-weight: 700;
        text-transform: uppercase;
        letter-spacing: 0.05em;
        border-bottom: 1px solid rgba(255,255,255,0.1);
        padding-bottom: 0.5rem;
        display: inline-block;
      }
      p {
        color: $color-muted;
        font-size: 0.9rem;
        line-height: 1.7;
        margin-bottom: 0.5rem;
      }
      a {
        color: $color-text;
        text-decoration: none;
        transition: color 0.3s;
        &:hover { color: $color-secondary; }
      }
    }

    .brand-col {
      .footer-logo {
        font-family: $font-display;
        font-size: 1.8rem;
        font-weight: 800;
        margin: 0 0 1rem;
        color: #fff;
        border-left: 4px solid $color-accent;
        padding-left: 0.5rem;
      }
      .phones {
        font-size: 0.9rem;
        margin-bottom: 2rem;
        
        a {
          color: $color-secondary;
          font-weight: 600;
        }
      }
      .copyright {
        margin-top: 2rem;
        font-size: 0.8rem;
        color: #555;
      }
    }

    .address-col {
      .tax-badges {
        display: flex;
        gap: 0.5rem;
        margin-top: 1.5rem;
        flex-wrap: wrap;

        .badge {
          font-size: 0.75rem;
          padding: 0.3rem 0.6rem;
          border: 1px solid rgba($color-accent, 0.4);
          border-radius: 4px;
          color: $color-secondary;
          text-transform: uppercase;
          letter-spacing: 0.05em;
          background: rgba($color-accent, 0.05);
        }
      }
    }

    .legal-data {
      .data-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 1.25rem 2rem;
        
        .data-item {
          display: flex;
          flex-direction: column;
          gap: 0.25rem;

          &.span-2 {
            grid-column: span 2;
          }

          .label {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: $color-muted;
            font-weight: 600;
          }
          .value {
            font-size: 0.9rem;
            color: #fff;
          }
        }
      }
    }
  }

  .footer-bottom {
    margin-top: 4rem;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
    text-align: center;

    .developer-credit {
      font-size: 0.85rem;
      color: #666;
      letter-spacing: 0.05em;
      text-transform: uppercase;
    }
  }
}

/* ANIMATIONS */
@keyframes slowZoom {
  0% { transform: scale(1); }
  100% { transform: scale(1.08); }
}
@keyframes revealUp {
  0% { transform: translateY(100%); opacity: 0; }
  100% { transform: translateY(0); opacity: 1; }
}
@keyframes fadeIn {
  to { opacity: 1; }
}
@keyframes scrollWheel {
  0% { transform: translate(-50%, 0); opacity: 1; }
  100% { transform: translate(-50%, 12px); opacity: 0; }
}
@keyframes marqueeMove {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

/* RESPONSIVE */
@media (max-width: 1024px) {
  .hero { padding: 2rem; }
  .gallery { padding: 6vw 2rem; }
  
  .legal-footer .footer-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
  
  .gallery .gallery-grid {
    .gallery-item {
      &.large, &.wide, &:not(.large):not(.wide) {
        grid-column: span 12;
        margin-top: 0;
        aspect-ratio: 16 / 10;
      }
    }
  }
}
</style>
