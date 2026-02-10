<script setup>
</script>

<template>
  <nav>
    <img src="../assets/logo.svg" alt="Logo">

    <ul>
      <li><a href="#">Accueil</a></li>
      <li><a href="#">Epicerie</a></li>
      <li><a href="#">Services</a></li>
    </ul>

    <a class="phone" href="tel:0600000000">06.00.00.00.00</a>
  </nav>
</template>

<style scoped>
    nav {
       padding: 1rem;
       display: flex;
       justify-content: space-between;
       align-items: center;
       color: #222;
       border-bottom: 1px solid #222;
       position: sticky;
       top: 0;
       z-index: 100;
       background-color: #fff;
    }

    ul {
        display: flex;
        list-style: none;
        gap: 1rem;
    }

    li {
        margin: 0;
    }

    a {
        text-decoration: none;
        color: #222;
    }

    .phone {
        color: #fff;
        background-color: #222;
        padding: 0.5rem 1rem;
        border-radius: .5rem;
        transition: all .3s ease;
        border: 1px solid transparent;
    }

    .phone:hover {
        background-color: #fff;
        cursor: pointer;
        color: #222;
        border: 1px solid #222;
        transition: all .3s ease;
    }
</style>
