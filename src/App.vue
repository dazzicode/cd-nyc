<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import SplitFlapText from './components/SplitFlapText.vue'
import FireworksCanvas from './components/FireworksCanvas.vue'

/*
|--------------------------------------------------------------------------
| CONFIGURAÇÃO DA VIAGEM (EDITE AS DATAS AQUI)
|--------------------------------------------------------------------------
*/
const TRIP_CONFIG = {
  destinationLabel: 'NOVA YORK · MONTRÉAL',
  destinationBoard: 'NEW YORK · MONTRÉAL',
  editionLabel: 'TIMES SQUARE × INVERNO',
  editionBoard: 'NYC × VIEUX-MONTRÉAL',
  originCode: 'GRU',
  originBoard: 'SAO',
  destinationCode: 'JFK / MTL',
  destinationCodeBoard: 'NYC / YUL',
  displayDayMonth: '30 DE DEZEMBRO',
  displayDayMonthBoard: '30 DÉC · DEC 30TH',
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
  tone: 'cyan' | 'magenta' | 'amber' | 'maple'
}

interface SnowFlake {
  id: number
  left: string
  size: string
  duration: string
  delay: string
  drift: string
  opacity: number
  kind: 'orb' | 'crystal'
  blur: string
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

/*
|--------------------------------------------------------------------------
| PARTÍCULAS HÍBRIDAS (NEON DE NYC + NEVE DE MONTRÉAL)
|--------------------------------------------------------------------------
*/
const MOTE_COUNT = 28
const MOTE_TONES: NeonMote['tone'][] = ['magenta', 'cyan', 'magenta', 'amber', 'cyan', 'maple']

const neonMotes: NeonMote[] = Array.from({ length: MOTE_COUNT }, (_, index) => {
  // Concentra os motes neon mais do lado esquerdo/central (Times Square)
  const ratio = (index + 0.5) / MOTE_COUNT
  const left = (2 + Math.pow(ratio, 0.85) * 66 + ((index % 3) - 1) * 1.4).toFixed(1)
  const size = 3 + ((index * 5) % 5)
  const duration = 12 + ((index * 4) % 9)
  const delay = -((index * 1.73) % duration)
  const driftMagnitude = 14 + ((index * 7) % 24)
  const drift = `${index % 2 === 0 ? driftMagnitude : -driftMagnitude}px`
  const opacity = Number((0.34 + ((index * 3) % 6) * 0.06).toFixed(2))
  const tone = MOTE_TONES[index % MOTE_TONES.length] ?? 'cyan'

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

const SNOW_COUNT = 34

const snowFlakes: SnowFlake[] = Array.from({ length: SNOW_COUNT }, (_, index) => {
  // Distribui neve pela tela toda, levemente mais presente no lado direito (Montréal)
  const ratio = (index + 0.5) / SNOW_COUNT
  const left = (14 + (1 - Math.pow(1 - ratio, 1.38)) * 84 + ((index % 5) - 2) * 0.9).toFixed(1)
  const isCrystal = index % 5 === 0
  const size = isCrystal ? 9 + (index % 5) : 2.5 + ((index * 3) % 4.5)
  const duration = 14 + ((index * 3) % 12)
  const delay = -((index * 2.13) % duration)
  const driftMagnitude = 22 + ((index * 11) % 36)
  const drift = `${index % 2 === 0 ? -driftMagnitude : driftMagnitude}px`
  const opacity = Number((isCrystal ? 0.36 + (index % 3) * 0.1 : 0.28 + (index % 5) * 0.09).toFixed(2))
  const blur = !isCrystal && index % 4 === 0 ? '0.9px' : '0px'

  return {
    id: index + 1,
    left: `${left}%`,
    size: `${size}px`,
    duration: `${duration}s`,
    delay: `${delay.toFixed(2)}s`,
    drift,
    opacity,
    kind: isCrystal ? 'crystal' : 'orb',
    blur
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
const daysBoard = computed(() => (timeRemaining.value.days === 1 ? 'DAY' : 'JOURS'))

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
    <!-- Camada atmosférica híbrida: Times Square Neon × Winter in Montréal -->
    <div class="backdrop" aria-hidden="true">
      <div class="neon-grid" />
      <div class="neon-halo" />
      <div class="magenta-bloom" />
      <div class="ice-bloom" />
      <div class="maple-bloom" />

      <!-- Luzes neon de NYC subindo + neve lenta de Montréal caindo -->
      <div class="mote-field">
        <span
          v-for="mote in neonMotes"
          :key="`mote-${mote.id}`"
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
        <span
          v-for="flake in snowFlakes"
          :key="`snow-${flake.id}`"
          class="snow-flake"
          :class="`is-${flake.kind}`"
          :style="{
            left: flake.left,
            width: flake.kind === 'orb' ? flake.size : undefined,
            height: flake.kind === 'orb' ? flake.size : undefined,
            fontSize: flake.kind === 'crystal' ? flake.size : undefined,
            animationDuration: flake.duration,
            animationDelay: flake.delay,
            '--drift': flake.drift,
            '--snow-opacity': flake.opacity,
            filter: flake.blur !== '0px' ? `blur(${flake.blur})` : undefined
          }"
        >
          <template v-if="flake.kind === 'crystal'">*</template>
        </span>
      </div>

      <!-- Skyline híbrido: Manhattan (esq) → Ponte → Montréal (dir) -->
      <svg
        class="skyline-horizon"
        viewBox="0 0 1440 240"
        preserveAspectRatio="none"
        fill="none"
      >
        <defs>
          <linearGradient id="hybridSkylineStroke" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#ff2a85" stop-opacity="0" />
            <stop offset="14%" stop-color="#ff2a85" stop-opacity="0.92" />
            <stop offset="32%" stop-color="#9d4edd" stop-opacity="0.72" />
            <stop offset="48%" stop-color="#00f0ff" stop-opacity="0.92" />
            <stop offset="64%" stop-color="#8be9ff" stop-opacity="0.88" />
            <stop offset="80%" stop-color="#eef7ff" stop-opacity="0.9" />
            <stop offset="93%" stop-color="#ff3b5c" stop-opacity="0.72" />
            <stop offset="100%" stop-color="#ff3b5c" stop-opacity="0" />
          </linearGradient>
          <linearGradient id="hybridSkylineFill" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#191032" stop-opacity="0.62" />
            <stop offset="55%" stop-color="#0c1022" stop-opacity="0.38" />
            <stop offset="100%" stop-color="#060914" stop-opacity="0" />
          </linearGradient>
        </defs>

        <!-- Massa contínua: NYC (One WTC, Times Square, Empire State, Chrysler) → transição → Montréal (Notre-Dame, Mont Royal, Stade Olympique) -->
        <path
          d="M0 226 L92 222 L92 200 L118 200 L118 178 L152 178 L152 154 L182 154 L182 172 L198 172 L208 66 L220 66 L220 20 L220 66 L232 66 L242 172 L258 172 L258 144 L296 144 L296 178 L332 178 L332 138 L372 138 L372 184 L398 184 L398 118 L434 118 L434 188 L466 188 L466 154 L496 154 L496 112 L512 112 L512 76 L522 76 L528 52 L528 18 L528 52 L534 76 L544 76 L544 112 L560 112 L560 154 L584 154 L584 188 L612 188 L612 146 L632 146 L632 116 L642 116 L648 94 L654 72 L654 40 L654 72 L660 94 L666 116 L676 116 L676 146 L696 146 L696 190 L724 190 L724 134 L754 134 L754 184 L792 184 L792 204 L832 208 L918 208 L938 192 L938 142 L950 142 L950 162 L964 162 L964 142 L976 142 L976 192 L1002 192 L1002 206 L1150 206 C1184 162 1208 134 1236 134 C1268 134 1296 164 1326 196 L1342 196 L1342 164 L1374 164 L1382 148 L1392 148 L1392 166 L1412 186 L1412 214 L1440 226 L1440 240 L0 240 Z"
          fill="url(#hybridSkylineFill)"
        />

        <!-- Telões sutis da Times Square (NYC) -->
        <rect x="265" y="154" width="24" height="36" rx="2" fill="#ff2a85" opacity="0.22" />
        <rect x="339" y="150" width="26" height="34" rx="2" fill="#00f0ff" opacity="0.2" />
        <rect x="405" y="132" width="22" height="44" rx="2" fill="#ffd166" opacity="0.18" />
        <rect x="472" y="164" width="18" height="28" rx="2" fill="#ff2a85" opacity="0.2" />
        <rect x="730" y="148" width="18" height="32" rx="2" fill="#00f0ff" opacity="0.18" />

        <!-- Janelas luminosas da Basílica Notre-Dame (Montréal) -->
        <circle cx="957" cy="176" r="4" fill="#ffd166" opacity="0.34" />
        <rect x="942" y="148" width="4" height="12" rx="1" fill="#8be9ff" opacity="0.35" />
        <rect x="968" y="148" width="4" height="12" rx="1" fill="#8be9ff" opacity="0.35" />

        <!-- Roda-gigante Grande Roue de Montréal -->
        <g stroke="#8be9ff" stroke-opacity="0.72" stroke-width="1.25">
          <circle cx="1026" cy="166" r="28" fill="#8be9ff" fill-opacity="0.06" />
          <circle cx="1026" cy="166" r="21" stroke-opacity="0.35" />
          <circle cx="1026" cy="166" r="3" fill="#eef7ff" />
          <line x1="1026" y1="166" x2="1012" y2="206" stroke="#eef7ff" stroke-opacity="0.65" />
          <line x1="1026" y1="166" x2="1040" y2="206" stroke="#eef7ff" stroke-opacity="0.65" />
          <line x1="1026" y1="138" x2="1026" y2="194" stroke-opacity="0.3" />
          <line x1="998" y1="166" x2="1054" y2="166" stroke-opacity="0.3" />
          <line x1="1006" y1="146" x2="1046" y2="186" stroke-opacity="0.3" />
          <line x1="1046" y1="146" x2="1006" y2="186" stroke-opacity="0.3" />
        </g>

        <!-- Biosphère de Montréal (domo geodésico) -->
        <g stroke="#eef7ff" stroke-opacity="0.65" stroke-width="1.2">
          <circle cx="1108" cy="186" r="26" fill="#8be9ff" fill-opacity="0.08" />
          <ellipse cx="1108" cy="186" rx="14" ry="26" stroke-opacity="0.32" />
          <ellipse cx="1108" cy="186" rx="26" ry="9" stroke-opacity="0.28" />
          <line x1="1084" y1="176" x2="1132" y2="176" stroke-opacity="0.28" />
          <line x1="1084" y1="196" x2="1132" y2="196" stroke-opacity="0.28" />
        </g>

        <!-- Cruz iluminada do Mont Royal -->
        <g class="mont-royal-cross">
          <line x1="1236" y1="134" x2="1236" y2="90" stroke="#eef7ff" stroke-width="2.4" stroke-linecap="round" />
          <line x1="1224" y1="103" x2="1248" y2="103" stroke="#eef7ff" stroke-width="2.4" stroke-linecap="round" />
        </g>

        <!-- Torre inclinada do Stade Olympique -->
        <g stroke="#ff3b5c" stroke-opacity="0.72" stroke-width="1.8" stroke-linecap="round">
          <path d="M1376 162 L1346 72 L1356 68 L1390 156" fill="#180d22" fill-opacity="0.45" />
          <line x1="1352" y1="80" x2="1322" y2="178" stroke="#8be9ff" stroke-opacity="0.4" stroke-width="0.9" />
          <line x1="1354" y1="84" x2="1334" y2="176" stroke="#8be9ff" stroke-opacity="0.35" stroke-width="0.9" />
          <line x1="1358" y1="92" x2="1346" y2="172" stroke="#8be9ff" stroke-opacity="0.35" stroke-width="0.9" />
        </g>

        <!-- Ponte de transição iluminada entre NYC e Montréal -->
        <path
          d="M832 208 Q875 186 918 208"
          stroke="url(#hybridSkylineStroke)"
          stroke-width="1.15"
          stroke-opacity="0.65"
        />

        <!-- Contorno neon contínuo -->
        <path
          class="skyline-ridge"
          d="M0 226 L92 222 L92 200 L118 200 L118 178 L152 178 L152 154 L182 154 L182 172 L198 172 L208 66 L220 66 L220 20 L220 66 L232 66 L242 172 L258 172 L258 144 L296 144 L296 178 L332 178 L332 138 L372 138 L372 184 L398 184 L398 118 L434 118 L434 188 L466 188 L466 154 L496 154 L496 112 L512 112 L512 76 L522 76 L528 52 L528 18 L528 52 L534 76 L544 76 L544 112 L560 112 L560 154 L584 154 L584 188 L612 188 L612 146 L632 146 L632 116 L642 116 L648 94 L654 72 L654 40 L654 72 L660 94 L666 116 L676 116 L676 146 L696 146 L696 190 L724 190 L724 134 L754 134 L754 184 L792 184 L792 204 L832 208 L918 208 L938 192 L938 142 L950 142 L950 162 L964 162 L964 142 L976 142 L976 192 L1002 192 L1002 206 L1150 206 C1184 162 1208 134 1236 134 C1268 134 1296 164 1326 196 L1342 196 L1342 164 L1374 164 L1382 148 L1392 148 L1392 166 L1412 186 L1412 214 L1440 226"
          stroke="url(#hybridSkylineStroke)"
          stroke-width="1.6"
          stroke-linecap="round"
          stroke-linejoin="round"
          vector-effect="non-scaling-stroke"
        />

        <!-- Faróis luminosos das antenas e pontos icônicos -->
        <circle cx="220" cy="20" r="2.6" fill="#00f0ff" opacity="0.95" />
        <circle cx="528" cy="18" r="2.8" fill="#ff2a85" opacity="0.95" />
        <circle cx="654" cy="40" r="2.4" fill="#00f0ff" opacity="0.9" />
        <circle cx="1236" cy="90" r="2.4" fill="#eef7ff" opacity="0.95" />
        <circle cx="1351" cy="70" r="2.6" fill="#ff3b5c" opacity="0.95" />
      </svg>

      <!-- Fogos de artifício sobre o horizonte (atrás do countdown e interface) -->
      <FireworksCanvas :active="showFireworks" />
    </div>

    <!-- Assinatura vertical editorial -->
    <aside class="editorial-rail" aria-hidden="true">
      <span class="editorial-vertical">40.7°N NYC · 45.5°N MTL</span>
    </aside>

    <!-- Cabeçalho comemorativo -->
    <header class="trip-header">
      <button
        type="button"
        class="subway-seal"
        aria-label="Emblema NYC e Montréal"
        @click="handleSealClick"
      >
        <span class="seal-group" aria-hidden="true">
          <span class="subway-bullet is-n">N</span>
          <span class="subway-bullet is-y">Y</span>
          <span class="subway-bullet is-c">C</span>
        </span>
        <span class="seal-divider" aria-hidden="true" />
        <span class="seal-group" aria-hidden="true">
          <span class="subway-bullet is-m">M</span>
          <span class="subway-bullet is-t">T</span>
          <span class="subway-bullet is-l">L</span>
          <svg class="seal-flake" viewBox="0 0 16 16" fill="none">
            <path
              d="M8 1.5v13M2.37 4.75l11.26 6.5M13.63 4.75l-11.26 6.5"
              stroke="currentColor"
              stroke-width="1.5"
              stroke-linecap="round"
            />
          </svg>
        </span>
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
            :duration="1000"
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
            :duration="900"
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
            from="HELLO NYC · BONJOUR MONTRÉAL"
            to="CHEGOU O GRANDE DIA · NYC &amp; MTL"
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
            :from="`${formattedProgress}% TO NYC · MTL`"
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
        <span class="endpoint-code endpoint-dest">
          <SplitFlapText
            :from="TRIP_CONFIG.destinationCodeBoard"
            :to="TRIP_CONFIG.destinationCode"
            :delay="5350"
            :duration="850"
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

      <p class="endpoint-city">
        <SplitFlapText
          from="TIMES SQUARE × VIEUX-MONTRÉAL"
          to="NOVA YORK × MONTRÉAL"
          :delay="5150"
          :duration="1000"
          :cycle="boardCycle"
        />
      </p>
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
| BACKDROP HÍBRIDO: TIMES SQUARE NEON × WINTER IN MONTRÉAL
|--------------------------------------------------------------------------
*/
.backdrop {
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(circle at 18% 26%, rgba(255, 42, 133, 0.17) 0%, transparent 46%),
    radial-gradient(circle at 38% 18%, rgba(0, 240, 255, 0.1) 0%, transparent 44%),
    radial-gradient(circle at 82% 20%, rgba(139, 233, 255, 0.16) 0%, transparent 48%),
    radial-gradient(circle at 92% 72%, rgba(255, 59, 92, 0.12) 0%, transparent 44%),
    radial-gradient(circle at 52% 52%, rgba(157, 78, 221, 0.1) 0%, transparent 60%),
    linear-gradient(125deg, #07030e 0%, #0b0618 46%, #07101f 100%);
}

/* Grade arquitetônica cruzando da paleta neon de NYC ao azul-gelo de Montréal */
.neon-grid {
  position: absolute;
  inset: 0;
  opacity: 0.06;
  background-image:
    linear-gradient(to right, rgba(139, 233, 255, 0.42) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(255, 42, 133, 0.3) 1px, transparent 1px);
  background-size: 56px 56px;
  mask-image: radial-gradient(circle at 50% 48%, rgba(0, 0, 0, 0.92) 10%, transparent 80%);
}

/* Aura dual magenta/ciano (esq) e gelo/maple (dir) atrás do contador */
.neon-halo {
  position: absolute;
  top: 44%;
  left: 50%;
  width: clamp(300px, 48vw, 600px);
  height: clamp(300px, 48vw, 600px);
  transform: translate(-50%, -50%);
  border-radius: 50%;
  background:
    radial-gradient(circle at 34% 44%, rgba(255, 42, 133, 0.2) 0%, transparent 56%),
    radial-gradient(circle at 52% 48%, rgba(0, 240, 255, 0.16) 0%, transparent 54%),
    radial-gradient(circle at 70% 54%, rgba(139, 233, 255, 0.18) 0%, transparent 58%);
  filter: blur(26px);
  animation: neonPulse 6s ease-in-out infinite;
}

.magenta-bloom {
  position: absolute;
  top: 14%;
  left: 8%;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 42, 133, 0.15) 0%, transparent 70%);
  filter: blur(36px);
}

.ice-bloom {
  position: absolute;
  top: 12%;
  right: 8%;
  width: 300px;
  height: 300px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(139, 233, 255, 0.17) 0%, transparent 70%);
  filter: blur(38px);
}

.maple-bloom {
  position: absolute;
  bottom: 18%;
  right: 12%;
  width: 240px;
  height: 240px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 59, 92, 0.13) 0%, transparent 72%);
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
    drop-shadow(0 0 6px rgba(0, 240, 255, 0.62))
    drop-shadow(0 0 18px rgba(255, 42, 133, 0.5))
    drop-shadow(0 0 22px rgba(139, 233, 255, 0.4));
}

.mont-royal-cross {
  filter:
    drop-shadow(0 0 6px rgba(238, 247, 255, 0.9))
    drop-shadow(0 0 14px rgba(139, 233, 255, 0.75));
}

/* Campo de partículas: motes neon (subindo) + flocos de neve (caindo) */
.mote-field {
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.neon-mote {
  position: absolute;
  bottom: -24px;
  border-radius: 50%;
  opacity: var(--mote-opacity, 0.48);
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

.neon-mote.is-maple {
  background: radial-gradient(circle, #ffe8ec 0%, #ff3b5c 62%, transparent 100%);
  box-shadow: 0 0 10px rgba(255, 59, 92, 0.65);
}

.snow-flake {
  position: absolute;
  top: -28px;
  pointer-events: none;
  opacity: var(--snow-opacity, 0.42);
  animation: snowFall linear infinite;
}

.snow-flake.is-orb {
  border-radius: 50%;
  background: radial-gradient(circle, #ffffff 0%, #d8f3ff 65%, transparent 100%);
  box-shadow: 0 0 8px rgba(139, 233, 255, 0.55);
}

.snow-flake.is-crystal {
  display: inline-block;
  line-height: 1;
  font-family: 'JetBrains Mono', monospace;
  font-weight: 400;
  color: var(--mtl-snow);
  text-shadow:
    0 0 6px rgba(238, 247, 255, 0.8),
    0 0 14px rgba(139, 233, 255, 0.55);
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
  opacity: 0.4;
}

.editorial-vertical {
  writing-mode: vertical-rl;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  letter-spacing: 0.34em;
  background: linear-gradient(180deg, var(--neon-cyan) 0%, var(--mtl-snow) 60%, var(--mtl-maple) 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter: drop-shadow(0 0 10px rgba(139, 233, 255, 0.4));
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
  gap: 8px;
  padding: 6px 9px;
  border-radius: 5px;
  background: rgba(8, 9, 16, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-top: 2.5px solid transparent;
  background-image:
    linear-gradient(rgba(8, 9, 16, 0.92), rgba(8, 9, 16, 0.92)),
    linear-gradient(90deg, #f8f9fa 0%, #f8f9fa 48%, #ff3b5c 52%, #eef7ff 100%);
  background-origin: border-box;
  background-clip: padding-box, border-box;
  box-shadow:
    0 6px 20px rgba(0, 0, 0, 0.55),
    -4px 0 16px rgba(0, 240, 255, 0.14),
    4px 0 16px rgba(139, 233, 255, 0.16);
  flex-shrink: 0;
  cursor: pointer;
  transition: transform 0.12s ease, box-shadow 0.2s ease;
}

.subway-seal:hover {
  box-shadow:
    0 6px 22px rgba(0, 0, 0, 0.6),
    -6px 0 18px rgba(255, 42, 133, 0.26),
    6px 0 18px rgba(139, 233, 255, 0.28);
}

.subway-seal:active {
  transform: scale(0.95);
}

.seal-group {
  display: inline-flex;
  align-items: center;
  gap: 4px;
}

.seal-divider {
  width: 1px;
  height: 18px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.1), rgba(238, 247, 255, 0.45), rgba(255, 255, 255, 0.1));
}

.subway-bullet {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-family: 'Helvetica Neue', Helvetica, 'Outfit', Arial, sans-serif;
  font-size: 12px;
  font-weight: 800;
  line-height: 1;
}

/* NYC MTA */
.subway-bullet.is-n {
  background: #fccc0a;
  color: #08090b;
  box-shadow: 0 0 9px rgba(252, 204, 10, 0.32);
}

.subway-bullet.is-y {
  background: #ee352e;
  color: #ffffff;
  box-shadow: 0 0 9px rgba(238, 53, 46, 0.32);
}

.subway-bullet.is-c {
  background: #0039a6;
  color: #ffffff;
  box-shadow: 0 0 9px rgba(0, 57, 166, 0.42);
}

/* Montréal STM */
.subway-bullet.is-m {
  background: var(--stm-green);
  color: #ffffff;
  box-shadow: 0 0 9px rgba(0, 158, 73, 0.34);
}

.subway-bullet.is-t {
  background: var(--stm-orange);
  color: #0b070a;
  box-shadow: 0 0 9px rgba(239, 129, 34, 0.34);
}

.subway-bullet.is-l {
  background: var(--stm-blue);
  color: #ffffff;
  box-shadow: 0 0 9px rgba(0, 130, 200, 0.38);
}

.seal-flake {
  width: 12px;
  height: 12px;
  margin-left: 2px;
  color: var(--mtl-ice);
  filter: drop-shadow(0 0 6px rgba(139, 233, 255, 0.85));
}

.header-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  margin-right: auto;
  min-width: 0;
}

.edition-tag {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.22em;
  color: var(--mtl-ice);
  text-shadow: 0 0 10px rgba(139, 233, 255, 0.45);
}

.destination-title {
  font-family: 'Syne', 'Outfit', sans-serif;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.16em;
  color: var(--text-chalk);
}

.route-pill {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 7px 14px;
  border-radius: 999px;
  background: rgba(11, 10, 28, 0.72);
  border: 1px solid rgba(139, 233, 255, 0.3);
  box-shadow:
    -4px 0 16px rgba(255, 42, 133, 0.12),
    4px 0 16px rgba(139, 233, 255, 0.14);
  backdrop-filter: blur(12px);
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.13em;
  color: var(--text-mist);
  white-space: nowrap;
  flex-shrink: 0;
  cursor: pointer;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    background-color 0.2s ease;
}

.route-pill:hover {
  background: rgba(255, 42, 133, 0.12);
  border-color: rgba(255, 59, 92, 0.72);
  box-shadow:
    0 0 16px rgba(255, 42, 133, 0.28),
    0 0 24px rgba(139, 233, 255, 0.24);
}

.route-arrow {
  color: var(--neon-magenta);
  text-shadow: 0 0 10px rgba(255, 42, 133, 0.85);
}

.route-target {
  color: var(--mtl-snow);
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
  background: linear-gradient(160deg, #ffffff 10%, #d8f4ff 48%, #ff6aa8 86%, #ff3b5c 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter:
    drop-shadow(0 0 24px rgba(139, 233, 255, 0.3))
    drop-shadow(0 12px 38px rgba(255, 42, 133, 0.28));
}

.days-label {
  margin-top: 20px;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.42em;
  padding-left: 0.42em;
  color: var(--mtl-ice);
  text-shadow: 0 0 14px rgba(139, 233, 255, 0.65);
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
  background: linear-gradient(135deg, rgba(16, 7, 30, 0.68) 0%, rgba(10, 18, 34, 0.66) 100%);
  border: 1px solid rgba(139, 233, 255, 0.28);
  box-shadow:
    0 20px 48px rgba(0, 0, 0, 0.6),
    -8px 0 26px rgba(255, 42, 133, 0.14),
    8px 0 26px rgba(139, 233, 255, 0.14),
    inset 0 1px 0 rgba(238, 247, 255, 0.28);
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
  color: var(--mtl-snow);
  text-shadow: 0 0 12px rgba(139, 233, 255, 0.26);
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
  color: var(--mtl-maple);
  text-shadow:
    0 0 10px rgba(255, 59, 92, 0.9),
    0 0 20px rgba(255, 42, 133, 0.5);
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
  color: var(--mtl-snow);
}

.date-dot {
  margin: 0 4px;
  color: var(--mtl-maple);
  text-shadow: 0 0 10px rgba(255, 59, 92, 0.85);
}

.date-year {
  color: var(--mtl-ice);
  text-shadow: 0 0 10px rgba(139, 233, 255, 0.6);
}

.arrived-banner {
  font-family: 'Syne', sans-serif;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.16em;
  color: var(--mtl-ice);
  text-shadow:
    0 0 12px rgba(139, 233, 255, 0.72),
    0 0 24px rgba(255, 59, 92, 0.5);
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
  bottom: 12px;
  padding: 0 42px;
}

.flight-endpoints {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 4px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 15px;
  letter-spacing: 0.18em;
  color: var(--text-mist);
}

.endpoint-city {
  margin-top: 4px;
  text-align: center;
  font-family: 'Syne', sans-serif;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.28em;
  color: rgba(238, 247, 255, 0.62);
  text-shadow: 0 0 12px rgba(139, 233, 255, 0.28);
}

.endpoint-dest {
  color: var(--mtl-ice);
  text-shadow:
    0 0 12px rgba(139, 233, 255, 0.6),
    0 0 18px rgba(255, 59, 92, 0.35);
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
  background: rgba(238, 247, 255, 0.16);
  transform: translateY(-50%);
}

.progress-fill {
  position: absolute;
  top: 50%;
  left: 0;
  height: 2.5px;
  border-radius: 999px;
  background: linear-gradient(90deg, #ff2a85 0%, #9d4edd 36%, #00f0ff 68%, #eef7ff 86%, #ff3b5c 100%);
  box-shadow:
    0 0 12px rgba(255, 42, 133, 0.7),
    0 0 22px rgba(139, 233, 255, 0.65);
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
  color: var(--mtl-snow);
  filter:
    drop-shadow(0 0 8px rgba(139, 233, 255, 0.95))
    drop-shadow(0 0 18px rgba(255, 59, 92, 0.8));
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
    opacity: var(--mote-opacity, 0.48);
  }
  85% {
    opacity: var(--mote-opacity, 0.48);
  }
  100% {
    transform: translate3d(var(--drift, 20px), -108vh, 0) scale(1.15);
    opacity: 0;
  }
}

@keyframes snowFall {
  0% {
    transform: translate3d(0, -8vh, 0) rotate(0deg);
    opacity: 0;
  }
  12% {
    opacity: var(--snow-opacity, 0.42);
  }
  88% {
    opacity: var(--snow-opacity, 0.42);
  }
  100% {
    transform: translate3d(var(--drift, -24px), 112vh, 0) rotate(120deg);
    opacity: 0;
  }
}

/*
|--------------------------------------------------------------------------
| RESPONSIVO (MOBILE)
|--------------------------------------------------------------------------
*/
@media (max-width: 720px) {
  .trip-header {
    top: 18px;
    left: 18px;
    right: 18px;
    flex-wrap: wrap;
    row-gap: 10px;
    column-gap: 8px;
  }

  .subway-seal {
    order: 1;
    padding: 4px 7px;
    gap: 6px;
  }

  .seal-group {
    gap: 3px;
  }

  .seal-divider {
    height: 14px;
  }

  .subway-bullet {
    width: 18px;
    height: 18px;
    font-size: 10px;
  }

  .seal-flake {
    width: 10px;
    height: 10px;
    margin-left: 1px;
  }

  .route-pill {
    order: 2;
    padding: 5px 10px;
    font-size: 9px;
    letter-spacing: 0.08em;
    gap: 6px;
  }

  .header-meta {
    order: 3;
    flex-basis: 100%;
    align-items: center;
    text-align: center;
    margin-right: 0;
  }

  .edition-tag {
    font-size: 8.5px;
    letter-spacing: 0.16em;
  }

  .destination-title {
    font-size: 13px;
    letter-spacing: 0.14em;
  }

  .editorial-rail {
    display: none;
  }

  .countdown {
    transform: translateY(2%);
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
    bottom: 10px;
    padding: 0 20px;
  }

  .flight-endpoints {
    font-size: 13px;
    letter-spacing: 0.12em;
  }

  .endpoint-city {
    margin-top: 3px;
    font-size: 9px;
    letter-spacing: 0.2em;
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
  .neon-mote,
  .snow-flake {
    animation: none;
  }

  .neon-mote,
  .snow-flake {
    display: none;
  }
}
</style>
