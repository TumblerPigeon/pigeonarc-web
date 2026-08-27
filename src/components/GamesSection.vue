<script setup lang="ts">
const featuredArtwork = '/Wallpaper_Cursed_Counter.png'
</script>

<template>
  <section
    id="games"
    class="section games"
    aria-labelledby="games-title"
  >
    <div
      class="games__field"
      aria-hidden="true"
    />
    <div class="container games__inner">
      <header
        class="section-heading section-heading--dark"
        data-reveal="mask"
      >
        <h2 id="games-title">
          Games
        </h2>
        <span aria-hidden="true" />
      </header>

      <article class="featured-game">
        <div
          class="featured-game__art"
          data-reveal="visual"
        >
          <img
            :src="featuredArtwork"
            alt=""
            width="1600"
            height="900"
          >
          <div
            class="featured-game__image-shade"
            aria-hidden="true"
          />
          <div
            class="featured-game__fragments"
            aria-hidden="true"
          >
            <i />
            <i />
            <i />
            <i />
          </div>
        </div>

        <div
          class="featured-game__details"
          data-reveal="mask"
        >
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
      class="games-transition"
      aria-hidden="true"
    >
      <span />
      <span />
      <span />
      <span />
      <span />
    </div>
  </section>
</template>
