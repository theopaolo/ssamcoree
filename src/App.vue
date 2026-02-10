<script setup>
import Contact from './components/Contact.vue';
import Footer from './components/Footer.vue';
import Hero from './components/Hero.vue';
import Navbar from './components/Navbar.vue';
import Philosophie from './components/Philosophie.vue';
import RecettePhare from './components/RecettePhare.vue';
</script>

<template>
  <div id="app">
    <a href="#main-content" class="skip-to-main">Aller au contenu principal</a>
    <Navbar />
    <main id="main-content">
      <Hero />
      <Philosophie />
      <RecettePhare />
      <Contact />
    </main>
    <Footer />
  </div>
</template>

<style scoped>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
  scroll-margin-top: 80px;
}
</style>
