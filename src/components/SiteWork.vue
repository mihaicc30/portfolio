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
        class="flex flex-col bg-surface rounded-sm overflow-hidden"
        :class="
          project.featured ? 'featured sm:col-span-2 lg:col-span-3 border-2 border-accent' : 'border border-line'
        ">
        <div
          v-if="project.featured"
          class="flex items-center gap-2 px-5 py-2 bg-accent text-paper mono text-xs uppercase tracking-wider">
          <svg
            width="12"
            height="12"
            viewBox="0 0 24 24"
            fill="currentColor"
            aria-hidden="true">
            <path d="M12 2l2.9 6.9 7.1.6-5.4 4.7 1.6 7.3L12 17.8 5.8 21.5l1.6-7.3L2 9.5l7.1-.6z" />
          </svg>
          Flagship project
        </div>

        <div :class="project.featured ? 'flex flex-col lg:flex-row flex-1' : 'contents'">
          <button
            type="button"
            class="group relative block w-full border-line cursor-zoom-in overflow-hidden"
            :class="
              project.featured
                ? 'bg-white p-3 aspect-[4/3] min-h-64 sm:aspect-auto sm:h-96 lg:h-auto lg:min-h-[420px] lg:w-3/5 border-b lg:border-b-0 lg:border-r'
                : 'h-40 border-b'
            "
            :aria-label="`Enlarge ${project.name} screenshot`"
            @click="open(project)">
            <img
              :src="project.img"
              :alt="`${project.name} screenshot`"
              :loading="project.featured ? 'eager' : 'lazy'"
              class="w-full h-full transition-transform duration-300 group-hover:scale-[1.02]"
              :class="project.featured ? 'object-contain' : 'object-cover object-top'" />
            <span
              class="absolute bottom-2 right-2 mono text-[11px] px-2 py-1 rounded-sm bg-ink/80 text-paper opacity-0 group-hover:opacity-100 group-focus-visible:opacity-100 transition-opacity">
              enlarge ⤢
            </span>
          </button>

          <div
            class="flex flex-col flex-1"
            :class="project.featured ? 'p-4 sm:p-5 lg:p-7' : 'p-5'">
            <h3
              class="font-display font-semibold"
              :class="project.featured ? 'text-xl sm:text-2xl' : 'text-lg'">
              {{ project.name }}
            </h3>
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
        </div>
      </article>
    </div>

    <dialog
      ref="lightbox"
      class="lightbox"
      :aria-label="viewing ? `${viewing.name} screenshot` : undefined"
      @click.self="close">
      <figure
        v-if="viewing"
        class="m-0 flex flex-col items-center">
        <img
          :src="viewing.img"
          :alt="`${viewing.name} screenshot`"
          class="lightbox-img rounded-sm bg-white shadow-2xl"
          :style="{ '--ratio': ratio }"
          @load="onLoad" />
        <figcaption class="w-full flex items-center justify-between gap-4 h-10 mono text-xs text-paper">
          <span>{{ viewing.name }}</span>
          <button
            type="button"
            class="px-2 py-1 rounded-sm hover:bg-paper/15 transition-colors cursor-pointer"
            @click="close">
            close ✕
          </button>
        </figcaption>
      </figure>
    </dialog>
  </section>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import projects, { type Project } from '@/projects'
import techIcons from '@/techIcons'

export default defineComponent({
  data() {
    return {
      projects,
      techIcons,
      viewing: null as Project | null,
      /** Width / height of the image in the lightbox, read once it loads. */
      ratio: 16 / 10,
    }
  },
  methods: {
    open(project: Project) {
      this.viewing = project
      ;(this.$refs.lightbox as HTMLDialogElement).showModal()
    },
    onLoad(e: Event) {
      const img = e.target as HTMLImageElement
      this.ratio = img.naturalWidth / img.naturalHeight
    },
    close() {
      ;(this.$refs.lightbox as HTMLDialogElement).close()
    },
  },
})
</script>

<style scoped>
.featured {
  box-shadow: 0 12px 32px -12px color-mix(in srgb, var(--accent) 45%, transparent);
}

/* Native dialog: Esc, focus and the backdrop come with it. Clicks on the backdrop land on the dialog itself. */
.lightbox {
  padding: 0;
  border: 0;
  margin: auto;
  max-width: none;
  max-height: none;
  background: transparent;
  opacity: 0;
  transform: scale(0.96);
  transition:
    opacity 0.2s ease,
    transform 0.25s cubic-bezier(0.16, 1, 0.3, 1),
    overlay 0.25s allow-discrete,
    display 0.25s allow-discrete;
}
.lightbox[open] {
  opacity: 1;
  transform: none;
}
.lightbox::backdrop {
  background: rgb(20 23 26 / 0);
  backdrop-filter: blur(0);
  transition:
    background 0.25s ease,
    backdrop-filter 0.25s ease,
    overlay 0.25s allow-discrete,
    display 0.25s allow-discrete;
}
.lightbox[open]::backdrop {
  background: rgb(20 23 26 / 0.8);
  backdrop-filter: blur(4px);
}
@starting-style {
  .lightbox[open] {
    opacity: 0;
    transform: scale(0.96);
  }
  .lightbox[open]::backdrop {
    background: rgb(20 23 26 / 0);
    backdrop-filter: blur(0);
  }
}
/* As big as fits: the full width, or the full height minus the caption (2.5rem) and edges (1.5rem), whichever is smaller. */
.lightbox-img {
  width: min(calc(100vw - 1.5rem), calc((100dvh - 4rem) * var(--ratio)));
  aspect-ratio: var(--ratio);
  height: auto;
}

@media (prefers-reduced-motion: reduce) {
  .lightbox,
  .lightbox[open] {
    transform: none;
  }
}
</style>
