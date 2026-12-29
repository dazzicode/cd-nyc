<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import SplitFlapText from './components/SplitFlapText.vue'

/*
|--------------------------------------------------------------------------
| CONFIGURAÇÃO DA VIAGEM (EDITE AS DATAS DE NOVA YORK AQUI)
|--------------------------------------------------------------------------
*/
const TRIP_CONFIG = {
  destinationLabel: 'NOVA YORK',
  destinationBoard: 'NEW YORK CITY',
  editionLabel: 'EDIÇÃO NYC SUBWAY',
  editionBoard: 'MTA EXPRESS SERVICE',
  originCode: 'GRU',
  originBoard: 'SAO',
  destinationCode: 'JFK',
  destinationCodeBoard: 'NYC',
  displayDayMonth: '02 DE ABRIL',
  displayDayMonthBoard: 'APRIL 02ND',
  displayYear: '2027',
  startDate: new Date('2026-12-28T13:00:00-03:00'),
  targetDate: new Date('2027-04-02T22:30:00-03:00')
} as const

interface TimeRemaining {
  days: number
  hours: number
  minutes: number
  seconds: number
}

interface ExpressStreak {
  id: number
  top: string
  width: string
  duration: string
  delay: string
  opacity: number
  line: 'yellow' | 'blue' | 'red'
}

const SUBWAY_BULLETS = [
  { code: 'N', color: '#fccc0a', textColor: '#08090b' },
  { code: 'Y', color: '#ee352e', textColor: '#ffffff' },
  { code: 'C', color: '#0039a6', textColor: '#ffffff' }
] as const

const ROUTE_STOPS = [0, 25, 50, 75, 100] as const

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
const boardCycle = ref(0)

let intervalId: ReturnType<typeof setInterval> | null = null

function replayBoard(): void {
  boardCycle.value += 1
}

const STREAK_COUNT = 18
const STREAK_LINES: ExpressStreak['line'][] = ['yellow', 'blue', 'red', 'yellow', 'blue']

