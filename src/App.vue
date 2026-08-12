<script setup lang="ts">
import ArcVisual from './components/ArcVisual.vue'
import ContactSection from './components/ContactSection.vue'
import GamesSection from './components/GamesSection.vue'
import SiteFooter from './components/SiteFooter.vue'
import SiteHeader from './components/SiteHeader.vue'
import StudioSection from './components/StudioSection.vue'
</script>

<template>
  <SiteHeader />

  <main>
    <section
      class="hero"
      aria-labelledby="hero-title"
    >
      <div class="container hero__inner">
        <div class="hero__content">
          <img
            class="hero__logo"
            src="/PA_Logo_Horizontal.png"
            alt="PigeonArc"
            width="843"
            height="278"
          >
          <p class="eyebrow">
            Independent games &amp; software
          </p>
          <h1 id="hero-title">
            Small projects.<br>Sharp ideas.
          </h1>
          <p class="hero__copy">
            Games, software, and the occasional strange experiment.
          </p>
          <div
            class="hero__actions"
            aria-label="Explore PigeonArc"
          >
            <a
              class="button button--primary"
              href="#games"
            >View games</a>
            <a
              class="button button--secondary"
              href="#studio"
            >Studio</a>
          </div>
        </div>

        <ArcVisual />
      </div>
      <div
        class="hero__edge"
        aria-hidden="true"
      >
        Scroll to explore <span>↓</span>
      </div>
    </section>

    <GamesSection />
    <StudioSection />
    <ContactSection />
  </main>

  <SiteFooter />
</template>
