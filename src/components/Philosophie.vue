<script setup>
</script>

<template>
    <section>
        <article>
            <h2>Philosophie de la cuisine Coréenne</h2>
            <p>Tout comme ma grand-mère m'a appris, je pense que il faut faire attention à la nourriture qui m’entoure. Je crois que la cuisine coréenne commence chez nous, là où nous vivons.</p>
            <p>Je souhaite donc élaborer des sauces coréennes fermentées à partir d'ingrédients locaux (pâte de soja et sauce soja à base de fougères, de champignons et de lentilles, sirop de riz et pâte de piments). Je crois qu'il s'agit d'un acte de renaissance de la terre et que c'est aussi la valeur et la philosophie de la cuisine coréenne.</p>
            <p>Je me rappelle ces valeurs à chaque fois et cuisine en pensant à l'importance des ingrédients et de la nature qui m'entoure.</p>
        </article>
        <article class="images">
           <img src="../assets/food/food.png" alt="food png la cuisine Coréenne">
           <img src="../assets/food/food.png" alt="food png la cuisine Coréenne">
           <img src="../assets/food/food.png" alt="food png la cuisine Coréenne">
         </article>
    </section>
</template>

<style scoped>
    section {
        display: flex;
        flex-direction: column;
        gap: 1rem;
        max-width: 920px;
        margin: 0 auto;
    }

    article {
        height: 100%;
    }

    .images {
        display: flex;
        gap: 1rem;
        height: 50vh;
        overflow: scroll;
    }

    .images img {
        width: 100%;
        height: auto;
    }
</style>
