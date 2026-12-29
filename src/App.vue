<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import SplitFlapText from './components/SplitFlapText.vue'
import FireworksCanvas from './components/FireworksCanvas.vue'

/*
|--------------------------------------------------------------------------
| CONFIGURAÇÃO DA VIAGEM (EDITE AS DATAS DE NOVA YORK AQUI)
|--------------------------------------------------------------------------
*/
const TRIP_CONFIG = {
  destinationLabel: 'NOVA YORK',
  destinationBoard: 'TIMES SQUARE NYC',
  editionLabel: 'EDIÇÃO TIMES SQUARE',
  editionBoard: 'BROADWAY · 42ND ST',
  originCode: 'GRU',
  originBoard: 'SAO',
  destinationCode: 'JFK',
  destinationCodeBoard: 'NYC',
  displayDayMonth: '30 DE DEZEMBRO',
  displayDayMonthBoard: 'DECEMBER 30TH',
  displayYear: '2026',
  startDate: new Date('2026-01-17T20:00:00-03:00'),
  targetDate: new Date('2026-12-30T23:00:00-03:00')
} as const

interface TimeRemaining {
  days: number
  hours: number
  minutes: number
  seconds: number
}

interface NeonMote {
  id: number
  left: string
  size: string
  duration: string
  delay: string
  drift: string
  opacity: number
  tone: 'cyan' | 'magenta' | 'amber'
}

/*
|--------------------------------------------------------------------------
| ESTADO
|--------------------------------------------------------------------------
*/
const timeRemaining = ref<TimeRemaining>({
  days: 0,
  hours: 0,
  minutes: 0,
  seconds: 0
})

const progress = ref(0)
const isArrived = ref(false)
const isEasterEggActive = ref(false)
const boardCycle = ref(0)

const showFireworks = computed(() => isArrived.value || isEasterEggActive.value)

const EASTER_EGG_CLICKS = 3
const EASTER_EGG_WINDOW_MS = 900
const EASTER_EGG_DURATION_MS = 30_000

let intervalId: ReturnType<typeof setInterval> | null = null
let sealClickCount = 0
let sealResetTimer: ReturnType<typeof setTimeout> | null = null
let easterEggTimer: ReturnType<typeof setTimeout> | null = null

function replayBoard(): void {
  boardCycle.value += 1
}

function handleSealClick(): void {
  if (sealResetTimer !== null) {
    clearTimeout(sealResetTimer)
    sealResetTimer = null
  }

  sealClickCount += 1

  if (sealClickCount >= EASTER_EGG_CLICKS) {
    sealClickCount = 0
    isEasterEggActive.value = true

    if (easterEggTimer !== null) {
      clearTimeout(easterEggTimer)
    }

    easterEggTimer = setTimeout(() => {
      isEasterEggActive.value = false
      easterEggTimer = null
    }, EASTER_EGG_DURATION_MS)
    return
  }

  sealResetTimer = setTimeout(() => {
    sealClickCount = 0
    sealResetTimer = null
  }, EASTER_EGG_WINDOW_MS)
}

const MOTE_COUNT = 52
const TONES: NeonMote['tone'][] = ['cyan', 'magenta', 'cyan', 'amber', 'magenta']

const neonMotes: NeonMote[] = Array.from({ length: MOTE_COUNT }, (_, index) => {
  const left = (((index + 0.5) / MOTE_COUNT) * 96 + ((index % 3) - 1) * 0.8).toFixed(1)
  const size = 3 + ((index * 5) % 6)
  const duration = 12 + ((index * 4) % 9)
  const delay = -((index * 1.67) % duration)
  const driftMagnitude = 18 + ((index * 9) % 28)
  const drift = `${index % 2 === 0 ? driftMagnitude : -driftMagnitude}px`
  const opacity = Number((0.36 + ((index * 3) % 7) * 0.06).toFixed(2))
  const tone = TONES[index % TONES.length] ?? 'cyan'

  return {
    id: index + 1,
    left: `${left}%`,
    size: `${size}px`,
    duration: `${duration}s`,
    delay: `${delay.toFixed(2)}s`,
    drift,
    opacity,
    tone
  }
})

