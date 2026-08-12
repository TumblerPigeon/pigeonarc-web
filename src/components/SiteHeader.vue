<script setup lang="ts">
const links = [
  { label: 'Games', href: '#games' },
  { label: 'Studio', href: '#studio' },
  { label: 'Contact', href: '#contact' },
]
</script>

<template>
  <header
    id="top"
    class="site-header"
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
          {{ link.label }}
        </a>
      </div>
    </nav>
  </header>
</template>
