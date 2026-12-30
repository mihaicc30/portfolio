<template>
  <div
    ref="layer"
    class="absolute inset-0 -z-10 overflow-hidden pointer-events-none"
    aria-hidden="true">
    <!-- Hero: placed in vh, so they sit in the first screen whatever the page height. -->
    <div class="s-shape s-glow s-glow-a" />
    <div class="s-shape s-glow s-glow-b" />
    <div class="s-shape s-dots s-dots-a" />
    <svg
      class="s-shape s-morph s-morph-a"
      data-phase="2"
      viewBox="0 0 100 100">
      <path />
    </svg>
    <svg
      class="s-shape s-morph s-morph-b"
      data-phase="1"
      viewBox="0 0 100 100">
      <path />
    </svg>
    <svg
      class="s-shape s-morph s-morph-c"
      data-phase="0"
      viewBox="0 0 100 100">
      <path />
    </svg>
    <svg
      class="s-shape s-plus s-plus-a"
      viewBox="0 0 20 20">
      <path d="M10 2v16M2 10h16" />
    </svg>
    <svg
      class="s-shape s-plus s-plus-b"
      viewBox="0 0 20 20">
      <path d="M10 2v16M2 10h16" />
    </svg>

    <!-- Further down: placed in % of the page height. -->
    <div class="s-shape s-glow s-glow-c" />
    <svg
      class="s-shape s-morph s-morph-d"
      data-phase="2"
      viewBox="0 0 100 100">
      <path />
    </svg>
    <svg
      class="s-shape s-plus s-plus-c"
      viewBox="0 0 20 20">
      <path d="M10 2v16M2 10h16" />
    </svg>
    <div class="s-shape s-dots s-dots-b" />
    <svg
      class="s-shape s-morph s-morph-e"
      data-phase="1"
      viewBox="0 0 100 100">
      <path />
    </svg>
    <div class="s-shape s-glow s-glow-d" />
    <svg
      class="s-shape s-morph s-morph-f"
      data-phase="0"
      viewBox="0 0 100 100">
      <path />
    </svg>
    <svg
      class="s-shape s-plus s-plus-d"
      viewBox="0 0 20 20">
      <path d="M10 2v16M2 10h16" />
    </svg>
  </div>
</template>

<script lang="ts">
import { defineComponent, markRaw } from 'vue'

type Point = [number, number]

/** Px of scroll for one step of the morph: triangle to square, square to circle, circle to triangle. */
const MORPH_DISTANCE = 600
/** Points per outline. Every shape uses the same count, starting from the top and going clockwise, so they morph smoothly. */
const POINTS = 60

/** POINTS points evenly spaced along a closed polygon, starting at its first corner. */
function sample(corners: Point[]): Point[] {
  const edges = corners.map((p, i) => [p, corners[(i + 1) % corners.length]] as const)
  const lengths = edges.map(([a, b]) => Math.hypot(b[0] - a[0], b[1] - a[1]))
  const total = lengths.reduce((s, l) => s + l, 0)
  const out: Point[] = []
  let edge = 0
  let start = 0
  for (let i = 0; i < POINTS; i++) {
    const at = (total * i) / POINTS
    while (at > start + lengths[edge]) start += lengths[edge++]
    const [a, b] = edges[edge]
    const t = (at - start) / lengths[edge]
    out.push([a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t])
  }
  return out
}

/** Equilateral, its centre lowered so it sits balanced in the 100x100 box. */
const TRIANGLE = sample(
  [-90, 30, 150].map(deg => {
    const r = (deg * Math.PI) / 180
    return [50 + Math.cos(r) * 50, 60 + Math.sin(r) * 50] as Point
  }),
)
/** Starts mid top edge, to line up with the others' top point. */
const SQUARE = sample([
  [50, 8],
  [92, 8],
  [92, 92],
  [8, 92],
  [8, 8],
])
const CIRCLE: Point[] = Array.from({ length: POINTS }, (_, i) => {
  const r = -Math.PI / 2 + (Math.PI * 2 * i) / POINTS
  return [50 + Math.cos(r) * 46, 50 + Math.sin(r) * 46]
})
const CYCLE = [TRIANGLE, SQUARE, CIRCLE]