/*
|--------------------------------------------------------------------------
| CÁLCULO DO COUNTDOWN
|--------------------------------------------------------------------------
*/
function clamp(value: number, min: number, max: number): number {
  return Math.min(max, Math.max(min, value))
}

function updateCountdown(): void {
  const now = new Date()
  const totalDuration = TRIP_CONFIG.targetDate.getTime() - TRIP_CONFIG.startDate.getTime()
  const elapsed = now.getTime() - TRIP_CONFIG.startDate.getTime()
  const difference = TRIP_CONFIG.targetDate.getTime() - now.getTime()

  if (totalDuration > 0) {
    progress.value = clamp((elapsed / totalDuration) * 100, 0, 100)
  } else {
    progress.value = difference <= 0 ? 100 : 0
  }

  if (difference <= 0) {
    isArrived.value = true
    timeRemaining.value = { days: 0, hours: 0, minutes: 0, seconds: 0 }
    progress.value = 100
    return
  }

  isArrived.value = false
  const totalSeconds = Math.floor(difference / 1000)

  timeRemaining.value = {
    days: Math.floor(totalSeconds / 86400),
    hours: Math.floor((totalSeconds % 86400) / 3600),
    minutes: Math.floor((totalSeconds % 3600) / 60),
    seconds: totalSeconds % 60
  }
}

/*
|--------------------------------------------------------------------------
| FORMATAÇÃO
|--------------------------------------------------------------------------
*/
const padUnit = (value: number): string => String(value).padStart(2, '0')

const formattedHours = computed(() => padUnit(timeRemaining.value.hours))
const formattedMinutes = computed(() => padUnit(timeRemaining.value.minutes))
const formattedSeconds = computed(() => padUnit(timeRemaining.value.seconds))
const formattedProgress = computed(() => progress.value.toFixed(1))
const daysLabel = computed(() => (timeRemaining.value.days === 1 ? 'DIA' : 'DIAS'))
const daysBoard = computed(() => (timeRemaining.value.days === 1 ? 'DAY' : 'DAYS'))

/*
|--------------------------------------------------------------------------
| CICLO DE VIDA
|--------------------------------------------------------------------------
*/
onMounted(() => {
  updateCountdown()
  intervalId = setInterval(updateCountdown, 1000)
})

onUnmounted(() => {
  if (intervalId !== null) {
    clearInterval(intervalId)
  }
  if (sealResetTimer !== null) {
    clearTimeout(sealResetTimer)
  }
  if (easterEggTimer !== null) {
    clearTimeout(easterEggTimer)
  }
})
</script>

