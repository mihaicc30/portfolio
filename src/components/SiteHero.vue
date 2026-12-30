<template>
  <section
    id="top"
    class="max-w-content mx-auto px-6 pt-20 pb-24 sm:pt-28 sm:pb-32 cursor-pointer">
    <p class="rise mono text-sm text-accent">// mihai culea — software engineer</p>

    <h1
      class="rise font-display font-semibold text-[clamp(2.2rem,6vw,3.75rem)] leading-[1.1] mt-5 max-w-[18ch]"
      style="animation-delay: 0.08s">
      Full-stack engineer.<br />
      I ship products and keep them running.
    </h1>

    <p
      class="rise text-lg text-inksoft mt-6 max-w-[52ch] leading-relaxed"
      style="animation-delay: 0.16s">
      Frontend, backend, and the infrastructure in between. A dozen shipped products in production, with a particular
      interest in point-of-sale systems and warehouse &amp; logistics platforms.
    </p>

    <div
      class="rise flex flex-wrap items-center gap-4 mt-9"
      style="animation-delay: 0.24s">
      <a
        href="#work"
        class="px-5 py-3 bg-ink text-paper rounded-sm text-sm font-medium hover:bg-accent transition-colors">
        View work
      </a>
      <a
        href="/assets/CV Mihai Culea.pdf"
        target="_blank"
        rel="noreferrer"
        class="px-5 py-3 border border-line rounded-sm text-sm font-medium hover:border-ink transition-colors">
        View CV
      </a>
      <a
        href="https://github.com/mihaicc30"
        target="_blank"
        rel="noreferrer"
        class="mono text-sm text-inksoft hover:text-ink transition-colors">
        github.com/mihaicc30
      </a>
    </div>
  </section>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({})
</script>
