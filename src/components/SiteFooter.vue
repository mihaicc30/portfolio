<template>
  <footer class="border-t border-line">
    <div
      class="max-w-content mx-auto px-6 py-8 flex flex-col sm:flex-row items-center justify-between gap-4 mono text-xs text-inksoft">
      <p>© {{ year }} Mihai Culea</p>
      <div class="flex gap-6">
        <a
          href="https://github.com/mihaicc30"
          target="_blank"
          rel="noreferrer"
          class="hover:text-ink transition-colors">
          GitHub
        </a>
        <a
          href="https://www.linkedin.com/in/mihai-culea-614747227/"
          target="_blank"
          rel="noreferrer"
          class="hover:text-ink transition-colors">
          LinkedIn
        </a>
      </div>
    </div>
  </footer>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  data() {
    return {
      year: new Date().getFullYear(),
    }
  },
})
</script>
