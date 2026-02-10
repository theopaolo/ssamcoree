<script setup>
import Logo from './Logo.vue';

const colorFill = "#8C0303";
const width = 100;
</script>

<template>
  <footer>
    <div class="footer-container">
      <div class="footer-column">
        <Logo :colorFill="colorFill" :width="width" class="footer-logo" />
        <p class="footer-tagline">
          Cuisine coréenne authentique avec des ingrédients locaux
        </p>
      </div>

      <div class="footer-column">
        <h3 class="footer-title">Navigation</h3>
        <nav class="footer-nav">
          <a href="#accueil">Accueil</a>
          <a href="#philosophie">Philosophie</a>
          <a href="#menu">Menu</a>
          <a href="#contact">Contact</a>
        </nav>
      </div>

      <div class="footer-column">
        <h3 class="footer-title">Suivez-nous</h3>
        <div class="footer-socials">
          <a href="#" aria-label="Instagram">
            <span>📷</span> Instagram
          </a>
          <a href="#" aria-label="WhatsApp">
            <span>💬</span> WhatsApp
          </a>
        </div>
        <a class="footer-phone" href="tel:0600000000">
          <span>📞</span> 06.00.00.00.00
        </a>
      </div>
    </div>

    <div class="footer-bottom">
      <p>&copy; 2026 SSAM Coree. Tous droits réservés.</p>
    </div>
  </footer>
</template>

<style scoped>
footer {
  background-color: var(--color-bg-cream);
  border-top: var(--border-width-thick) solid var(--color-primary);
  padding: var(--space-4xl) 0 var(--space-xl);
}

.footer-container {
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 0 var(--container-padding);
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: var(--space-4xl);
  margin-bottom: var(--space-2xl);
}

.footer-column {
  display: flex;
  flex-direction: column;
  gap: var(--space-md);
}

.footer-logo {
  margin-bottom: var(--space-sm);
}

.footer-tagline {
  font-size: var(--font-size-sm);
  color: var(--color-text-gray);
  line-height: var(--line-height-relaxed);
  max-width: 300px;
}

.footer-title {
  font-size: var(--font-size-md);
  font-weight: var(--font-weight-bold);
  color: var(--color-accent);
  margin-bottom: var(--space-sm);
}

.footer-nav {
  display: flex;
  flex-direction: column;
  gap: var(--space-sm);
}

.footer-nav a {
  color: var(--color-text-dark);
  font-size: var(--font-size-base);
  transition: color var(--transition-base), transform var(--transition-base);
  display: inline-block;
}

.footer-nav a:hover {
  color: var(--color-accent);
  transform: translateX(4px);
}

.footer-socials {
  display: flex;
  flex-direction: column;
  gap: var(--space-sm);
}

.footer-socials a {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  color: var(--color-text-dark);
  font-size: var(--font-size-base);
  transition: color var(--transition-base);
}

.footer-socials a:hover {
  color: var(--color-accent);
}

.footer-phone {
  display: inline-flex;
  align-items: center;
  gap: var(--space-sm);
  padding: var(--space-sm) var(--space-md);
  background-color: var(--color-primary);
  color: var(--color-text-dark);
  font-weight: var(--font-weight-bold);
  border-radius: var(--border-radius-md);
  transition: all var(--transition-base);
  margin-top: var(--space-md);
  align-self: flex-start;
}

.footer-phone:hover {
  background-color: var(--color-accent);
  color: var(--color-bg-white);
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.footer-bottom {
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: var(--space-lg) var(--container-padding) 0;
  border-top: var(--border-width-thin) solid var(--color-border);
  text-align: center;
}

.footer-bottom p {
  font-size: var(--font-size-sm);
  color: var(--color-text-gray);
  margin: 0;
}

/* Tablet */
@media (max-width: 1023px) {
  .footer-container {
    grid-template-columns: 1fr 1fr;
    gap: var(--space-2xl);
  }

  .footer-column:first-child {
    grid-column: 1 / -1;
  }
}

/* Mobile */
@media (max-width: 767px) {
  .footer-container {
    grid-template-columns: 1fr;
    gap: var(--space-xl);
  }

  .footer-column:first-child {
    grid-column: 1;
  }

  .footer-tagline {
    max-width: 100%;
  }
}
</style>
