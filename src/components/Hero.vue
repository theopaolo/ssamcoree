<script setup>

const heroImage = new URL('../assets/food/bibimbap.jpg', import.meta.url).href;
</script>

<template>
  <section class="hero" id="accueil">
    <div class="hero-container">
      <div class="hero-content">
        <div class="hero-text">
          <h1 class="hero-title keriskedu">안녕!</h1>
          <p class="hero-subtitle">
            <strong>Annyeong</strong> — c'est plus qu'un simple mot de bienvenue.
          </p>
          <p class="hero-description">
            C'est une promesse de soutien, de compréhension et d'amitié.
            Nous sommes ravis de vous accueillir dans notre parcours et nous sommes prêts à vous recevoir les bras ouverts.
          </p>
          <a href="#menu" class="hero-cta">Découvrir le menu</a>
        </div>

        <div class="hero-image-wrapper">
          <div class="image-frame">
            <img
              :src="heroImage"
              alt="Bibimbap - Plat coréen traditionnel"
              class="hero-image"
              loading="eager"
            />
          </div>
          <div class="decorative-hand">
            <svg width="120" height="120" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M30 90 Q40 70, 45 50 T50 30 M40 90 Q45 75, 48 60 T52 40 M50 92 Q52 78, 54 65 T56 50 M60 94 Q60 82, 60 70 T60 58 M70 92 Q68 80, 66 68 T64 56"
                stroke="var(--color-primary)"
                stroke-width="4"
                stroke-linecap="round"
                fill="none"/>
            </svg>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  background-color: var(--color-bg-white);
  padding: var(--space-4xl) 0;
  overflow: hidden;
}

.hero-container {
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 0 var(--container-padding);
}

.hero-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-4xl);
  align-items: center;
}

.hero-text {
  max-width: 600px;
}

.hero-title {
  font-size: clamp(3rem, 8vw, 6rem);
  color: var(--color-primary);
  margin-bottom: var(--space-lg);
  line-height: 1;
  text-shadow: 2px 2px 0 var(--color-accent);
}

.hero-subtitle {
  font-size: var(--font-size-xl);
  font-weight: var(--font-weight-bold);
  color: var(--color-text-dark);
  margin-bottom: var(--space-md);
}

.hero-subtitle strong {
  color: var(--color-accent);
}

.hero-description {
  font-size: var(--font-size-md);
  color: var(--color-text-gray);
  line-height: var(--line-height-loose);
  margin-bottom: var(--space-xl);
}

.hero-cta {
  display: inline-block;
  padding: var(--space-md) var(--space-2xl);
  background-color: var(--color-primary);
  color: var(--color-text-dark);
  font-weight: var(--font-weight-bold);
  font-size: var(--font-size-md);
  border-radius: var(--border-radius-full);
  border: var(--border-width-thick) solid var(--color-primary);
  transition: all var(--transition-base);
  box-shadow: var(--shadow-md);
}

.hero-cta:hover {
  background-color: var(--color-bg-white);
  transform: translateY(-4px);
  box-shadow: var(--shadow-xl);
}

.hero-image-wrapper {
  position: relative;
}

.image-frame {
  position: relative;
  border: var(--border-width-thick) solid var(--color-primary);
  border-radius: var(--border-radius-lg);
  padding: var(--space-md);
  background-color: var(--color-bg-cream);
  transform: rotate(2deg);
  transition: transform var(--transition-base);
}

.image-frame:hover {
  transform: rotate(0deg);
}

.hero-image {
  width: 100%;
  height: auto;
  border-radius: var(--border-radius-md);
  display: block;
  object-fit: cover;
  aspect-ratio: 4 / 3;
}

.decorative-hand {
  position: absolute;
  bottom: -20px;
  right: -20px;
  animation: wave 2s ease-in-out infinite;
}

@keyframes wave {
  0%, 100% {
    transform: rotate(0deg);
  }
  50% {
    transform: rotate(10deg);
  }
}

/* Tablet */
@media (max-width: 1023px) {
  .hero-content {
    grid-template-columns: 1fr;
    gap: var(--space-2xl);
  }

  .hero-text {
    text-align: center;
    max-width: 100%;
  }

  .hero-cta {
    display: inline-block;
  }

  .decorative-hand {
    display: none;
  }
}

/* Mobile */
@media (max-width: 767px) {
  .hero {
    padding: var(--space-2xl) 0;
  }

  .hero-title {
    font-size: clamp(2.5rem, 12vw, 4rem);
  }

  .hero-subtitle {
    font-size: var(--font-size-lg);
  }

  .hero-description {
    font-size: var(--font-size-base);
  }

  .image-frame {
    transform: rotate(0deg);
  }
}

/* Respect reduced motion */
@media (prefers-reduced-motion: reduce) {
  .decorative-hand {
    animation: none;
  }

  .image-frame:hover {
    transform: rotate(2deg);
  }
}
</style>
