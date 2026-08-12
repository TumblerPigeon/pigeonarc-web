<script setup lang="ts">
const featuredArtwork = '/cursed-counter-artwork.png'
</script>

<template>
  <section
    id="games"
    class="section games"
    aria-labelledby="games-title"
  >
    <div class="container">
      <div class="section-heading section-heading--pixels">
        <p class="eyebrow">
          Selected work
        </p>
        <h2 id="games-title">
          Games
        </h2>
        <span
          class="heading-pixels"
          aria-hidden="true"
        ><i /><i /><i /></span>
      </div>

      <article class="featured-game">
        <div class="featured-game__art">
          <img
            :src="featuredArtwork"
            alt=""
            width="1600"
            height="900"
          >
          <div
            class="featured-game__index"
            aria-hidden="true"
          >
            01
          </div>
        </div>

        <div class="featured-game__details">
          <div>
            <p class="featured-game__number">
              Project 01
            </p>
            <h3>Cursed<br>Counter</h3>
          </div>
          <p class="status">
            <span aria-hidden="true" />Coming soon
          </p>
        </div>
      </article>
    </div>
  </section>
</template>
