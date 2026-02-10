<script setup>
import { computed } from 'vue';

const props = defineProps({
  category: {
    type: String,
    default: 'all'
  }
});

const dishes = [
  {
    id: 1,
    name: 'Ramen Épicé et Crémeux',
    category: 'ramen',
    image: new URL('../assets/food/Spicy & Creamy Chicken Ramen.png', import.meta.url).href,
    label: '라면'
  },
  {
    id: 2,
    name: 'Bibimbap',
    category: 'bowls',
    image: new URL('../assets/food/bibimbap.jpg', import.meta.url).href,
    label: '볼'
  },
  {
    id: 3,
    name: 'Salade de Concombre Coréenne',
    category: 'sides',
    image: new URL('../assets/food/Korean Cucumber Salad.jpg', import.meta.url).href,
    label: '반찬'
  },
  {
    id: 4,
    name: 'Tteokbokki aux Œufs',
    category: 'sides',
    image: new URL('../assets/food/Korean Tteokbokki with Boiled Eggs.jpg', import.meta.url).href,
    label: '반찬'
  },
  {
    id: 5,
    name: 'Kimbap',
    category: 'bowls',
    image: new URL('../assets/food/kimbap.jpg', import.meta.url).href,
    label: '볼'
  },
  {
    id: 6,
    name: 'Kimchi Maison',
    category: 'sides',
    image: new URL('../assets/food/kimchi.jpg', import.meta.url).href,
    label: '반찬'
  }
];

const filteredDishes = computed(() => {
  if (props.category === 'all') {
    return dishes;
  }
  return dishes.filter(dish => dish.category === props.category);
});
</script>

<template>
  <div class="image-grid">
    <div
      v-for="dish in filteredDishes"
      :key="dish.id"
      class="dish-card"
    >
      <div class="dish-image-wrapper">
        <img
          :src="dish.image"
          :alt="dish.name"
          class="dish-image"
          loading="lazy"
        />
      </div>
      <div class="dish-info">
        <h3 class="dish-name">{{ dish.name }}</h3>
        <span class="dish-label keriskedu">{{ dish.label }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.image-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: var(--space-xl);
}

.dish-card {
  background-color: var(--color-bg-white);
  border-radius: var(--border-radius-lg);
  overflow: hidden;
  transition: transform var(--transition-base), box-shadow var(--transition-base);
  cursor: pointer;
  border: var(--border-width-thin) solid var(--color-border);
}

.dish-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-xl);
}

.dish-image-wrapper {
  position: relative;
  width: 100%;
  height: 250px;
  overflow: hidden;
  background-color: var(--color-bg-cream);
}

.dish-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform var(--transition-slow);
}

.dish-card:hover .dish-image {
  transform: scale(1.1);
}

.dish-info {
  padding: var(--space-lg);
  display: flex;
  flex-direction: column;
  gap: var(--space-sm);
}

.dish-name {
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-bold);
  color: var(--color-text-dark);
  margin: 0;
}

.dish-label {
  display: inline-block;
  padding: var(--space-xs) var(--space-md);
  background-color: var(--color-primary);
  color: var(--color-text-dark);
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-bold);
  border-radius: var(--border-radius-full);
  align-self: flex-start;
}

/* Tablet */
@media (max-width: 1023px) {
  .image-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--space-lg);
  }
}

/* Mobile */
@media (max-width: 767px) {
  .image-grid {
    grid-template-columns: 1fr;
    gap: var(--space-md);
  }

  .dish-image-wrapper {
    height: 200px;
  }
}
</style>
