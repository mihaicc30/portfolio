<template>
  <canvas
    ref="canvas"
    class="fixed inset-0 z-[60] pointer-events-none"
    aria-hidden="true" />
</template>

<script lang="ts">
import { defineComponent, markRaw } from 'vue'

/** Dots added per mouse move. */
const PER_MOVE = 1
/** Fastest a dot drifts, in px per frame. */
const SPREAD = 2.5
/** Dots drift away from the way the cursor is heading, fanned out within this angle either side, in degrees. */
const CONE = 40
/** How far apart two dots can be and still be linked, in px. */
const LINK_DISTANCE = 90
/** Dots start invisible and reach full opacity once they've drifted this far, in px. */
const FADE_IN_DISTANCE = 60
/** Opacity once fully faded in. */
const OPACITY = 0.8

interface Particle {
  x: number
  y: number
  /** Where it spawned, to measure how far it has spread. */
  originX: number
  originY: number
  size: number
  speedX: number
  speedY: number
  alpha: number
}

/** Particle trail behind the cursor, from https://codepen.io/mihaicc30/pen/KKyQqvy. Mouse only, off for reduced motion. */
export default defineComponent({
  data() {
    return {
      // markRaw: Vue must not wrap these in proxies. A proxied canvas context throws, and the dots change every frame.
      ctx: null as CanvasRenderingContext2D | null,
      dots: markRaw([] as Particle[]),
      color: '',
      frame: 0,
    }
  },
  mounted() {
    if (!matchMedia('(pointer: fine)').matches || matchMedia('(prefers-reduced-motion: reduce)').matches) return
    const ctx = (this.$refs.canvas as HTMLCanvasElement).getContext('2d')
    if (!ctx) return
    this.ctx = markRaw(ctx)
    this.color = getComputedStyle(document.documentElement).getPropertyValue('--accent').trim()
    this.resize()
    window.addEventListener('resize', this.resize)
    window.addEventListener('mousemove', this.onMove)
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.resize)
    window.removeEventListener('mousemove', this.onMove)
    cancelAnimationFrame(this.frame)
  },
  methods: {
    resize() {
      const canvas = this.$refs.canvas as HTMLCanvasElement
      const dpr = window.devicePixelRatio || 1
      canvas.width = innerWidth * dpr
      canvas.height = innerHeight * dpr
      canvas.style.width = `${innerWidth}px`
      canvas.style.height = `${innerHeight}px`
      this.ctx!.setTransform(dpr, 0, 0, dpr, 0, 0)
    },
    onMove(e: MouseEvent) {
      // Opposite the cursor's heading. Random when it hasn't moved yet (first event).
      const moving = e.movementX || e.movementY
      const back = moving ? Math.atan2(-e.movementY, -e.movementX) : Math.random() * Math.PI * 2
      for (let i = 0; i < PER_MOVE; i++) {
        const angle = back + ((Math.random() * 2 - 1) * CONE * Math.PI) / 180
        const speed = (0.4 + Math.random() * 0.6) * SPREAD
        this.dots.push({
          x: e.clientX,
          y: e.clientY,
          originX: e.clientX,
          originY: e.clientY,
          size: Math.random() * 2 + 0.1,
          speedX: Math.cos(angle) * speed,
          speedY: Math.sin(angle) * speed,
          alpha: 0,
        })
      }
      // The loop stops when every dot has faded, so restart it.
      if (!this.frame) this.frame = requestAnimationFrame(this.animate)
    },
    animate() {
      const ctx = this.ctx!
      const dots = this.dots
      ctx.clearRect(0, 0, innerWidth, innerHeight)
      ctx.fillStyle = this.color
      ctx.strokeStyle = this.color

      for (const d of dots) {
        d.x += d.speedX
        d.y += d.speedY
        if (d.size > 0.1) d.size -= 0.03
        const spread = Math.hypot(d.x - d.originX, d.y - d.originY)
        d.alpha = Math.min(spread / FADE_IN_DISTANCE, 1) * OPACITY
      }

      for (let i = 0; i < dots.length; i++) {
        const a = dots[i]
        ctx.globalAlpha = a.alpha
        ctx.beginPath()
        ctx.arc(a.x, a.y, a.size, 0, Math.PI * 2)
        ctx.fill()

        for (let j = i; j < dots.length; j++) {
          const dx = a.x - dots[j].x
          const dy = a.y - dots[j].y
          if (dx * dx + dy * dy < LINK_DISTANCE * LINK_DISTANCE) {
            ctx.globalAlpha = Math.min(a.alpha, dots[j].alpha)
            ctx.beginPath()
            ctx.lineWidth = a.size / 10
            ctx.moveTo(a.x, a.y)
            ctx.lineTo(dots[j].x, dots[j].y)
            ctx.stroke()
          }
        }

        if (a.size <= 0.3) {
          dots.splice(i, 1)
          i--
        }
      }

      this.frame = dots.length ? requestAnimationFrame(this.animate) : 0
    },
  },
})
</script>
