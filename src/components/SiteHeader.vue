<template>
  <header class="sticky top-0 z-50 border-b border-line bg-paper/90 backdrop-blur">
    <div class="max-w-content mx-auto flex items-center justify-between px-6 py-4">
      <a
        href="#top"
        class="mono text-sm text-inksoft">
        mihai@dev<span class="text-accent">:~$</span>
      </a>

      <nav class="hidden sm:flex items-center gap-8 mono text-sm">
        <a
          v-for="link in links"
          :key="link.href"
          :href="link.href"
          :target="link.external ? '_blank' : undefined"
          :rel="link.external ? 'noreferrer' : undefined"
          class="text-inksoft hover:text-ink transition-colors">
          ~/{{ link.label }}
        </a>
      </nav>

      <button
        class="sm:hidden mono text-sm text-inksoft cursor-pointer"
        :aria-expanded="open"
        aria-label="Toggle menu"
        @click="open = !open">
        {{ open ? 'close' : 'menu' }}
      </button>
    </div>

    <nav
      v-if="open"
      class="sm:hidden flex flex-col gap-1 px-6 pb-4 mono text-sm">
      <a
        v-for="link in links"
        :key="link.href"
        :href="link.href"
        :target="link.external ? '_blank' : undefined"
        :rel="link.external ? 'noreferrer' : undefined"
        class="py-2 text-inksoft hover:text-ink transition-colors"
        @click="open = false">
        ~/{{ link.label }}
      </a>
    </nav>
  </header>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  data() {
    return {
      open: false,
      links: [
        { href: '#about', label: 'about' },
        { href: '#work', label: 'work' },
        { href: '#contact', label: 'contact' },
        { href: '/assets/CV Mihai Culea.pdf', label: 'cv', external: true },
      ],
    }
  },
})
</script>
