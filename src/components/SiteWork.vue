<template>
  <section
    id="work"
    class="max-w-content mx-auto px-6 py-24 border-t border-line">
    <p class="mono text-sm text-accent">// work</p>
    <h2 class="font-display font-semibold text-3xl mt-4">Selected projects</h2>

    <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 mt-12">
      <article
        v-for="project in projects"
        :key="project.name"
        class="flex flex-col bg-surface border border-line rounded-sm overflow-hidden">
        <img
          :src="project.img"
          :alt="`${project.name} screenshot`"
          loading="lazy"
          class="w-full h-40 object-cover object-top border-b border-line" />

        <div class="flex flex-col flex-1 p-5">
          <h3 class="font-display font-semibold text-lg">{{ project.name }}</h3>
          <p class="text-sm text-inksoft mt-2 leading-relaxed">{{ project.description }}</p>

          <div class="flex flex-wrap gap-1.5 mt-4">
            <span
              v-for="tech in project.stack"
              :key="tech"
              class="flex items-center gap-1.5 mono text-[11px] px-2 py-1 rounded-sm bg-accenttint text-accent">
              <img
                v-if="techIcons[tech]"
                :src="techIcons[tech]"
                alt=""
                class="w-3.5 h-3.5 object-contain" />
              {{ tech }}
            </span>
          </div>

          <ul
            v-if="project.links?.length"
            class="mt-auto pt-5 space-y-2">
            <li
              v-for="link in project.links.filter(l => l.url)"
              :key="link.url"
              class="text-xs">
              <a
                :href="link.url"
                target="_blank"
                rel="noreferrer"
                class="mono text-ink hover:text-accent transition-colors">
                {{ link.label }} ↗
              </a>
              <a
                :href="link.url"
                target="_blank"
                rel="noreferrer"
                class="mono block text-[11px] text-inksoft break-all hover:text-accent transition-colors">
                {{ link.url.replace(/^https?:\/\//, '') }}
              </a>
              <p
                v-if="link.description"
                class="text-inksoft mt-0.5">
                {{ link.description }}
              </p>
            </li>
          </ul>
        </div>
      </article>
    </div>
  </section>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import projects from '@/projects'
import techIcons from '@/techIcons'

export default defineComponent({
  data() {
    return {
      projects,
      techIcons,
    }
  },
})
</script>
