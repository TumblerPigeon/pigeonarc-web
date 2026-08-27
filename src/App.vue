<script setup lang="ts">
import { onBeforeUnmount, onMounted } from 'vue'
import ArcScene from './components/ArcScene.vue'
import ContactSection from './components/ContactSection.vue'
import GamesSection from './components/GamesSection.vue'
import SiteFooter from './components/SiteFooter.vue'
import SiteHeader from './components/SiteHeader.vue'
import StudioSection from './components/StudioSection.vue'

let revealObserver: IntersectionObserver | undefined

const revealFrames = {
  mask: [
    { opacity: 0.55, clipPath: 'inset(0 0 28% 0)', transform: 'translateY(0.8rem)' },
    { opacity: 1, clipPath: 'inset(0)', transform: 'translateY(0)' },
  ],
  visual: [
    { opacity: 0.68, clipPath: 'inset(0 20% 0 0)', transform: 'translateX(-0.7rem)' },
    { opacity: 1, clipPath: 'inset(0)', transform: 'translateX(0)' },
  ],
  studio: [
    { opacity: 0.6, transform: 'translateY(0.55rem)' },
    { opacity: 1, transform: 'translateY(0)' },
  ],
}

onMounted(() => {
  const revealElements = Array.from(document.querySelectorAll<HTMLElement>('[data-reveal]'))
  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

  if (reducedMotion || !('IntersectionObserver' in window)) return

  revealObserver = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) return

      const element = entry.target as HTMLElement
      const revealType = element.dataset.reveal as keyof typeof revealFrames
      element.animate(revealFrames[revealType] ?? revealFrames.mask, {
        duration: revealType === 'visual' ? 760 : 560,
        easing: 'cubic-bezier(0.2, 0.8, 0.2, 1)',
      })
      revealObserver?.unobserve(element)
    })
  }, {
    rootMargin: '0px 0px -3% 0px',
    threshold: 0.01,
  })

  revealElements.forEach((element) => revealObserver?.observe(element))
})

onBeforeUnmount(() => {
  revealObserver?.disconnect()
})
</script>

<template>
  <SiteHeader />

  <main>
    <section
      id="top"
      class="hero"
      aria-labelledby="hero-title"
    >
      <div
        class="hero__atmosphere"
        aria-hidden="true"
      />
      <div class="container hero__inner">
        <div class="hero__content">
          <p class="eyebrow hero__eyebrow">
            Independent games &amp; software
          </p>
          <h1 id="hero-title">
            <span>Small projects.</span>
            <span>Sharp ideas.</span>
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
            >
              <span>View games</span>
              <i aria-hidden="true" />
            </a>
            <a
              class="button button--secondary"
              href="#studio"
            >
              <span>Studio</span>
              <i aria-hidden="true" />
            </a>
          </div>
        </div>

        <ArcScene />
      </div>
      <div
        class="hero__rail"
        aria-hidden="true"
      >
        <span />
        <span />
        <span />
      </div>
    </section>

    <GamesSection />
    <StudioSection />
    <ContactSection />
  </main>

  <SiteFooter />
</template>
