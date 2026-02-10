<script setup>
import { ref } from 'vue';
import ImageGrid from './ImageGrid.vue';

const activeCategory = ref('all');

const categories = [
  { id: 'all', label: 'Tous', korean: '전체' },
  { id: 'ramen', label: 'Ramen', korean: '라면' },
  { id: 'bowls', label: 'Bols', korean: '볼' },
  { id: 'sides', label: 'Accompagnements', korean: '반찬' }
];

const setCategory = (categoryId) => {
  activeCategory.value = categoryId;
};
</script>

<template>
  <section class="recette-phare" id="menu">
    <div class="recette-container">
      <div class="section-header">
        <h2 class="section-title keriskedu">메뉴</h2>
        <p class="section-subtitle">Plats Phare</p>
      </div>

      <div class="category-tabs">
        <button
          v-for="category in categories"
          :key="category.id"
          :class="['tab-button', { active: activeCategory === category.id }]"
          @click="setCategory(category.id)"
        >
          <span class="tab-korean keriskedu">{{ category.korean }}</span>
          <span class="tab-label">{{ category.label }}</span>
        </button>
      </div>

      <div class="description">
        <p>Mes spécialités comprennent des <strong>"Buchim (crêpes aux légumes)"</strong> et des <strong>"Jeon (galettes aux légumineuses et kimchi)"</strong>. Et le <strong>"Ssambol"</strong>.</p>
        <p>Le Ssambol se compose de riz, 3 à 4 accompagnements et une salade. On peut les manger individuellement, ou mélanger tous les contenus et les manger ensemble, comme le bibimbap coréen.</p>
      </div>

      <ImageGrid :category="activeCategory" />
    </div>
  </section>
</template>

<style scoped>
.recette-phare {
  background-color: var(--color-bg-white);
}

.recette-container {
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 0 var(--container-padding);
}

.section-header {
  text-align: center;
  margin-bottom: var(--space-3xl);
}

.section-title {
  font-size: clamp(3rem, 6vw, 5rem);
  color: var(--color-primary);
  margin-bottom: var(--space-sm);
  line-height: 1;
}

.section-subtitle {
  font-size: var(--font-size-xl);
  color: var(--color-text-gray);
  font-weight: var(--font-weight-semibold);
}

.category-tabs {
  display: flex;
  justify-content: center;
  gap: var(--space-md);
  margin-bottom: var(--space-2xl);
  flex-wrap: wrap;
}

.tab-button {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-xs);
  padding: var(--space-md) var(--space-xl);
  background-color: var(--color-bg-cream);
  border: var(--border-width-medium) solid transparent;
  border-radius: var(--border-radius-full);
  cursor: pointer;
  transition: all var(--transition-base);
  font-family: var(--font-body);
}

.tab-button:hover {
  background-color: var(--color-primary-light);
  transform: translateY(-2px);
}

.tab-button.active {
  background-color: var(--color-primary);
  border-color: var(--color-accent);
}

.tab-korean {
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-bold);
  color: var(--color-text-dark);
}

.tab-label {
  font-size: var(--font-size-sm);
  color: var(--color-text-gray);
  font-weight: var(--font-weight-semibold);
}

.tab-button.active .tab-label {
  color: var(--color-text-dark);
}

.description {
  max-width: 800px;
  margin: 0 auto var(--space-3xl);
  text-align: center;
}

.description p {
  font-size: var(--font-size-md);
  color: var(--color-text-gray);
  line-height: var(--line-height-loose);
  margin-bottom: var(--space-md);
}

.description strong {
  color: var(--color-accent);
  font-weight: var(--font-weight-bold);
}

/* Mobile */
@media (max-width: 767px) {
  .category-tabs {
    gap: var(--space-sm);
  }

  .tab-button {
    padding: var(--space-sm) var(--space-md);
  }

  .tab-korean {
    font-size: var(--font-size-md);
  }

  .tab-label {
    font-size: var(--font-size-xs);
  }
}
</style>
