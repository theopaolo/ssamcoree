<script setup>
import Logo from './Logo.vue';

const colorFill = "#8C0303";
const width = 120;
</script>

<template>
  <nav>
    <div class="nav-container">
      <Logo :colorFill="colorFill" :width="width" class="logo" />

      <ul class="nav-links">
        <li><a href="#accueil">Accueil</a></li>
        <li><a href="#epicerie">Epicerie</a></li>
        <li><a href="#services">Services</a></li>
      </ul>

      <a class="phone-cta" href="tel:0600000000">
        <span class="phone-icon">📞</span>
        06.00.00.00.00
      </a>
    </div>
  </nav>
</template>

<style scoped>
nav {
  position: sticky;
  top: 0;
  z-index: var(--z-index-sticky);
  background-color: var(--color-bg-cream);
  border-bottom: var(--border-width-medium) solid var(--color-border-dark);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
}

.nav-container {
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: var(--space-md) var(--container-padding);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-xl);
}

.logo {
  flex-shrink: 0;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: var(--space-xl);
  margin: 0;
  padding: 0;
}

.nav-links li {
  margin: 0;
}

.nav-links a {
  font-weight: var(--font-weight-semibold);
  color: var(--color-text-dark);
  position: relative;
  padding-bottom: var(--space-xs);
  transition: color var(--transition-base);
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 3px;
  background-color: var(--color-primary);
  transition: width var(--transition-base);
}

.nav-links a:hover {
  color: var(--color-accent);
}

.nav-links a:hover::after {
  width: 100%;
}

.phone-cta {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  padding: var(--space-sm) var(--space-lg);
  background-color: var(--color-primary);
  color: var(--color-text-dark);
  font-weight: var(--font-weight-bold);
  border-radius: var(--border-radius-full);
  border: var(--border-width-medium) solid transparent;
  transition: all var(--transition-base);
  white-space: nowrap;
}

.phone-cta:hover {
  background-color: var(--color-bg-white);
  border-color: var(--color-primary);
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.phone-icon {
  font-size: var(--font-size-lg);
}

/* Mobile responsive */
@media (max-width: 767px) {
  .nav-links {
    display: none;
  }

  .nav-container {
    gap: var(--space-md);
  }

  .phone-cta {
    font-size: var(--font-size-sm);
    padding: var(--space-sm) var(--space-md);
  }
}

/* Tablet */
@media (min-width: 768px) and (max-width: 1023px) {
  .nav-links {
    gap: var(--space-md);
  }
}
</style>
