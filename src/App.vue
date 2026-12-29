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
  destinationMonogram: 'NY',
  editionLabel: 'EDIÇÃO ART DÉCO',
  editionBoard: 'MANHATTAN EXPRESS',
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

interface CitySpark {
  id: number
  left: string
  size: string
  duration: string
  delay: string
  drift: string
  opacity: number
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
const boardCycle = ref(0)

let intervalId: ReturnType<typeof setInterval> | null = null

function replayBoard(): void {
  boardCycle.value += 1
}

const SPARK_COUNT = 48

const citySparks: CitySpark[] = Array.from({ length: SPARK_COUNT }, (_, index) => {
  const left = (((index + 0.5) / SPARK_COUNT) * 96 + ((index % 3) - 1) * 0.8).toFixed(1)
  const size = 3 + ((index * 5) % 5)
  const duration = 15 + ((index * 4) % 10)
  const delay = -((index * 1.91) % duration)
  const driftMagnitude = 16 + ((index * 9) % 24)
  const drift = `${index % 2 === 0 ? driftMagnitude : -driftMagnitude}px`
  const opacity = Number((0.28 + ((index * 3) % 7) * 0.05).toFixed(2))

  return {
    id: index + 1,
    left: `${left}%`,
    size: `${size}px`,
    duration: `${duration}s`,
    delay: `${delay.toFixed(2)}s`,
    drift,
    opacity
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
    <!-- Camada atmosférica Midnight Manhattan & Art Déco -->
    <div class="backdrop" aria-hidden="true">
      <div class="deco-pattern" />
      <div class="manhattan-glow" />
      <div class="amber-ambient" />
      <div class="deco-frame" />

      <!-- Luzes douradas de Manhattan flutuando -->
      <div class="spark-field">
        <span
          v-for="spark in citySparks"
          :key="spark.id"
          class="city-spark"
          :style="{
            left: spark.left,
            width: spark.size,
            height: spark.size,
            animationDuration: spark.duration,
            animationDelay: spark.delay,
            '--drift': spark.drift,
            '--spark-opacity': spark.opacity
          }"
        />
      </div>

      <!-- Silhueta minimalista do skyline de Manhattan no horizonte -->
      <svg
        class="skyline-horizon"
        viewBox="0 0 1440 240"
        preserveAspectRatio="none"
        fill="none"
      >
        <defs>
          <linearGradient id="skylineStroke" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#e6c269" stop-opacity="0" />
            <stop offset="16%" stop-color="#e6c269" stop-opacity="0.5" />
            <stop offset="35%" stop-color="#ffb703" stop-opacity="0.35" />
            <stop offset="58%" stop-color="#e6c269" stop-opacity="0.92" />
            <stop offset="72%" stop-color="#fff2cc" stop-opacity="0.85" />
            <stop offset="88%" stop-color="#c89b3c" stop-opacity="0.45" />
            <stop offset="100%" stop-color="#c89b3c" stop-opacity="0" />
          </linearGradient>
          <linearGradient id="skylineFill" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#131c33" stop-opacity="0.62" />
            <stop offset="100%" stop-color="#06080f" stop-opacity="0" />
          </linearGradient>
        </defs>

        <!-- Massa preenchida do skyline (One WTC + Midtown + Empire State + Chrysler) -->
        <path
          d="M0 226 L120 222 L120 198 L142 198 L142 174 L172 174 L172 152 L202 152 L202 170 L214 170 L224 68 L235 68 L235 22 L235 68 L246 68 L256 170 L268 170 L268 144 L302 144 L302 178 L334 178 L334 206 L446 206 L446 184 L476 184 L476 208 L646 208 L646 162 L686 162 L686 180 L702 180 L702 138 L748 138 L748 188 L776 188 L776 150 L794 150 L794 112 L808 112 L808 76 L816 76 L822 54 L822 18 L822 54 L828 76 L836 76 L836 112 L850 112 L850 150 L868 150 L868 190 L884 190 L884 148 L924 148 L924 184 L946 184 L946 150 L962 150 L962 118 L972 118 L978 96 L984 74 L984 40 L984 74 L990 96 L996 118 L1006 118 L1006 150 L1022 150 L1022 186 L1042 186 L1042 98 L1064 98 L1064 178 L1082 178 L1082 128 L1116 128 L1116 174 L1144 174 L1144 156 L1180 156 L1180 194 L1236 194 L1236 212 L1440 226 L1440 240 L0 240 Z"
          fill="url(#skylineFill)"
        />

        <!-- Contorno luminoso Art Déco -->
        <path
          class="skyline-ridge"
          d="M0 226 L120 222 L120 198 L142 198 L142 174 L172 174 L172 152 L202 152 L202 170 L214 170 L224 68 L235 68 L235 22 L235 68 L246 68 L256 170 L268 170 L268 144 L302 144 L302 178 L334 178 L334 206 L446 206 L446 184 L476 184 L476 208 L646 208 L646 162 L686 162 L686 180 L702 180 L702 138 L748 138 L748 188 L776 188 L776 150 L794 150 L794 112 L808 112 L808 76 L816 76 L822 54 L822 18 L822 54 L828 76 L836 76 L836 112 L850 112 L850 150 L868 150 L868 190 L884 190 L884 148 L924 148 L924 184 L946 184 L946 150 L962 150 L962 118 L972 118 L978 96 L984 74 L984 40 L984 74 L990 96 L996 118 L1006 118 L1006 150 L1022 150 L1022 186 L1042 186 L1042 98 L1064 98 L1064 178 L1082 178 L1082 128 L1116 128 L1116 174 L1144 174 L1144 156 L1180 156 L1180 194 L1236 194 L1236 212 L1440 226"
          stroke="url(#skylineStroke)"
          stroke-width="1.5"
          stroke-linecap="round"
          stroke-linejoin="round"
          vector-effect="non-scaling-stroke"
        />

        <!-- Faróis sutis das torres icônicas -->
        <circle cx="235" cy="22" r="2.2" fill="#fff2cc" opacity="0.7" />
        <circle cx="822" cy="18" r="2.6" fill="#ffb703" opacity="0.9" />
        <circle cx="984" cy="40" r="2.2" fill="#fff2cc" opacity="0.78" />
      </svg>
    </div>

    <!-- Assinatura vertical editorial -->
    <aside class="editorial-rail" aria-hidden="true">
      <span class="editorial-vertical">MANHATTAN · 40.7128° N</span>
    </aside>

    <!-- Cabeçalho comemorativo -->
    <header class="trip-header">
      <div class="deco-seal" aria-hidden="true">
        <span>{{ TRIP_CONFIG.destinationMonogram }}</span>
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
            from="TOUCHDOWN IN MANHATTAN · NEW YORK"
            to="CHEGOU O GRANDE DIA · WELCOME TO NYC"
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
            from="MANHATTAN · NEW YORK"
            to="MANHATTAN · NOVA YORK"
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
  color: var(--text-ivory);
  overflow: hidden;
  isolation: isolate;
}

/*
|--------------------------------------------------------------------------
| BACKDROP & ELEMENTOS MIDNIGHT MANHATTAN ART DÉCO
|--------------------------------------------------------------------------
*/
.backdrop {
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(circle at 50% 42%, rgba(230, 194, 105, 0.13) 0%, rgba(230, 194, 105, 0.03) 36%, transparent 64%),
    radial-gradient(circle at 82% 18%, rgba(255, 183, 3, 0.07) 0%, transparent 44%),
    radial-gradient(circle at 18% 82%, rgba(24, 46, 94, 0.28) 0%, transparent 52%),
    linear-gradient(180deg, #05070d 0%, #0b1121 56%, #06080f 100%);
}

/* Padrão geométrico Art Déco inspirado na coroa do Chrysler Building */
.deco-pattern {
  position: absolute;
  inset: 0;
  opacity: 0.05;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='80' height='80' viewBox='0 0 80 80'%3E%3Cg fill='none' stroke='%23e6c269' stroke-width='0.75'%3E%3Cpath d='M0 80 A40 40 0 0 1 80 80'/%3E%3Cpath d='M10 80 A30 30 0 0 1 70 80'/%3E%3Cpath d='M20 80 A20 20 0 0 1 60 80'/%3E%3Cpath d='M-40 40 A40 40 0 0 1 40 40'/%3E%3Cpath d='M40 40 A40 40 0 0 1 120 40'/%3E%3Cline x1='40' y1='80' x2='40' y2='40'/%3E%3Cline x1='40' y1='80' x2='12' y2='52'/%3E%3Cline x1='40' y1='80' x2='68' y2='52'/%3E%3C/g%3E%3C/svg%3E");
  background-size: 80px 80px;
  mask-image: radial-gradient(circle at 50% 48%, rgba(0, 0, 0, 0.92) 12%, transparent 78%);
}

/* Moldura sutil Art Déco com filetes dourados */
.deco-frame {
  position: absolute;
  inset: 14px;
  border: 1px solid rgba(230, 194, 105, 0.08);
  pointer-events: none;
}

.deco-frame::before,
.deco-frame::after {
  content: '';
  position: absolute;
  inset: 4px;
  border: 1px solid rgba(230, 194, 105, 0.045);
  pointer-events: none;
}

/* Brilho dourado de Manhattan atrás do número */
.manhattan-glow {
  position: absolute;
  top: 44%;
  left: 50%;
  width: clamp(270px, 44vw, 540px);
  height: clamp(270px, 44vw, 540px);
  transform: translate(-50%, -50%);
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(230, 194, 105, 0.2) 0%,
    rgba(255, 183, 3, 0.07) 46%,
    transparent 72%
  );
  filter: blur(20px);
  animation: beaconBreathe 7s ease-in-out infinite;
}

.amber-ambient {
  position: absolute;
  top: 14%;
  right: 12%;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 183, 3, 0.08) 0%, transparent 70%);
  filter: blur(32px);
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
    drop-shadow(0 0 6px rgba(255, 242, 204, 0.65))
    drop-shadow(0 0 16px rgba(230, 194, 105, 0.6))
    drop-shadow(0 0 28px rgba(255, 183, 3, 0.32));
}