/** Outline at a point in the cycle: 0 triangle, 1 square, 2 circle, 3 back to triangle. */
function outline(progress: number): string {
  const step = Math.floor(progress) % 3
  const t = progress - Math.floor(progress)
  const ease = t * t * (3 - 2 * t)
  const from = CYCLE[step]
  const to = CYCLE[(step + 1) % 3]
  let d = ''
  for (let i = 0; i < POINTS; i++) {
    const x = from[i][0] + (to[i][0] - from[i][0]) * ease
    const y = from[i][1] + (to[i][1] - from[i][1]) * ease
    d += `${i ? 'L' : 'M'}${x.toFixed(1)} ${y.toFixed(1)}`
  }
  return d + 'Z'
}

/** Decorative shapes behind the whole page. As you scroll they drift (parallax), turn, and the outlines morph. */
export default defineComponent({
  data() {
    return {
      frame: 0,
      // markRaw: plain DOM references, Vue doesn't need to track them.
      shapes: markRaw([] as { el: HTMLElement; top: number }[]),
      morphs: markRaw([] as { path: SVGPathElement; phase: number }[]),
    }
  },
  mounted() {
    const layer = this.$refs.layer as HTMLElement
    this.morphs = markRaw(
      [...layer.querySelectorAll<HTMLElement>('.s-morph')].map(el => ({
        path: el.querySelector('path')!,
        phase: Number(el.dataset.phase),
      })),
    )
    this.drawOutlines(0)
    if (matchMedia('(prefers-reduced-motion: reduce)').matches) return
    this.measure()
    window.addEventListener('scroll', this.onScroll, { passive: true })
    window.addEventListener('resize', this.measure)
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.onScroll)
    window.removeEventListener('resize', this.measure)
    cancelAnimationFrame(this.frame)
  },
  methods: {
    /** Where each shape rests on the page. Not offsetTop: SVG elements don't have it. */
    measure() {
      const els = [...(this.$refs.layer as HTMLElement).querySelectorAll<HTMLElement>('.s-shape')]
      // Back to rest first, so the scroll offset isn't measured in.
      for (const el of els) el.style.setProperty('--offset', '0')
      this.shapes = markRaw(els.map(el => ({ el, top: el.getBoundingClientRect().top + scrollY })))
      this.update()
    },
    onScroll() {
      if (!this.frame) this.frame = requestAnimationFrame(this.update)
    },
    update() {
      this.frame = 0
      const y = scrollY
      const viewport = innerHeight
      for (const { el, top } of this.shapes) {
        // Scrolled since the shape came into view: 0 until then, so shapes further down start at their resting place.
        const offset = Math.max(0, y - Math.max(0, top - viewport))
        el.style.setProperty('--offset', String(offset))
      }
      this.drawOutlines(y)
    },
    drawOutlines(y: number) {
      for (const { path, phase } of this.morphs) path.setAttribute('d', outline(y / MORPH_DISTANCE + phase))
    },
  },
})
</script>

<style scoped>
/*
  Per shape: --depth is px moved down per px scrolled, so it lags behind the page and stays on screen longer
  (1 would stick to the screen). The lag stops after --max-lag, then it scrolls away. --spin is degrees turned per px.
*/
.s-shape {
  position: absolute;
  --depth: 0.6;
  --max-lag: 110vh;
  --rot: 0deg;
  --spin: 0;
  transform: translateY(min(calc(var(--offset, 0) * var(--depth) * 1px), var(--max-lag)))
    rotate(calc(var(--rot) + var(--offset, 0) * var(--spin) * 1deg));
  will-change: transform;
}