const expressStreaks: ExpressStreak[] = Array.from({ length: STREAK_COUNT }, (_, index) => {
  const top = (14 + ((index * 19) % 74)).toFixed(1)
  const width = 46 + ((index * 23) % 86)
  const duration = 6 + ((index * 3) % 7)
  const delay = -((index * 1.43) % duration)
  const opacity = Number((0.18 + ((index * 2) % 5) * 0.05).toFixed(2))
  const line = STREAK_LINES[index % STREAK_LINES.length] ?? 'yellow'

  return {
    id: index + 1,
    top: `${top}%`,
    width: `${width}px`,
    duration: `${duration}s`,
    delay: `${delay.toFixed(2)}s`,
    opacity,
    line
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
})
</script>

<template>
  <main class="page">
    <!-- Camada atmosférica NYC Subway & Urbano -->
    <div class="backdrop" aria-hidden="true">
      <div class="tile-grid" />
      <div class="station-halo" />
      <div class="express-blue-glow" />

      <!-- Faixas de luz de trens expressos passando -->
      <div class="streak-field">
        <span
          v-for="streak in expressStreaks"
          :key="streak.id"
          class="express-streak"
          :class="`is-${streak.line}`"
          :style="{
            top: streak.top,
            width: streak.width,
            animationDuration: streak.duration,
            animationDelay: streak.delay,
            '--streak-opacity': streak.opacity
          }"
        />
      </div>

      <!-- Silhueta urbana + estrutura elevada do metrô de Nova York -->
      <svg
        class="subway-horizon"
        viewBox="0 0 1440 240"
        preserveAspectRatio="none"
        fill="none"
      >
        <defs>
          <linearGradient id="subwayStroke" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#2b7cff" stop-opacity="0" />
            <stop offset="18%" stop-color="#2b7cff" stop-opacity="0.7" />
            <stop offset="45%" stop-color="#f8f9fa" stop-opacity="0.5" />
            <stop offset="68%" stop-color="#fccc0a" stop-opacity="0.88" />
            <stop offset="86%" stop-color="#ee352e" stop-opacity="0.6" />
            <stop offset="100%" stop-color="#ee352e" stop-opacity="0" />
          </linearGradient>
          <linearGradient id="subwayFill" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#171b22" stop-opacity="0.68" />
            <stop offset="100%" stop-color="#08090b" stop-opacity="0" />
          </linearGradient>
        </defs>

        <!-- Skyline + treliças da ponte/viaduto elevado -->
        <path
          d="M0 220 L130 220 L130 194 L165 194 L165 162 L198 162 L198 176 L216 176 L224 74 L235 74 L235 28 L235 74 L246 74 L254 176 L274 176 L274 148 L314 148 L314 186 L354 186 L354 202 L510 202 L510 184 L548 184 L548 206 L678 206 L678 164 L722 164 L722 138 L762 138 L762 184 L784 184 L784 150 L800 150 L800 112 L814 112 L814 78 L822 56 L822 20 L822 56 L830 78 L830 112 L844 112 L844 150 L860 150 L860 188 L888 188 L888 144 L932 144 L932 184 L952 184 L952 148 L968 148 L968 116 L978 116 L984 94 L990 74 L990 42 L990 74 L996 94 L1002 116 L1012 116 L1012 148 L1028 148 L1028 190 L1060 190 L1060 120 L1094 120 L1094 176 L1132 176 L1132 158 L1176 158 L1176 196 L1248 196 L1248 214 L1440 220 L1440 240 L0 240 Z"
          fill="url(#subwayFill)"
        />

        <path
          class="skyline-ridge"
          d="M0 220 L130 220 L130 194 L165 194 L165 162 L198 162 L198 176 L216 176 L224 74 L235 74 L235 28 L235 74 L246 74 L254 176 L274 176 L274 148 L314 148 L314 186 L354 186 L354 202 L510 202 L510 184 L548 184 L548 206 L678 206 L678 164 L722 164 L722 138 L762 138 L762 184 L784 184 L784 150 L800 150 L800 112 L814 112 L814 78 L822 56 L822 20 L822 56 L830 78 L830 112 L844 112 L844 150 L860 150 L860 188 L888 188 L888 144 L932 144 L932 184 L952 184 L952 148 L968 148 L968 116 L978 116 L984 94 L990 74 L990 42 L990 74 L996 94 L1002 116 L1012 116 L1012 148 L1028 148 L1028 190 L1060 190 L1060 120 L1094 120 L1094 176 L1132 176 L1132 158 L1176 158 L1176 196 L1248 196 L1248 214 L1440 220"
          stroke="url(#subwayStroke)"
          stroke-width="1.5"
          stroke-linecap="round"
          stroke-linejoin="round"
          vector-effect="non-scaling-stroke"
        />

        <!-- Trilho expresso sutil na base -->
        <line x1="0" y1="226" x2="1440" y2="226" stroke="#f8f9fa" stroke-opacity="0.14" stroke-width="1" />
        <line
          x1="0"
          y1="230"
          x2="1440"
          y2="230"
          stroke="#fccc0a"
          stroke-opacity="0.22"
          stroke-width="1"
          stroke-dasharray="10 14"
        />

        <!-- Semáforos de sinalização de via -->
        <circle cx="235" cy="28" r="2.2" fill="#2b7cff" opacity="0.9" />
        <circle cx="822" cy="20" r="2.5" fill="#fccc0a" opacity="0.95" />
        <circle cx="990" cy="42" r="2.2" fill="#ee352e" opacity="0.88" />
      </svg>
    </div>

    <!-- Assinatura vertical de estação -->
    <aside class="editorial-rail" aria-hidden="true">
      <span class="editorial-vertical">EXPRESS TRACK · JFK AIRTRAIN · NYC</span>
    </aside>

    <!-- Cabeçalho estilo placa de estação MTA -->
    <header class="trip-header">
      <div class="station-sign">
        <div class="subway-bullets" aria-hidden="true">
          <span
            v-for="bullet in SUBWAY_BULLETS"
            :key="bullet.code"
            class="subway-bullet"
            :style="{ backgroundColor: bullet.color, color: bullet.textColor }"
          >
            {{ bullet.code }}
          </span>
        </div>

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
      </div>

      <button
        type="button"
        class="route-pill"
        title="Repetir transição do painel da estação"
        @click="replayBoard"
      >
        <span class="pill-dot" aria-hidden="true">A</span>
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

      <!-- Relógio estilo placa preta MTA com barra branca superior -->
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

      <!-- Data alvo e status da estação -->
      <div class="date-block">
        <p v-if="isArrived" class="arrived-banner">
          <SplitFlapText
            from="NEXT STOP: MANHATTAN · NYC"
            to="CHEGOU O GRANDE DIA · NEXT STOP NYC"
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
            :from="`${formattedProgress}% TO JFK TERMINAL`"
            :to="`${formattedProgress}% DA JORNADA CONCLUÍDA`"
            :delay="4450"
            :duration="1300"
            :cycle="boardCycle"
          />
        </p>
      </div>
    </section>

    <!-- Barra de progresso estilo mapa de linha MTA -->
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
          <span class="line-swatch is-yellow" aria-hidden="true" />
          <span class="line-swatch is-red" aria-hidden="true" />
          <span class="line-swatch is-blue" aria-hidden="true" />
          <SplitFlapText
            from="EXPRESS · NEW YORK"
            to="EXPRESS · NOVA YORK"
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
        <span
          v-for="stop in ROUTE_STOPS"
          :key="stop"
          class="station-stop"
          :class="{ 'is-passed': progress >= stop }"
          :style="{ left: `${stop}%` }"
          aria-hidden="true"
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
  color: var(--text-sign);
  overflow: hidden;
  isolation: isolate;
}

