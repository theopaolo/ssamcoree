
<template>
  <div class="image-grid">
    <img src="../assets/food/food.png" alt="food png la cuisine Coréenne">
    <img src="../assets/food/food.png" alt="food png la cuisine Coréenne">
    <img src="../assets/food/food.png" alt="food png la cuisine Coréenne">
    <img src="../assets/food/food.png" alt="food png la cuisine Coréenne">
  </div>
</template>

<style scoped>
    .image-grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 1rem;
    }

    .image-grid img {
        width: 100%;
        height: auto;
    }
</style>
