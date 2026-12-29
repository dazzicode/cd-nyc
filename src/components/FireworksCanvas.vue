<script setup lang="ts">
import { ref, watch, onMounted, onUnmounted } from 'vue'

interface Props {
  active: boolean
}

const props = defineProps<Props>()

interface Rocket {
  x: number
  y: number
  vx: number
  vy: number
  targetY: number
  color: string
  secondaryColor: string
  trail: Array<{ x: number; y: number }>
  style: 'peony' | 'ring' | 'dual'
}

interface Particle {
  x: number
  y: number
  vx: number
  vy: number
  alpha: number
  decay: number
  radius: number
  color: string
  gravity: number
  friction: number
  twinkle: boolean
  trail: Array<{ x: number; y: number }>
}

const PALETTE = [
  '#00f0ff', // Times Square cyan
  '#ff2a85', // Broadway magenta
  '#ffd166', // Marquee gold
  '#9d4edd', // Neon violet
  '#fff6d6', // Warm champagne white
  '#ff6b6b', // Coral flash
  '#4dffb8' // Electric mint
] as const

const canvasRef = ref<HTMLCanvasElement | null>(null)

let ctx: CanvasRenderingContext2D | null = null
let rafId: number | null = null
let width = 0
let height = 0

const activeTimeouts = new Set<ReturnType<typeof setTimeout>>()
const rockets: Rocket[] = []
const particles: Particle[] = []

function queueTimeout(callback: () => void, delayMs: number): void {
  const timerId = setTimeout(() => {
    activeTimeouts.delete(timerId)
    callback()
  }, delayMs)
  activeTimeouts.add(timerId)
}

function pickColor(exclude?: string): string {
  const candidates = exclude
    ? PALETTE.filter((color) => color !== exclude)
    : PALETTE
  const index = Math.floor(Math.random() * candidates.length)
  return candidates[index] ?? '#00f0ff'
}

function randomRange(min: number, max: number): number {
  return min + Math.random() * (max - min)
}

function resize(): void {
  const canvas = canvasRef.value
  if (!canvas) return

  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  width = window.innerWidth
  height = window.innerHeight
  canvas.width = Math.floor(width * dpr)
  canvas.height = Math.floor(height * dpr)
  canvas.style.width = `${width}px`
  canvas.style.height = `${height}px`

  ctx = canvas.getContext('2d')
  if (ctx) {
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
  }
}

function spawnRocket(): void {
  if (width <= 0 || height <= 0) return

  const x = randomRange(width * 0.12, width * 0.88)
  const y = height + 8
  const targetY = randomRange(height * 0.14, height * 0.5)
  const color = pickColor()
  const secondaryColor = pickColor(color)
  const roll = Math.random()
  const style: Rocket['style'] = roll < 0.5 ? 'peony' : roll < 0.78 ? 'dual' : 'ring'

  rockets.push({
    x,
    y,
    vx: randomRange(-1.15, 1.15),
    vy: -randomRange(9.5, 13.5),
    targetY,
    color,
    secondaryColor,
    trail: [],
    style
  })
}

function explodeRocket(rocket: Rocket): void {
  if (rocket.style === 'ring') {
    const count = 42
    const speed = randomRange(3.2, 4.4)
    for (let i = 0; i < count; i += 1) {
      const angle = (Math.PI * 2 * i) / count
      particles.push({
        x: rocket.x,
        y: rocket.y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed,
        alpha: 1,
        decay: randomRange(0.011, 0.018),
        radius: randomRange(1.8, 2.7),
        color: i % 2 === 0 ? rocket.color : rocket.secondaryColor,
        gravity: 0.032,
        friction: 0.968,
        twinkle: true,
        trail: []
      })
    }
    return
  }

  const count = rocket.style === 'dual' ? 68 : 54
  for (let i = 0; i < count; i += 1) {
    const angle = Math.random() * Math.PI * 2
    const isOuter = rocket.style === 'dual' && i >= count / 2
    const speed = isOuter
      ? randomRange(3.4, 5.6)
      : randomRange(1.2, rocket.style === 'dual' ? 3.2 : 5.4)

    particles.push({
      x: rocket.x,
      y: rocket.y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
      alpha: 1,
      decay: randomRange(0.009, 0.019),
      radius: isOuter ? randomRange(1.8, 2.8) : randomRange(1.4, 2.4),
      color: isOuter ? rocket.secondaryColor : rocket.color,
      gravity: randomRange(0.035, 0.055),
      friction: randomRange(0.956, 0.974),
      twinkle: Math.random() < 0.45,
      trail: []
    })
  }
}