/*
|--------------------------------------------------------------------------
| BACKDROP & ELEMENTOS NYC SUBWAY
|--------------------------------------------------------------------------
*/
.backdrop {
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(circle at 50% 42%, rgba(252, 204, 10, 0.09) 0%, transparent 54%),
    radial-gradient(circle at 18% 78%, rgba(0, 57, 166, 0.24) 0%, transparent 52%),
    radial-gradient(circle at 84% 20%, rgba(238, 53, 46, 0.1) 0%, transparent 44%),
    linear-gradient(180deg, #07080a 0%, #0f1218 55%, #07080a 100%);
}

/* Azulejo clássico retangular de estação de metrô de NY */
.tile-grid {
  position: absolute;
  inset: 0;
  opacity: 0.045;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='64' height='32' viewBox='0 0 64 32'%3E%3Cg fill='none' stroke='%23f8f9fa' stroke-width='0.8'%3E%3Crect x='0' y='0' width='64' height='16'/%3E%3Crect x='-32' y='16' width='64' height='16'/%3E%3Crect x='32' y='16' width='64' height='16'/%3E%3C/g%3E%3C/svg%3E");
  background-size: 64px 32px;
  mask-image: radial-gradient(circle at 50% 48%, rgba(0, 0, 0, 0.92) 10%, transparent 78%);
}

.station-halo {
  position: absolute;
  top: 44%;
  left: 50%;
  width: clamp(260px, 42vw, 520px);
  height: clamp(260px, 42vw, 520px);
  transform: translate(-50%, -50%);
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(252, 204, 10, 0.14) 0%,
    rgba(43, 124, 255, 0.08) 46%,
    transparent 72%
  );
  filter: blur(22px);
  animation: signalBreathe 7s ease-in-out infinite;
}

.express-blue-glow {
  position: absolute;
  top: 14%;
  left: 12%;
  width: 260px;
  height: 260px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(43, 124, 255, 0.12) 0%, transparent 70%);
  filter: blur(32px);
}

.subway-horizon {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  height: clamp(130px, 22vh, 224px);
  overflow: visible;
}

.skyline-ridge {
  filter:
    drop-shadow(0 0 6px rgba(43, 124, 255, 0.45))
    drop-shadow(0 0 16px rgba(252, 204, 10, 0.38));
}

