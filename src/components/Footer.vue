<template>
    <footer>
        <p>© 2026 SSAM Coree. Tous droits réservés.</p>
        <div class="socials">
          <a href="#">Instagram</a>
          <a href="#">whatsapp</a>
        </div>
        <a class="phone" href="tel:0600000000">06.00.00.00.00</a>
    </footer>
</template>

<style scoped>
    footer {
        padding: 1rem;
        text-align: center;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 1rem;
        background-color: #222;
        color: #fff;
    }
    .socials {
        display: flex;
        gap: 1rem;
    }
    .socials a {
        color: #fff;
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
