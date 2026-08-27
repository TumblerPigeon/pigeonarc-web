<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const links = [
  { label: 'Games', href: '#games' },
  { label: 'Studio', href: '#studio' },
  { label: 'Contact', href: '#contact' },
]

const isScrolled = ref(false)

const updateHeader = () => {
  isScrolled.value = window.scrollY > 24
}

onMounted(() => {
  updateHeader()
  window.addEventListener('scroll', updateHeader, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', updateHeader)
})
</script>

<template>
  <header
    class="site-header"
    :class="{ 'site-header--scrolled': isScrolled }"
  >
    <nav
      class="container site-header__inner"
      aria-label="Main navigation"
    >
      <a
        class="site-header__brand"
        href="#top"
        aria-label="PigeonArc home"
      >
        <img
          src="/PA_Logo_Symbol.png"
          alt=""
          width="440"
          height="300"
        >
      </a>

      <div class="site-header__links">
        <a
          v-for="link in links"
          :key="link.href"
          :href="link.href"
        >
          <span>{{ link.label }}</span>
          <i aria-hidden="true" />
        </a>
      </div>
    </nav>
  </header>
</template>
