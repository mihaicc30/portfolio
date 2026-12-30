<template>
  <BackgroundShapes />
  <SiteHeader />
  <main>
    <SiteHero />
    <SiteAbout />
    <SiteWork />
    <SiteContact />
  </main>
  <SiteFooter />
  <MouseTrail />
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import SiteHeader from './components/SiteHeader.vue'
import SiteHero from './components/SiteHero.vue'
import SiteAbout from './components/SiteAbout.vue'
import SiteWork from './components/SiteWork.vue'
import SiteContact from './components/SiteContact.vue'
import SiteFooter from './components/SiteFooter.vue'
import MouseTrail from './components/MouseTrail.vue'
import BackgroundShapes from './components/BackgroundShapes.vue'

export default defineComponent({
  components: {
    SiteHeader,
    SiteHero,
    SiteAbout,
    SiteWork,
    SiteContact,
    SiteFooter,
    MouseTrail,
    BackgroundShapes,
  },
})
</script>