<template>
  <main class="page">
    <!-- Camada atmosférica Times Square Neon -->
    <div class="backdrop" aria-hidden="true">
      <div class="neon-grid" />
      <div class="neon-halo" />
      <div class="magenta-bloom" />
      <div class="cyan-bloom" />

      <!-- Luzes e partículas neon vibrantes -->
      <div class="mote-field">
        <span
          v-for="mote in neonMotes"
          :key="mote.id"
          class="neon-mote"
          :class="`is-${mote.tone}`"
          :style="{
            left: mote.left,
            width: mote.size,
            height: mote.size,
            animationDuration: mote.duration,
            animationDelay: mote.delay,
            '--drift': mote.drift,
            '--mote-opacity': mote.opacity
          }"
        />
      </div>

      <!-- Fogos de artifício atrás do skyline quando o countdown zerar -->
      <FireworksCanvas :active="showFireworks" />

      <!-- Skyline neon de Midtown & Times Square -->
      <svg
        class="skyline-horizon"
        viewBox="0 0 1440 240"
        preserveAspectRatio="none"
        fill="none"
      >
        <defs>
          <linearGradient id="neonSkylineStroke" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#00f0ff" stop-opacity="0" />
            <stop offset="16%" stop-color="#00f0ff" stop-opacity="0.85" />
            <stop offset="38%" stop-color="#9d4edd" stop-opacity="0.55" />
            <stop offset="58%" stop-color="#ff2a85" stop-opacity="0.95" />
            <stop offset="76%" stop-color="#00f0ff" stop-opacity="0.95" />
            <stop offset="92%" stop-color="#ff2a85" stop-opacity="0.5" />
            <stop offset="100%" stop-color="#ff2a85" stop-opacity="0" />
          </linearGradient>
          <linearGradient id="neonSkylineFill" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#190e36" stop-opacity="0.72" />
            <stop offset="55%" stop-color="#0c081b" stop-opacity="0.55" />
            <stop offset="100%" stop-color="#05040a" stop-opacity="0" />
          </linearGradient>
        </defs>

        <!-- Massa do skyline (One WTC + Times Square + Empire State + Chrysler) -->
        <path
          d="M0 226 L120 222 L120 198 L142 198 L142 174 L172 174 L172 152 L202 152 L202 170 L214 170 L224 68 L235 68 L235 22 L235 68 L246 68 L256 170 L268 170 L268 144 L302 144 L302 178 L334 178 L334 206 L446 206 L446 184 L476 184 L476 208 L636 208 L636 164 L676 164 L676 144 L718 144 L718 112 L750 112 L750 186 L776 186 L776 150 L794 150 L794 112 L808 112 L808 76 L816 76 L822 54 L822 18 L822 54 L828 76 L836 76 L836 112 L850 112 L850 150 L868 150 L868 190 L886 190 L886 138 L928 138 L928 184 L948 184 L948 150 L964 150 L964 118 L974 118 L980 96 L986 74 L986 40 L986 74 L992 96 L998 118 L1008 118 L1008 150 L1024 150 L1024 186 L1042 186 L1042 98 L1066 98 L1066 178 L1084 178 L1084 128 L1118 128 L1118 174 L1146 174 L1146 156 L1182 156 L1182 194 L1236 194 L1236 212 L1440 226 L1440 240 L0 240 Z"
          fill="url(#neonSkylineFill)"
        />

        <!-- Painéis luminosos sutis inspirados nos telões da Times Square -->
        <rect x="684" y="156" width="26" height="42" rx="2" fill="#ff2a85" opacity="0.22" />
        <rect x="724" y="126" width="18" height="48" rx="2" fill="#00f0ff" opacity="0.2" />
        <rect x="894" y="150" width="24" height="36" rx="2" fill="#00f0ff" opacity="0.22" />
        <rect x="1089" y="142" width="22" height="34" rx="2" fill="#ff2a85" opacity="0.2" />
        <rect x="274" y="156" width="20" height="32" rx="2" fill="#00f0ff" opacity="0.18" />

        <!-- Contorno neon magenta/ciano -->
        <path
          class="skyline-ridge"
          d="M0 226 L120 222 L120 198 L142 198 L142 174 L172 174 L172 152 L202 152 L202 170 L214 170 L224 68 L235 68 L235 22 L235 68 L246 68 L256 170 L268 170 L268 144 L302 144 L302 178 L334 178 L334 206 L446 206 L446 184 L476 184 L476 208 L636 208 L636 164 L676 164 L676 144 L718 144 L718 112 L750 112 L750 186 L776 186 L776 150 L794 150 L794 112 L808 112 L808 76 L816 76 L822 54 L822 18 L822 54 L828 76 L836 76 L836 112 L850 112 L850 150 L868 150 L868 190 L886 190 L886 138 L928 138 L928 184 L948 184 L948 150 L964 150 L964 118 L974 118 L980 96 L986 74 L986 40 L986 74 L992 96 L998 118 L1008 118 L1008 150 L1024 150 L1024 186 L1042 186 L1042 98 L1066 98 L1066 178 L1084 178 L1084 128 L1118 128 L1118 174 L1146 174 L1146 156 L1182 156 L1182 194 L1236 194 L1236 212 L1440 226"
          stroke="url(#neonSkylineStroke)"
          stroke-width="1.6"
          stroke-linecap="round"
          stroke-linejoin="round"
          vector-effect="non-scaling-stroke"
        />

        <!-- Faróis neon nas antenas -->
        <circle cx="235" cy="22" r="2.6" fill="#00f0ff" opacity="0.95" />
        <circle cx="822" cy="18" r="2.8" fill="#ff2a85" opacity="0.95" />
        <circle cx="986" cy="40" r="2.4" fill="#00f0ff" opacity="0.9" />
      </svg>
    </div>

    <!-- Assinatura vertical editorial -->
    <aside class="editorial-rail" aria-hidden="true">
      <span class="editorial-vertical">TIMES SQUARE · 42ND ST · NYC</span>
    </aside>

    <!-- Cabeçalho comemorativo -->
    <header class="trip-header">
      <button
        type="button"
        class="subway-seal"
        aria-label="Emblema NYC"
        @click="handleSealClick"
      >
        <span class="subway-bullet is-n" aria-hidden="true">N</span>
        <span class="subway-bullet is-y" aria-hidden="true">Y</span>
        <span class="subway-bullet is-c" aria-hidden="true">C</span>
      </button>
      <div class="header-meta">
        <span class="edition-tag">
          <SplitFlapText
            :from="TRIP_CONFIG.editionBoard"
            :to="TRIP_CONFIG.editionLabel"
            :delay="1400"
            :duration="1100"
            :cycle="boardCycle"
          />
        </span>
        <span class="destination-title">
          <SplitFlapText
            :from="TRIP_CONFIG.destinationBoard"
            :to="TRIP_CONFIG.destinationLabel"
            :delay="1850"
            :duration="950"
            :cycle="boardCycle"
          />
        </span>
      </div>
      <button
        type="button"
        class="route-pill"
        title="Repetir transição do painel de embarque"
        @click="replayBoard"
      >
        <span>
          <SplitFlapText
            :from="TRIP_CONFIG.originBoard"
            :to="TRIP_CONFIG.originCode"
            :delay="2200"
            :duration="850"
            :cycle="boardCycle"
          />
        </span>
        <span class="route-arrow">→</span>
        <span class="route-target">
          <SplitFlapText
            :from="TRIP_CONFIG.destinationCodeBoard"
            :to="TRIP_CONFIG.destinationCode"
            :delay="2450"
            :duration="850"
            :cycle="boardCycle"
          />
        </span>
      </button>
    </header>

    <!-- Bloco principal do countdown -->
    <section class="countdown" aria-live="polite">
      <div class="days-container">
        <Transition name="number" mode="out-in">
          <div :key="timeRemaining.days" class="days">
            {{ timeRemaining.days }}
          </div>
        </Transition>

        <div class="days-label">
          <SplitFlapText
            :from="daysBoard"
            :to="daysLabel"
            :delay="2800"
            :duration="950"
            :cycle="boardCycle"
          />
        </div>
      </div>

      <!-- Relógio tabular -->
      <div class="time-card">
        <div class="time-unit">
          <span class="time-digits">{{ formattedHours }}</span>
          <span class="time-caption">
            <SplitFlapText
              from="HRS"
              to="HRS"
              :delay="3150"
              :duration="750"
              :cycle="boardCycle"
            />
          </span>
        </div>

        <span class="separator" aria-hidden="true">:</span>

        <div class="time-unit">
          <span class="time-digits">{{ formattedMinutes }}</span>
          <span class="time-caption">
            <SplitFlapText
              from="MIN"
              to="MIN"
              :delay="3350"
              :duration="750"
              :cycle="boardCycle"
            />
          </span>
        </div>

        <span class="separator" aria-hidden="true">:</span>

        <div class="time-unit">
          <Transition name="number" mode="out-in">
            <span :key="formattedSeconds" class="time-digits">
              {{ formattedSeconds }}
            </span>
          </Transition>
          <span class="time-caption">
            <SplitFlapText
              from="SEC"
              to="SEG"
              :delay="3550"
              :duration="750"
              :cycle="boardCycle"
            />
          </span>
        </div>
      </div>

      <!-- Data alvo e status comemorativo -->
      <div class="date-block">
        <p v-if="isArrived" class="arrived-banner">
          <SplitFlapText
            from="BROADWAY LIGHTS · WELCOME TO NYC"
            to="CHEGOU O GRANDE DIA · LIGHTS OF NYC"
            :delay="3900"
            :duration="1200"
            :cycle="boardCycle"
          />
        </p>
        <p v-else class="date-text">
          <SplitFlapText
            :from="TRIP_CONFIG.displayDayMonthBoard"
            :to="TRIP_CONFIG.displayDayMonth"
            :delay="3900"
            :duration="1150"
            :cycle="boardCycle"
          />
          <span class="date-dot">·</span>
          <span class="date-year">{{ TRIP_CONFIG.displayYear }}</span>
        </p>
        <p class="journey-percent">
          <SplitFlapText
            :from="`${formattedProgress}% TO JFK TOUCHDOWN`"
            :to="`${formattedProgress}% DA JORNADA CONCLUÍDA`"
            :delay="4450"
            :duration="1300"
            :cycle="boardCycle"
          />
        </p>
      </div>
    </section>

    <!-- Barra de progresso da rota aérea -->
    <footer class="flight-progress">
      <div class="flight-endpoints">
        <span class="endpoint-code">
          <SplitFlapText
            :from="TRIP_CONFIG.originBoard"
            :to="TRIP_CONFIG.originCode"
            :delay="4950"
            :duration="800"
            :cycle="boardCycle"
          />
        </span>
        <span class="endpoint-city">
          <SplitFlapText
            from="TIMES SQUARE · NEW YORK"
            to="TIMES SQUARE · NOVA YORK"
            :delay="5150"
            :duration="1000"
            :cycle="boardCycle"
          />
        </span>
        <span class="endpoint-code endpoint-dest">
          <SplitFlapText
            :from="TRIP_CONFIG.destinationCodeBoard"
            :to="TRIP_CONFIG.destinationCode"
            :delay="5350"
            :duration="800"
            :cycle="boardCycle"
          />
        </span>
      </div>

      <div class="progress-container">
        <div class="progress-rail" />
        <div
          class="progress-fill"
          :style="{ width: `${progress}%` }"
        />
        <div
          class="plane"
          :style="{ left: `${progress}%` }"
          aria-hidden="true"
        >
          <svg viewBox="0 0 24 24" class="plane-svg" fill="currentColor">
            <path
              d="M21 16v-2l-8-5V3.5c0-.83-.67-1.5-1.5-1.5S10 2.67 10 3.5V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z"
            />
          </svg>
        </div>
      </div>
    </footer>
  </main>
