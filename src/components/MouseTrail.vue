<template>
  <canvas
    ref="canvas"
    class="fixed inset-0 z-[60] pointer-events-none"
    aria-hidden="true" />
</template>

<script lang="ts">
import { defineComponent, markRaw } from 'vue'

/**
 * Dots added per second while the cursor moves. A rate, not one per mousemove event: browsers send events at
 * different rates (refresh rate, load, DevTools open), which made the trail fuller or thinner.
 */
const DOTS_PER_SECOND = 120
/** Speeds and fading below are per frame at 60fps, scaled to the real frame time, so any refresh rate looks the same. */
const FRAME = 1000 / 60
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
      /** Last cursor position the heading was measured from. */
      last: null as { x: number; y: number } | null,
      /** Smoothed direction the cursor is heading, as a unit vector. 0,0 until it has moved. */
      headingX: 0,
      headingY: 0,
      /** When dots were last added, and where the cursor was then. */
      lastSpawn: 0,
      spawnFrom: null as { x: number; y: number } | null,
      lastTime: 0,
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
    document.addEventListener('mouseleave', this.onLeave)
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.resize)
    window.removeEventListener('mousemove', this.onMove)
    document.removeEventListener('mouseleave', this.onLeave)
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
      const x = e.clientX
      const y = e.clientY
      // Chrome also fires mousemove when the page changes under a still cursor (scroll, layout). Not a move: skip.
      if (this.spawnFrom && x === this.spawnFrom.x && y === this.spawnFrom.y) return
      const now = performance.now()
      this.track(x, y)

      const interval = 1000 / DOTS_PER_SECOND
      // After a pause, add one straight away rather than a burst for the whole gap.
      if (now - this.lastSpawn > 100 || !this.spawnFrom) {
        this.lastSpawn = now - interval
        this.spawnFrom = { x, y }
      }
      const count = Math.min(6, Math.floor((now - this.lastSpawn) / interval))
      if (count) {
        this.lastSpawn += count * interval
        // Spread them along the path since the last ones.
        const from = this.spawnFrom
        for (let i = 1; i <= count; i++)
          this.spawn(from.x + ((x - from.x) * i) / count, from.y + ((y - from.y) * i) / count)
        this.spawnFrom = { x, y }
      }

      // The loop stops when every dot has faded, so restart it.
      if (!this.frame) {
        this.lastTime = performance.now()
        this.frame = requestAnimationFrame(this.animate)
      }
    },
    spawn(x: number, y: number) {
      // Opposite the cursor's heading. Random until it has one.
      const heading = this.headingX || this.headingY
      const back = heading ? Math.atan2(-this.headingY, -this.headingX) : Math.random() * Math.PI * 2
      const angle = back + ((Math.random() * 2 - 1) * CONE * Math.PI) / 180
      const speed = (0.4 + Math.random() * 0.6) * SPREAD
      this.dots.push({
        x,
        y,
        originX: x,
        originY: y,
        size: Math.random() * 2 + 0.1,
        speedX: Math.cos(angle) * speed,
        speedY: Math.sin(angle) * speed,
        alpha: 0,
      })
    },
    /**
     * Heading from the cursor's own positions, not e.movementX/Y: Chromium browsers on Windows with display scaling
     * report those scaled wrong, jittering, or as one big jump on the first move after load.
     */
    track(x: number, y: number) {
      if (!this.last) {
        this.last = { x, y }
        return
      }
      const dx = x - this.last.x
      const dy = y - this.last.y
      const distance = Math.hypot(dx, dy)
      // Ignore sub-pixel jitter. Keep the old position, so slow moves still add up.
      if (distance < 3) return
      this.last = { x, y }
      // Blend with the previous heading, so one odd event doesn't swing the trail.
      const hx = this.headingX * 0.6 + (dx / distance) * 0.4
      const hy = this.headingY * 0.6 + (dy / distance) * 0.4
      const length = Math.hypot(hx, hy) || 1
      this.headingX = hx / length
      this.headingY = hy / length
    },
    /** Cursor left the window: forget where it was, so coming back in doesn't count as one long move. */
    onLeave() {
      this.last = null
    },
    animate(now: number) {
      const ctx = this.ctx!
      const dots = this.dots
      // Frames passed at 60fps. Capped, so a stalled tab doesn't jump the dots.
      const step = Math.min(now - this.lastTime, 50) / FRAME
      this.lastTime = now
      ctx.clearRect(0, 0, innerWidth, innerHeight)
      ctx.fillStyle = this.color
      ctx.strokeStyle = this.color

      for (const d of dots) {
        d.x += d.speedX * step
        d.y += d.speedY * step
        if (d.size > 0.1) d.size -= 0.03 * step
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