/* Luzes douradas da cidade flutuantes */
.spark-field {
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.city-spark {
  position: absolute;
  bottom: -24px;
  border-radius: 50%;
  background: radial-gradient(circle, #fff6d6 0%, #e6c269 55%, rgba(255, 183, 3, 0) 100%);
  opacity: var(--spark-opacity, 0.45);
  box-shadow: 0 0 10px rgba(230, 194, 105, 0.45);
  animation: cityLightsRise linear infinite;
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
  opacity: 0.24;
}

.editorial-vertical {
  writing-mode: vertical-rl;
  font-family: 'Cinzel', serif;
  font-size: 11px;
  letter-spacing: 0.4em;
  color: var(--accent-gold);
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

.deco-seal {
  position: relative;
  width: 38px;
  height: 38px;
  border-radius: 4px;
  border: 1.5px solid rgba(230, 194, 105, 0.85);
  background: linear-gradient(135deg, rgba(230, 194, 105, 0.16) 0%, rgba(200, 155, 60, 0.06) 100%);
  box-shadow:
    0 0 20px rgba(230, 194, 105, 0.22),
    inset 0 0 0 3px rgba(6, 8, 15, 0.7),
    inset 0 0 0 4px rgba(230, 194, 105, 0.35);
  display: grid;
  place-items: center;
  font-family: 'Cinzel', serif;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: var(--accent-gold);
  flex-shrink: 0;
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
  color: var(--accent-gold);
}

.destination-title {
  font-family: 'Cinzel', 'Outfit', serif;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 0.22em;
  color: var(--text-ivory);
}

.route-pill {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 7px 14px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(230, 194, 105, 0.18);
  backdrop-filter: blur(12px);
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.14em;
  color: var(--text-steel);
  cursor: pointer;
  transition:
    border-color 0.2s ease,
    background-color 0.2s ease;
}

.route-pill:hover {
  background: rgba(230, 194, 105, 0.09);
  border-color: rgba(230, 194, 105, 0.5);
}

.route-arrow {
  color: var(--accent-amber);
}

.route-target {
  color: var(--text-ivory);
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
  font-weight: 700;
  line-height: 0.86;
  letter-spacing: -0.055em;
  padding-inline: 0.1em;
  font-variant-numeric: tabular-nums;
  background: linear-gradient(180deg, #ffffff 16%, #f6f1e7 62%, #e6c269 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter: drop-shadow(0 12px 36px rgba(230, 194, 105, 0.24));
}

.days-label {
  margin-top: 20px;
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.42em;
  padding-left: 0.42em;
  color: var(--accent-gold);
  text-transform: uppercase;
}

/*
|--------------------------------------------------------------------------
| RELÓGIO GLASSMORPHIC ART DÉCO
|--------------------------------------------------------------------------
*/
.time-card {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-top: 38px;
  padding: 16px 28px;
  border-radius: 16px;
  background: rgba(12, 18, 34, 0.62);
  border: 1px solid rgba(230, 194, 105, 0.22);
  box-shadow:
    0 20px 45px rgba(0, 0, 0, 0.5),
    inset 0 1px 0 rgba(230, 194, 105, 0.22);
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
  color: var(--text-ivory);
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
  font-weight: 400;
  line-height: 1;
  color: var(--accent-amber);
  text-shadow: 0 0 14px rgba(255, 183, 3, 0.65);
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
  color: var(--text-ivory);
}

.date-dot {
  margin: 0 4px;
  color: var(--accent-amber);
}

.date-year {
  color: var(--accent-gold);
}

.arrived-banner {
  font-family: 'Cinzel', serif;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 0.2em;
  color: var(--accent-gold);
}

.journey-percent {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.2em;
  color: var(--text-steel);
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
  color: var(--text-steel);
}

.endpoint-city {
  font-family: 'Cinzel', serif;
  font-size: 13px;
  letter-spacing: 0.26em;
  color: rgba(246, 241, 231, 0.62);
}

.endpoint-dest {
  color: var(--accent-gold);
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
  background: rgba(255, 255, 255, 0.12);
  transform: translateY(-50%);
}

.progress-fill {
  position: absolute;
  top: 50%;
  left: 0;
  height: 2px;
  border-radius: 999px;
  background: linear-gradient(90deg, #c89b3c 0%, #e6c269 55%, #fff2cc 100%);
  box-shadow:
    0 0 12px rgba(230, 194, 105, 0.75),
    0 0 26px rgba(255, 183, 3, 0.45);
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
  color: #fff6d6;
  filter:
    drop-shadow(0 0 8px rgba(255, 242, 204, 0.95))
    drop-shadow(0 0 18px rgba(230, 194, 105, 0.85));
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

@keyframes beaconBreathe {
  0%,
  100% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.88;
  }
  50% {
    transform: translate(-50%, -50%) scale(1.06);
    opacity: 1;
  }
}

@keyframes cityLightsRise {
  0% {
    transform: translate3d(0, 10vh, 0) scale(0.85);
    opacity: 0;
  }
  15% {
    opacity: var(--spark-opacity, 0.45);
  }
  85% {
    opacity: var(--spark-opacity, 0.45);
  }
  100% {
    transform: translate3d(var(--drift, 20px), -108vh, 0) scale(1.1);
    opacity: 0;
  }
}

/*
|--------------------------------------------------------------------------
| RESPONSIVO (MOBILE)
|--------------------------------------------------------------------------
*/
@media (max-width: 640px) {
  .deco-frame {
    inset: 8px;
  }

  .trip-header {
    top: 20px;
    left: 20px;
    right: 20px;
    gap: 10px;
  }

  .deco-seal {
    width: 34px;
    height: 34px;
    font-size: 11px;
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
    letter-spacing: 0.18em;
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
  .manhattan-glow,
  .city-spark {
    animation: none;
  }

  .city-spark {
    display: none;
  }
}
</style>