</template>

<style scoped>
/*
|--------------------------------------------------------------------------
| CONTAINER PRINCIPAL
|--------------------------------------------------------------------------
*/
.page {
  position: relative;
  width: 100%;
  height: 100vh;
  height: 100dvh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 24px;
  color: var(--text-chalk);
  overflow: hidden;
  isolation: isolate;
}

/*
|--------------------------------------------------------------------------
| BACKDROP & ATMOSFERA TIMES SQUARE NEON
|--------------------------------------------------------------------------
*/
.backdrop {
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(circle at 22% 24%, rgba(255, 42, 133, 0.16) 0%, transparent 48%),
    radial-gradient(circle at 80% 22%, rgba(0, 240, 255, 0.14) 0%, transparent 46%),
    radial-gradient(circle at 50% 52%, rgba(157, 78, 221, 0.12) 0%, transparent 60%),
    linear-gradient(180deg, #040308 0%, #0b0618 54%, #05040a 100%);
}

/* Grade arquitetônica inspirada nos telões da Broadway */
.neon-grid {
  position: absolute;
  inset: 0;
  opacity: 0.065;
  background-image:
    linear-gradient(to right, rgba(0, 240, 255, 0.45) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(255, 42, 133, 0.35) 1px, transparent 1px);
  background-size: 56px 56px;
  mask-image: radial-gradient(circle at 50% 48%, rgba(0, 0, 0, 0.92) 8%, transparent 78%);
}

/* Aura dual ciano/magenta atrás do contador */
.neon-halo {
  position: absolute;
  top: 44%;
  left: 50%;
  width: clamp(280px, 46vw, 560px);
  height: clamp(280px, 46vw, 560px);
  transform: translate(-50%, -50%);
  border-radius: 50%;
  background:
    radial-gradient(circle at 38% 44%, rgba(0, 240, 255, 0.22) 0%, transparent 56%),
    radial-gradient(circle at 64% 56%, rgba(255, 42, 133, 0.22) 0%, transparent 58%);
  filter: blur(24px);
  animation: neonPulse 6s ease-in-out infinite;
}

.magenta-bloom {
  position: absolute;
  top: 14%;
  left: 10%;
  width: 260px;
  height: 260px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 42, 133, 0.14) 0%, transparent 70%);
  filter: blur(36px);
}