/* Rastro horizontal de trens expressos */
.streak-field {
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.express-streak {
  position: absolute;
  left: -140px;
  height: 2px;
  border-radius: 999px;
  opacity: var(--streak-opacity, 0.25);
  animation: expressPass linear infinite;
}

.express-streak.is-yellow {
  background: linear-gradient(90deg, transparent 0%, #fccc0a 65%, #ffffff 100%);
  box-shadow: 0 0 10px rgba(252, 204, 10, 0.55);
}

.express-streak.is-blue {
  background: linear-gradient(90deg, transparent 0%, #2b7cff 65%, #dbeafe 100%);
  box-shadow: 0 0 10px rgba(43, 124, 255, 0.55);
}

.express-streak.is-red {
  background: linear-gradient(90deg, transparent 0%, #ee352e 65%, #ffd6d4 100%);
  box-shadow: 0 0 10px rgba(238, 53, 46, 0.55);
}

/*
|--------------------------------------------------------------------------
| ASSINATURA VERTICAL DA PLATAFORMA
|--------------------------------------------------------------------------
*/
.editorial-rail {
  position: fixed;
  right: 36px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  opacity: 0.32;
}

.editorial-vertical {
  writing-mode: vertical-rl;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.36em;
  color: var(--text-sign);
}

/*
|--------------------------------------------------------------------------
| CABEÇALHO ESTILO PLACA DE ESTAÇÃO MTA
|--------------------------------------------------------------------------
*/
.trip-header {
  position: fixed;
  top: 26px;
  left: 40px;
  right: 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.station-sign {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  padding: 8px 14px 8px 10px;
  background: rgba(14, 16, 20, 0.88);
  border: 1px solid rgba(248, 249, 250, 0.14);
  border-top: 2.5px solid var(--text-sign);
  border-radius: 4px;
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.48);
  backdrop-filter: blur(10px);
}

.subway-bullets {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  flex-shrink: 0;
}

.subway-bullet {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-family: 'Helvetica Neue', Helvetica, 'Inter', Arial, sans-serif;
  font-size: 13px;
  font-weight: 800;
  line-height: 1;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
}

.header-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.edition-tag {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.2em;
  color: var(--mta-yellow);
}

.destination-title {
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.14em;
  color: var(--text-sign);
}

.route-pill {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 7px 14px 7px 9px;
  border-radius: 999px;
  background: rgba(14, 16, 20, 0.85);
  border: 1px solid rgba(248, 249, 250, 0.18);
  backdrop-filter: blur(12px);
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.12em;
  color: var(--text-steel);
  cursor: pointer;
  transition:
    border-color 0.2s ease,
    background-color 0.2s ease;
}

.route-pill:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(252, 204, 10, 0.72);
}

.pill-dot {
  width: 19px;
  height: 19px;
  border-radius: 50%;
  background: var(--mta-blue);
  color: #ffffff;
  display: grid;
  place-items: center;
  font-family: 'Helvetica Neue', Helvetica, 'Inter', Arial, sans-serif;
  font-size: 11px;
  font-weight: 800;
}

.route-arrow {
  color: var(--mta-yellow);
}

.route-target {
  color: var(--text-sign);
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
  font-family: 'Helvetica Neue', Helvetica, 'Inter', Arial, sans-serif;
  font-size: clamp(114px, 19vw, 224px);
  font-weight: 800;
  line-height: 0.86;
  letter-spacing: -0.055em;
  padding-inline: 0.1em;
  font-variant-numeric: tabular-nums;
  background: linear-gradient(180deg, #ffffff 28%, #e2e6ee 74%, #fccc0a 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter: drop-shadow(0 12px 32px rgba(0, 57, 166, 0.35));
}

.days-label {
  margin-top: 20px;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.42em;
  padding-left: 0.42em;
  color: var(--mta-yellow);
  text-transform: uppercase;
}

/*
|--------------------------------------------------------------------------
| PAINEL HORÁRIO ESTILO PLACA MTA
|--------------------------------------------------------------------------
*/
.time-card {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-top: 38px;
  padding: 16px 28px;
  border-radius: 6px;
  background: rgba(14, 16, 20, 0.88);
  border: 1px solid rgba(248, 249, 250, 0.14);
  border-top: 3px solid var(--text-sign);
  box-shadow: 0 20px 45px rgba(0, 0, 0, 0.58);
  backdrop-filter: blur(16px);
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
  font-weight: 600;
  line-height: 1;
  font-variant-numeric: tabular-nums;
  color: var(--text-sign);
}

.time-caption {
  margin-top: 6px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.24em;
  color: var(--text-steel);
}

.separator {
  font-family: 'JetBrains Mono', monospace;
  font-size: clamp(24px, 3.5vw, 38px);
  font-weight: 500;
  line-height: 1;
  color: var(--mta-yellow);
  text-shadow: 0 0 12px rgba(252, 204, 10, 0.55);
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
  font-weight: 700;
  letter-spacing: 0.24em;
  padding-left: 0.24em;
  color: var(--text-sign);
}

.date-dot {
  margin: 0 4px;
  color: var(--mta-red);
}

.date-year {
  color: var(--mta-yellow);
}

.arrived-banner {
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.2em;
  color: var(--mta-yellow);
}

.journey-percent {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.2em;
  color: var(--text-steel);
}

/*
|--------------------------------------------------------------------------
| BARRA DE PROGRESSO ESTILO MAPA DE LINHA MTA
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
  font-weight: 600;
  letter-spacing: 0.2em;
  color: var(--text-steel);
}

.endpoint-city {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-family: 'Helvetica Neue', Helvetica, 'Inter', Arial, sans-serif;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.24em;
  color: rgba(248, 249, 250, 0.78);
}

.line-swatch {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  display: inline-block;
}

.line-swatch.is-yellow {
  background: var(--mta-yellow);
}

.line-swatch.is-red {
  background: var(--mta-red);
}

.line-swatch.is-blue {
  background: var(--mta-blue-bright);
}

.endpoint-dest {
  color: var(--mta-yellow);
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
  height: 3px;
  border-radius: 999px;
  background: rgba(248, 249, 250, 0.16);
  transform: translateY(-50%);
}

.progress-fill {
  position: absolute;
  top: 50%;
  left: 0;
  height: 3px;
  border-radius: 999px;
  background: linear-gradient(90deg, #0039a6 0%, #2b7cff 55%, #fccc0a 100%);
  box-shadow:
    0 0 10px rgba(43, 124, 255, 0.65),
    0 0 20px rgba(252, 204, 10, 0.38);
  transform: translateY(-50%);
  transition: width 1s linear;
}

.station-stop {
  position: absolute;
  top: 50%;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #08090b;
  border: 2px solid rgba(248, 249, 250, 0.4);
  transform: translate(-50%, -50%);
  transition:
    border-color 0.3s ease,
    background-color 0.3s ease;
}

.station-stop.is-passed {
  background: #f8f9fa;
  border-color: var(--mta-yellow);
}

.plane {
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%) rotate(90deg);
  width: 24px;
  height: 24px;
  display: grid;
  place-items: center;
  color: #ffffff;
  filter:
    drop-shadow(0 0 8px rgba(252, 204, 10, 0.85))
    drop-shadow(0 0 16px rgba(43, 124, 255, 0.75));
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

@keyframes signalBreathe {
  0%,
  100% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.86;
  }
  50% {
    transform: translate(-50%, -50%) scale(1.06);
    opacity: 1;
  }
}

@keyframes expressPass {
  0% {
    transform: translate3d(0, 0, 0);
  }
  100% {
    transform: translate3d(calc(100vw + 280px), 0, 0);
  }
}

/*
|--------------------------------------------------------------------------
| RESPONSIVO (MOBILE)
|--------------------------------------------------------------------------
*/
@media (max-width: 640px) {
  .trip-header {
    top: 18px;
    left: 16px;
    right: 16px;
    gap: 8px;
  }

  .station-sign {
    gap: 8px;
    padding: 6px 10px 6px 8px;
    min-width: 0;
  }

  .subway-bullets {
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
    letter-spacing: 0.08em;
  }

  .destination-title {
    font-size: 12px;
    letter-spacing: 0.12em;
  }

  .route-pill {
    padding: 5px 9px 5px 6px;
    font-size: 9px;
    letter-spacing: 0.06em;
    gap: 5px;
    flex-shrink: 0;
  }

  .pill-dot {
    width: 15px;
    height: 15px;
    font-size: 9px;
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
  .station-halo,
  .express-streak {
    animation: none;
  }

  .express-streak {
    display: none;
  }
}
</style>