function scheduleNextLaunch(delayMs?: number): void {
  if (!props.active) return

  const nextDelay = delayMs ?? randomRange(480, 960)
  queueTimeout(() => {
    if (!props.active) return

    spawnRocket()
    // Salva dupla ocasional para deixar a virada mais vibrante
    if (Math.random() < 0.34) {
      queueTimeout(() => {
        if (props.active) {
          spawnRocket()
        }
      }, randomRange(120, 260))
    }

    scheduleNextLaunch()
  }, nextDelay)
}

function renderFrame(): void {
  if (!ctx || !props.active) return

  // Fade transparente para preservar o fundo gradiente da página
  ctx.globalCompositeOperation = 'destination-out'
  ctx.fillStyle = 'rgba(0, 0, 0, 0.18)'
  ctx.fillRect(0, 0, width, height)

  ctx.globalCompositeOperation = 'lighter'

  // Atualiza foguetes subindo
  for (let i = rockets.length - 1; i >= 0; i -= 1) {
    const rocket = rockets[i]
    if (!rocket) continue

    rocket.trail.push({ x: rocket.x, y: rocket.y })
    if (rocket.trail.length > 6) {
      rocket.trail.shift()
    }

    rocket.x += rocket.vx
    rocket.y += rocket.vy
    rocket.vy += 0.16

    const tail = rocket.trail[0]
    if (tail) {
      ctx.beginPath()
      ctx.moveTo(tail.x, tail.y)
      ctx.lineTo(rocket.x, rocket.y)
      ctx.strokeStyle = rocket.color
      ctx.lineWidth = 2
      ctx.globalAlpha = 0.72
      ctx.stroke()
    }

    ctx.beginPath()
    ctx.arc(rocket.x, rocket.y, 2.4, 0, Math.PI * 2)
    ctx.fillStyle = '#ffffff'
    ctx.globalAlpha = 0.95
    ctx.fill()

    if (rocket.vy >= -0.6 || rocket.y <= rocket.targetY) {
      explodeRocket(rocket)
      rockets.splice(i, 1)
    }
  }

  // Atualiza partículas das explosões
  for (let i = particles.length - 1; i >= 0; i -= 1) {
    const p = particles[i]
    if (!p) continue

    p.trail.push({ x: p.x, y: p.y })
    if (p.trail.length > 4) {
      p.trail.shift()
    }

    p.vx *= p.friction
    p.vy *= p.friction
    p.vy += p.gravity
    p.x += p.vx
    p.y += p.vy
    p.alpha -= p.decay

    if (p.alpha <= 0.02) {
      particles.splice(i, 1)
      continue
    }

    const flicker = p.twinkle ? 0.65 + Math.random() * 0.35 : 1
    const drawAlpha = Math.max(0, p.alpha * flicker)

    const tail = p.trail[0]
    if (tail) {
      ctx.beginPath()
      ctx.moveTo(tail.x, tail.y)
      ctx.lineTo(p.x, p.y)
      ctx.strokeStyle = p.color
      ctx.lineWidth = p.radius * 0.9
      ctx.lineCap = 'round'
      ctx.globalAlpha = drawAlpha * 0.55
      ctx.stroke()
    }

    ctx.beginPath()
    ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2)
    ctx.fillStyle = p.color
    ctx.globalAlpha = drawAlpha
    ctx.fill()
  }

  ctx.globalAlpha = 1
  rafId = window.requestAnimationFrame(renderFrame)
}

function start(): void {
  if (rafId !== null) return

  const prefersReducedMotion =
    typeof window !== 'undefined' &&
    window.matchMedia('(prefers-reduced-motion: reduce)').matches

  if (prefersReducedMotion) return

  resize()
  // Salva inicial imediata ao zerar o countdown
  spawnRocket()
  queueTimeout(() => {
    if (props.active) spawnRocket()
  }, 180)
  queueTimeout(() => {
    if (props.active) spawnRocket()
  }, 380)

  scheduleNextLaunch(750)
  rafId = window.requestAnimationFrame(renderFrame)
}

function stop(): void {
  if (rafId !== null) {
    window.cancelAnimationFrame(rafId)
    rafId = null
  }
  activeTimeouts.forEach((timerId) => clearTimeout(timerId))
  activeTimeouts.clear()
  rockets.length = 0
  particles.length = 0

  if (ctx) {
    ctx.clearRect(0, 0, width, height)
  }
}

watch(
  () => props.active,
  (isActive) => {
    if (isActive) {
      start()
    } else {
      stop()
    }
  }
)

onMounted(() => {
  window.addEventListener('resize', resize)
  if (props.active) {
    start()
  }
})

onUnmounted(() => {
  window.removeEventListener('resize', resize)
  stop()
})
</script>

<template>
  <canvas
    v-show="props.active"
    ref="canvasRef"
    class="fireworks-canvas"
    aria-hidden="true"
  />
</template>

<style scoped>
.fireworks-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}
</style>