svg.s-shape {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1;
  opacity: 0.22;
}
svg.s-shape * {
  vector-effect: non-scaling-stroke;
  stroke-linejoin: round;
}

.s-glow {
  border-radius: 50%;
  filter: blur(60px);
}
.s-dots {
  background-image: radial-gradient(color-mix(in srgb, var(--accent) 35%, transparent) 1.2px, transparent 1.2px);
  background-size: 16px 16px;
  mask-image: radial-gradient(ellipse at center, black 30%, transparent 75%);
}
.s-plus {
  width: 18px;
  height: 18px;
  opacity: 0.35;
}

/* Hero */
.s-glow-a {
  --depth: 0.5;
  width: 520px;
  height: 520px;
  top: -160px;
  right: -140px;
  background: color-mix(in srgb, var(--accent) 16%, transparent);
}
.s-glow-b {
  --depth: 0.55;
  width: 420px;
  height: 420px;
  top: calc(100vh - 260px);
  left: -120px;
  background: color-mix(in srgb, var(--accent) 12%, transparent);
}
.s-dots-a {
  --depth: 0.65;
  width: 220px;
  height: 160px;
  top: 18vh;
  left: 3%;
}
.s-morph-a {
  --depth: 0.6;
  --spin: 0.02;
  width: 300px;
  height: 300px;
  top: 52vh;
  left: -90px;
}
.s-morph-b {
  --depth: 0.75;
  --rot: 18deg;
  --spin: 0.06;
  width: 140px;
  height: 140px;
  top: 30vh;
  right: 6%;
}
.s-morph-c {
  --depth: 0.8;
  --rot: -12deg;
  --spin: -0.08;
  width: 90px;
  height: 90px;
  top: calc(88vh - 90px);
  right: 18%;
}
.s-plus-a {
  --depth: 0.85;
  --spin: 0.15;
  top: 14vh;
  left: 46%;
}
.s-plus-b {
  --depth: 0.7;
  --spin: -0.15;
  top: calc(84vh - 18px);
  left: 40%;
}

/* Further down */
.s-glow-c {
  --depth: 0.5;
  width: 480px;
  height: 480px;
  top: 26%;
  right: -200px;
  background: color-mix(in srgb, var(--accent) 12%, transparent);
}
.s-morph-d {
  --depth: 0.6;
  --spin: -0.02;
  width: 220px;
  height: 220px;
  top: 36%;
  right: -70px;
}
.s-plus-c {
  --depth: 0.75;
  --spin: 0.12;
  top: 48%;
  left: 4%;
}
.s-dots-b {
  --depth: 0.6;
  width: 200px;
  height: 150px;
  top: 60%;
  right: 2%;
}
.s-morph-e {
  --depth: 0.7;
  --rot: -20deg;
  --spin: 0.05;
  width: 120px;
  height: 120px;
  top: 70%;
  left: -40px;
}
.s-glow-d {
  --depth: 0.5;
  width: 480px;
  height: 480px;
  top: 80%;
  left: -180px;
  background: color-mix(in srgb, var(--accent) 12%, transparent);
}
.s-morph-f {
  --depth: 0.75;
  --rot: 25deg;
  --spin: -0.06;
  width: 80px;
  height: 80px;
  top: 86%;
  right: 8%;
}
.s-plus-d {
  --depth: 0.7;
  --spin: -0.12;
  top: 94%;
  left: 24%;
}

/* Small screens: fewer shapes, so they don't crowd the content. */
@media (max-width: 640px) {
  .s-morph-b,
  .s-morph-c,
  .s-plus-b,
  .s-dots-a,
  .s-dots-b,
  .s-morph-e,
  .s-plus-c {
    display: none;
  }
  .s-glow-a {
    width: 300px;
    height: 300px;
    top: -120px;
    right: -120px;
  }
}
</style>