.cyan-bloom {
  position: absolute;
  top: 16%;
  right: 10%;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(0, 240, 255, 0.13) 0%, transparent 70%);
  filter: blur(36px);
}

.skyline-horizon {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  height: clamp(135px, 23vh, 230px);
  overflow: visible;
}

.skyline-ridge {
  filter:
    drop-shadow(0 0 6px rgba(0, 240, 255, 0.7))
    drop-shadow(0 0 18px rgba(255, 42, 133, 0.65))
    drop-shadow(0 0 32px rgba(157, 78, 221, 0.35));
}

/* Partículas neon flutuando na noite de Manhattan */
.mote-field {
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.neon-mote {
  position: absolute;
  bottom: -24px;
  border-radius: 50%;
  opacity: var(--mote-opacity, 0.5);
  animation: neonFloat linear infinite;
}

.neon-mote.is-cyan {
  background: radial-gradient(circle, #e8fcff 0%, #00f0ff 60%, transparent 100%);
  box-shadow: 0 0 12px rgba(0, 240, 255, 0.75);
}

.neon-mote.is-magenta {
  background: radial-gradient(circle, #ffe6f2 0%, #ff2a85 60%, transparent 100%);
  box-shadow: 0 0 12px rgba(255, 42, 133, 0.75);
}

.neon-mote.is-amber {
  background: radial-gradient(circle, #fff8dc 0%, #ffd166 60%, transparent 100%);
  box-shadow: 0 0 10px rgba(255, 209, 102, 0.6);
}

/*
|--------------------------------------------------------------------------
| ASSINATURA VERTICAL EDITORIAL
|--------------------------------------------------------------------------
*/
.editorial-rail {
  position: fixed;
  right: 36px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  opacity: 0.34;
}

.editorial-vertical {
  writing-mode: vertical-rl;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  letter-spacing: 0.38em;
  color: var(--neon-cyan);
  text-shadow: 0 0 12px rgba(0, 240, 255, 0.55);
}

/*
|--------------------------------------------------------------------------
| CABEÇALHO COMEMORATIVO
|--------------------------------------------------------------------------
*/
.trip-header {
  position: fixed;
  top: 28px;
  left: 40px;
  right: 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.subway-seal {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 6px 8px;
  border-radius: 4px;
  background: rgba(8, 9, 14, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-top: 2.5px solid #f8f9fa;
  box-shadow:
    0 6px 20px rgba(0, 0, 0, 0.55),
    0 0 18px rgba(0, 240, 255, 0.16);
  flex-shrink: 0;
  cursor: default;
  transition: transform 0.12s ease;
}

.subway-seal:active {
  transform: scale(0.95);
}

.subway-bullet {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-family: 'Helvetica Neue', Helvetica, 'Outfit', Arial, sans-serif;
  font-size: 13px;
  font-weight: 800;
  line-height: 1;
}

.subway-bullet.is-n {
  background: #fccc0a;
  color: #08090b;
  box-shadow: 0 0 10px rgba(252, 204, 10, 0.35);
}

.subway-bullet.is-y {
  background: #ee352e;
  color: #ffffff;
  box-shadow: 0 0 10px rgba(238, 53, 46, 0.35);
}

.subway-bullet.is-c {
  background: #0039a6;
  color: #ffffff;
  box-shadow: 0 0 10px rgba(0, 57, 166, 0.45);
}

.header-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  margin-right: auto;
}

.edition-tag {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.24em;
  color: var(--neon-cyan);
  text-shadow: 0 0 10px rgba(0, 240, 255, 0.45);
}

.destination-title {
  font-family: 'Syne', 'Outfit', sans-serif;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.2em;
  color: var(--text-chalk);
}

.route-pill {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 7px 14px;
  border-radius: 999px;
  background: rgba(13, 7, 28, 0.68);
  border: 1px solid rgba(0, 240, 255, 0.28);
  box-shadow: 0 0 18px rgba(0, 240, 255, 0.12);
  backdrop-filter: blur(12px);
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.14em;
  color: var(--text-mist);
  cursor: pointer;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    background-color 0.2s ease;
}

.route-pill:hover {
  background: rgba(255, 42, 133, 0.12);
  border-color: rgba(255, 42, 133, 0.72);
  box-shadow:
    0 0 16px rgba(255, 42, 133, 0.3),
    0 0 24px rgba(0, 240, 255, 0.2);
}

.route-arrow {
  color: var(--neon-magenta);
  text-shadow: 0 0 10px rgba(255, 42, 133, 0.85);
}

.route-target {
  color: var(--text-chalk);
}

/*
|--------------------------------------------------------------------------
| COUNTDOWN CENTRAL
|--------------------------------------------------------------------------
*/
.countdown {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  transform: translateY(-4%);
}

.days-container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.days {
  font-family: 'Outfit', sans-serif;
  font-size: clamp(114px, 19vw, 224px);
  font-weight: 800;
  line-height: 0.86;
  letter-spacing: -0.055em;
  padding-inline: 0.1em;
  font-variant-numeric: tabular-nums;
  background: linear-gradient(180deg, #ffffff 14%, #d6fbff 56%, #ff5ca8 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter:
    drop-shadow(0 0 24px rgba(0, 240, 255, 0.28))
    drop-shadow(0 12px 38px rgba(255, 42, 133, 0.32));
}

.days-label {
  margin-top: 20px;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.42em;
  padding-left: 0.42em;
  color: var(--neon-cyan);
  text-shadow: 0 0 14px rgba(0, 240, 255, 0.65);
  text-transform: uppercase;
}

/*
|--------------------------------------------------------------------------
| RELÓGIO GLASSMORPHIC NEON
|--------------------------------------------------------------------------
*/
.time-card {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-top: 38px;
  padding: 16px 28px;
  border-radius: 18px;
  background: rgba(13, 7, 28, 0.66);
  border: 1px solid rgba(0, 240, 255, 0.28);
  box-shadow:
    0 20px 48px rgba(0, 0, 0, 0.6),
    0 0 26px rgba(255, 42, 133, 0.16),
    inset 0 1px 0 rgba(0, 240, 255, 0.3);
  backdrop-filter: blur(18px);
}

.time-unit {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: clamp(48px, 6vw, 68px);
}

.time-digits {
  font-family: 'JetBrains Mono', monospace;
  font-size: clamp(26px, 3.8vw, 42px);
  font-weight: 500;
  line-height: 1;
  font-variant-numeric: tabular-nums;
  color: var(--text-chalk);
  text-shadow: 0 0 12px rgba(0, 240, 255, 0.22);
}

.time-caption {
  margin-top: 6px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.24em;
  color: var(--text-mist);
}

.separator {
  font-family: 'JetBrains Mono', monospace;
  font-size: clamp(24px, 3.5vw, 38px);
  font-weight: 400;
  line-height: 1;
  color: var(--neon-magenta);
  text-shadow:
    0 0 10px rgba(255, 42, 133, 0.9),
    0 0 20px rgba(255, 42, 133, 0.55);
}

/*
|--------------------------------------------------------------------------
| DATA E PROGRESSO PERCENTUAL
|--------------------------------------------------------------------------
*/
.date-block {
  margin-top: 34px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.date-text {
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.26em;
  padding-left: 0.26em;
  color: var(--text-chalk);
}

.date-dot {
  margin: 0 4px;
  color: var(--neon-magenta);
  text-shadow: 0 0 10px rgba(255, 42, 133, 0.8);
}

.date-year {
  color: var(--neon-cyan);
  text-shadow: 0 0 10px rgba(0, 240, 255, 0.55);
}

.arrived-banner {
  font-family: 'Syne', sans-serif;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.18em;
  color: var(--neon-cyan);
  text-shadow:
    0 0 12px rgba(0, 240, 255, 0.7),
    0 0 24px rgba(255, 42, 133, 0.5);
}

.journey-percent {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.2em;
  color: var(--text-mist);
}

/*
|--------------------------------------------------------------------------
| BARRA DE PROGRESSO DO VOO
|--------------------------------------------------------------------------
*/
.flight-progress {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 28px;
  padding: 0 42px;
}

.flight-endpoints {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 15px;
  letter-spacing: 0.2em;
  color: var(--text-mist);
}

.endpoint-city {
  font-family: 'Syne', sans-serif;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.26em;
  color: rgba(247, 244, 255, 0.72);
  text-shadow: 0 0 14px rgba(0, 240, 255, 0.3);
}

.endpoint-dest {
  color: var(--neon-magenta);
  text-shadow: 0 0 12px rgba(255, 42, 133, 0.65);
}

.progress-container {
  position: relative;
  width: 100%;
  height: 28px;
}

.progress-rail {
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 2px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.14);
  transform: translateY(-50%);
}

.progress-fill {
  position: absolute;
  top: 50%;
  left: 0;
  height: 2.5px;
  border-radius: 999px;
  background: linear-gradient(90deg, #ff2a85 0%, #9d4edd 50%, #00f0ff 100%);
  box-shadow:
    0 0 12px rgba(255, 42, 133, 0.85),
    0 0 24px rgba(0, 240, 255, 0.65);
  transform: translateY(-50%);
  transition: width 1s linear;
}

.plane {
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%) rotate(90deg);
  width: 24px;
  height: 24px;
  display: grid;
  place-items: center;
  color: #e8fcff;
  filter:
    drop-shadow(0 0 8px rgba(0, 240, 255, 0.95))
    drop-shadow(0 0 18px rgba(255, 42, 133, 0.9));
  transition: left 1s linear;
}

.plane-svg {
  width: 22px;
  height: 22px;
}

/*
|--------------------------------------------------------------------------
| ANIMAÇÕES
|--------------------------------------------------------------------------
*/
.number-enter-active,
.number-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.number-enter-from {
  opacity: 0;
  transform: translateY(8px);
}

.number-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

@keyframes neonPulse {
  0%,
  100% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.85;
  }
  50% {
    transform: translate(-50%, -50%) scale(1.08);
    opacity: 1;
  }
}

@keyframes neonFloat {
  0% {
    transform: translate3d(0, 10vh, 0) scale(0.85);
    opacity: 0;
  }
  15% {
    opacity: var(--mote-opacity, 0.5);
  }
  85% {
    opacity: var(--mote-opacity, 0.5);
  }
  100% {
    transform: translate3d(var(--drift, 20px), -108vh, 0) scale(1.15);
    opacity: 0;
  }
}

/*
|--------------------------------------------------------------------------
| RESPONSIVO (MOBILE)
|--------------------------------------------------------------------------
*/
@media (max-width: 640px) {
  .trip-header {
    top: 20px;
    left: 20px;
    right: 20px;
    gap: 10px;
  }

  .subway-seal {
    padding: 4px 5px;
    gap: 3px;
  }

  .subway-bullet {
    width: 18px;
    height: 18px;
    font-size: 10px;
  }

  .header-meta {
    min-width: 0;
  }

  .edition-tag {
    font-size: 8px;
    letter-spacing: 0.1em;
  }

  .destination-title {
    font-size: 13px;
    letter-spacing: 0.16em;
  }

  .route-pill {
    padding: 5px 9px;
    font-size: 9px;
    letter-spacing: 0.06em;
    gap: 5px;
    flex-shrink: 0;
  }

  .editorial-rail {
    display: none;
  }

  .countdown {
    transform: translateY(-2%);
  }

  .days-label {
    margin-top: 14px;
    font-size: 11px;
  }

  .time-card {
    margin-top: 28px;
    padding: 12px 18px;
    gap: 6px;
    border-radius: 14px;
  }

  .date-block {
    margin-top: 26px;
  }

  .date-text {
    font-size: 10px;
    letter-spacing: 0.2em;
  }

  .flight-progress {
    bottom: 20px;
    padding: 0 20px;
  }

  .endpoint-city {
    display: none;
  }

  .plane {
    width: 20px;
    height: 20px;
  }

  .plane-svg {
    width: 18px;
    height: 18px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .neon-halo,
  .neon-mote {
    animation: none;
  }

  .neon-mote {
    display: none;
  }
}
</style>
