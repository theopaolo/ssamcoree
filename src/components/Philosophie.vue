<script setup>
const images = [
  { src: new URL('../assets/food/kimchi.jpg', import.meta.url).href, alt: 'Kimchi traditionnel coréen' },
  { src: new URL('../assets/food/algae.png', import.meta.url).href, alt: 'Algues et accompagnements' },
  { src: new URL('../assets/food/food2.png', import.meta.url).href, alt: 'Plats coréens variés' }
];
</script>

<template>
  <section class="philosophie" id="philosophie">
    <div class="philosophie-container">
      <article class="philosophie-text">
        <h2 class="section-title">Philosophie de la cuisine Coréenne</h2>
        <div class="text-content">
          <p>Tout comme ma grand-mère m'a appris, je pense qu'il faut faire attention à la nourriture qui m'entoure. Je crois que la cuisine coréenne commence chez nous, là où nous vivons.</p>
          <p>Je souhaite donc élaborer des sauces coréennes fermentées à partir d'ingrédients locaux (pâte de soja et sauce soja à base de fougères, de champignons et de lentilles, sirop de riz et pâte de piments). Je crois qu'il s'agit d'un acte de renaissance de la terre et que c'est aussi la valeur et la philosophie de la cuisine coréenne.</p>
          <p>Je me rappelle ces valeurs à chaque fois et cuisine en pensant à l'importance des ingrédients et de la nature qui m'entoure.</p>
        </div>
      </article>

      <article class="philosophie-images">
        <div class="image-collage">
          <img
            v-for="(image, index) in images"
            :key="index"
            :src="image.src"
            :alt="image.alt"
            :class="`collage-image collage-image-${index + 1}`"
            loading="lazy"
          />
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.philosophie {
  background-color: var(--color-bg-cream);
}

.philosophie-container {
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 0 var(--container-padding);
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-4xl);
  align-items: center;
}

.section-title {
  font-size: var(--font-size-2xl);
  color: var(--color-accent);
  margin-bottom: var(--space-xl);
  position: relative;
  padding-bottom: var(--space-md);
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 80px;
  height: 4px;
  background-color: var(--color-primary);
}

.text-content p {
  font-size: var(--font-size-md);
  color: var(--color-text-gray);
  line-height: var(--line-height-loose);
  margin-bottom: var(--space-lg);
}

.text-content p:last-child {
  margin-bottom: 0;
}

.image-collage {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: repeat(2, 1fr);
  gap: var(--space-md);
  height: 500px;
}

.collage-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: var(--border-radius-md);
  transition: transform var(--transition-base), box-shadow var(--transition-base);
}

.collage-image:hover {
  transform: scale(1.05);
  box-shadow: var(--shadow-lg);
  z-index: var(--z-index-base);
}

.collage-image-1 {
  grid-column: 1 / 2;
  grid-row: 1 / 3;
}

.collage-image-2 {
  grid-column: 2 / 3;
  grid-row: 1 / 2;
}

.collage-image-3 {
  grid-column: 2 / 3;
  grid-row: 2 / 3;
}

/* Tablet */
@media (max-width: 1023px) {
  .philosophie-container {
    grid-template-columns: 1fr;
    gap: var(--space-2xl);
  }

  .image-collage {
    height: 400px;
  }
}

/* Mobile */
@media (max-width: 767px) {
  .image-collage {
    grid-template-columns: 1fr;
    grid-template-rows: auto;
    height: auto;
  }

  .collage-image-1,
  .collage-image-2,
  .collage-image-3 {
    grid-column: 1;
    grid-row: auto;
    height: 250px;
  }
}
</style>
