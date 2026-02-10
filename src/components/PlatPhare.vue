<script setup>
import ImageGrid from './ImageGrid.vue';
</script>

<template>
    <section>
        <article>
            <h2>Plat Phare</h2>
            <p>Mes spécialités comprennent des "Buchim(crêpes aux légumes)" et des "Jeon(galettes aux  légumineuses et kimchi)". Et le "Ssambol".</p>
            <p>Le Ssambol se compose de riz, 3 à 4 accompagnements et une salade. On peut les manger individuellement, ou mélanger tous les contenus et les manger ensemble, comme le bibimbap coréen.</p>
          </article>
        <ImageGrid />
    </section>
</template>

<style scoped>
    section {
        display: flex;
        gap: 1rem;
        max-width: 920px;
        margin: 0 auto;
        margin-top: 2rem;
    }
</style>
