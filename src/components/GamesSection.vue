<script setup lang="ts">
const featuredArtwork = '/Wallpaper_Cursed_Counter.png'
</script>

<template>
  <section
    id="games"
    class="section games"
    aria-labelledby="games-title"
  >
    <div class="container">
      <div class="section-heading">
        <h2 id="games-title">
          Games
        </h2>
      </div>

      <article class="featured-game">
        <div class="featured-game__art">
          <img
            :src="featuredArtwork"
            alt=""
            width="1600"
            height="900"
          >
        </div>

        <div class="featured-game__details">
          <div>
            <h3>Cursed<br>Counter</h3>
            <p class="featured-game__description">
              Cursed Counter is a supernatural shop game about buying
              suspicious antiques, figuring out what’s wrong with them, and
              selling them before they ruin your business. Every cursed item
              is a risk, a problem, and sometimes a very questionable
              investment opportunity.
            </p>
          </div>
          <p class="status">
            <span aria-hidden="true" />Coming soon
          </p>
        </div>
      </article>
    </div>
    <div
      class="ambient-shape ambient-shape--games"
      aria-hidden="true"
    />
  </section>
</template>
