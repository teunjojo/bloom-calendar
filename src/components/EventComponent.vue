<script setup lang="ts">
import type { PikminEvent } from '@/types/PikminEvent'
import { onMounted, ref, watch } from 'vue'
import PikminList from './PikminList.vue'

const props = defineProps<{
  pikminEvent: PikminEvent
  loading?: boolean
}>()

const emit = defineEmits([
  'eventEnded',
  'eventStarted',
  'eventUpdated',
  'eventRemoved',
])

const event = ref<PikminEvent>(props.pikminEvent)

const dateNow = ref<Date>(new Date())

const remainingTime = ref<string>('')
const isFullscreen = ref<boolean>(false)
const fullscreenImageUrl = ref<string>('')

const eventLoading = ref<boolean>(props.loading || false)
const eventError = ref<boolean>(false)
const eventErrorMessage = ref<string>('')

const eventEnded = ref<boolean>(false)
const eventStarted = ref<boolean>(false)

function formatDate(date: Date, endDate?: boolean): string {
  if (endDate) {
    date.setTime(date.getTime() - 1)
  }
  const datePart = date.toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
  })

  const timePart = date.toLocaleTimeString(navigator.languages, {
    hour: '2-digit',
    minute: '2-digit',
  })

  return `${datePart} ${timePart}`
}

function calculateRemainingTime(date: Date): string {
  const maxParts = 3

  const now = new Date()
  let diff = Math.max(0, date.getTime() - now.getTime()) / 1000 // difference in seconds

  const units = new Map<string, number>([
    ['d', 86400],
    ['h', 3600],
    ['m', 60],
    ['s', 1],
  ])

  // units to array for indexing
  const entries = Array.from(units.entries())
  const parts: string[] = []

  for (let i = 0; i < entries.length; i++) {
    const entry = entries[i]
    if (!entry) continue
    const [label, value] = entry

    const amount = Math.floor(diff / value)
    diff %= value

    if (amount > 0 || parts.length > 0 || i == entries.length - 1) {
      parts.push(`${amount}${label}`)
    }

    if (parts.length >= maxParts) break
  }
  return parts.join(' ')
}

function updateRemainingTime() {
  if (new Date(event.value.startDate) <= new Date(dateNow.value)) {
    if (!eventStarted.value) {
      eventStarted.value = true
      console.log(
        `Event: '${event.value.name}':${event.value.id} started at ${new Date()}`,
      )
      emit('eventStarted')
    }
    remainingTime.value = calculateRemainingTime(new Date(event.value.endDate))
  } else {
    remainingTime.value = calculateRemainingTime(
      new Date(event.value.startDate),
    )
  }

  if (new Date(event.value.endDate) <= new Date(dateNow.value)) {
    if (!eventEnded.value) {
      eventEnded.value = true
      console.log(
        `Event: '${event.value.name}':${event.value.id} ended started at ${new Date()}`,
      )
      emit('eventEnded')
    }
  }
}

function startPreciseInterval() {
  function scheduleNextTick() {
    const now = Date.now()
    const next = Math.ceil(now / 1000) * 1000 // next whole second
    const delay = next - now

    setTimeout(() => {
      dateNow.value = new Date()
      updateRemainingTime()
      scheduleNextTick()
    }, delay)
  }

  scheduleNextTick()
}

watch(props.pikminEvent, (_event) => {
  event.value = _event
})

onMounted(() => {
  updateRemainingTime()
  startPreciseInterval()
})
</script>

<template>
  <div
    v-if="eventLoading"
    class="event-container"
    :class="{ 'grayed-out': dateNow < new Date(event.startDate) }"
  >
    <span class="mb-2 flex items-center justify-between gap-2">
      <h2 class="grow text-xl font-bold text-transparent">Loading Event</h2>
      <div class="button">
        <span class="icon flip-icon spinning-icon"></span>
      </div>
    </span>

    <div class="flex justify-between">
      <div class="text-sm text-transparent">Loading Event Start/End Date</div>
      <div class="countdown rounded-full text-xs text-transparent">
        ??d ??h ??m
      </div>
    </div>
  </div>
  <div
    v-else
    class="event-container"
    :class="{ 'grayed-out': dateNow < new Date(event.startDate) }"
  >
    <div v-if="eventError" class="error-message mb-3">
      <span class="icon attention-icon"></span>An error occurred:
      {{ eventErrorMessage }}
    </div>
    <div class="px-2">
      <span class="mb-2 flex items-center justify-between gap-2">
        <h2 class="grow text-lg font-bold">
          {{ event.name }}
        </h2>
        <a
          class="button-outline button-white button max-h-8"
          v-if="event.blogLink"
          :href="event.blogLink"
          target="_blank"
          rel="noopener noreferrer"
        >
          <span class="icon forward-icon max-h-4"></span>
        </a>
      </span>
      <div class="flex items-start justify-between">
        <div class="flex flex-col">
          <div v-if="new Date(event.startDate) > dateNow" class="text-sm">
            From {{ formatDate(new Date(event.startDate)) }}
          </div>
          <div class="text-sm">
            Until {{ formatDate(new Date(event.endDate), true) }}
          </div>
        </div>
        <div class="countdown rounded-full text-xs">{{ remainingTime }}</div>
      </div>
    </div>
    <div>
      <div
        v-if="event.images.length > 0"
        class="mt-3 flex flex-col items-center gap-1 rounded-xl bg-[#E0F2F2] p-2"
      >
        <span
          class="shadow-inward mb-2 rounded-full border-2 border-teal-500 px-3 font-bold text-teal-600"
          >Event Images</span
        >
        <div class="flex flex-wrap items-center justify-around gap-2">
          <div
            v-for="image in event.images"
            :key="image.id"
            class="event-image w-32"
          >
            <div class="relative overflow-hidden rounded-xl">
              <img
                class="max-h-full max-w-full cursor-zoom-in shadow-xl"
                :src="image.imageUrl"
                @click="
                  (() => {
                    fullscreenImageUrl = image.imageUrl
                    isFullscreen = true
                  })()
                "
                alt="Event image"
              />
              <div
                class="pointer-events-none absolute top-0 right-0 bottom-0 left-0 flex items-center justify-center bg-black/30 pointer-fine:hidden"
              >
                <div class="">
                  <span
                    class="icon zoom-in-icon button-white block h-10 w-10"
                  ></span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div>
      <div
        class="mt-5 flex flex-col items-center gap-1 rounded-xl bg-amber-100 p-2"
        v-if="
          event.eventDecor.filter((eventDecor) => eventDecor.status === 'NEW')
            .length > 0
        "
      >
        <span
          class="mb-2 rounded-full border-2 border-amber-500 px-3 font-bold text-amber-600"
          >New Decor Pikmin</span
        >
        <div class="flex w-full flex-wrap justify-around gap-2">
          <PikminList
            v-for="eventDecor in event.eventDecor.filter(
              (eventDecor) => eventDecor.status === 'NEW',
            )"
            :key="eventDecor.id"
            :name="eventDecor.decor.name"
            :type="eventDecor.decor.type"
            :overview="eventDecor.overview"
            class="shadow-xl"
          ></PikminList>
        </div>
      </div>
    </div>
    <div>
      <div
        class="mt-5 flex flex-col items-center gap-1 rounded-xl bg-amber-100 p-2"
        v-if="
          event.eventDecor.filter(
            (eventDecor) => eventDecor.status === 'RETURNING',
          ).length > 0
        "
      >
        <span
          class="mb-2 rounded-full border-2 border-amber-500 px-3 font-bold text-amber-600"
          >Returning Decor Pikmin</span
        >
        <div class="flex w-full flex-wrap justify-around gap-2">
          <PikminList
            v-for="eventDecor in event.eventDecor.filter(
              (eventDecor) => eventDecor.status === 'RETURNING',
            )"
            :key="eventDecor.id"
            :name="eventDecor.decor.name"
            :type="eventDecor.decor.type"
            :overview="eventDecor.overview"
            class="shadow-xl"
          ></PikminList>
        </div>
      </div>
    </div>
  </div>
  <!-- fullscreen popup modal-->
  <div
    class="fullscreen-popup cursor-zoom-out"
    :style="{
      opacity: isFullscreen ? '1' : '0',
      pointerEvents: isFullscreen ? 'auto' : 'none',
    }"
    @click="isFullscreen = false"
  >
    <img
      class="fullscreen-image"
      :class="isFullscreen ? 'popin' : 'popout'"
      :src="fullscreenImageUrl"
    />
  </div>
</template>

<style scoped>
@reference "tailwindcss";

.event-container {
  @apply rounded-2xl bg-linear-to-r from-(--primary-color) to-(--secondary-color) p-3 text-white;
}

input,
select {
  background: #ffffff40;
  border: solid 2px white;
  border-radius: 12px;
  padding: 0;
}

input::placeholder {
  color: #00000060;
  text-align: center;
}

.grayed-out {
  --primary-color: var(--gray-500);
  --primary-color-dark: var(--gray-550);
  @apply to-(--primary-color-dark);
}

.countdown {
  font-family: 'Courier New', Courier, monospace;
  font-weight: bold;
  background-color: white;
  color: var(--primary-color);
  padding: 0 0.4rem;
  height: 1.4em;
  text-wrap: nowrap;
}

.fullscreen-popup {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  transition: opacity 0.3s;
  z-index: 1000;
}

.fullscreen-image {
  max-width: 90%;
  max-height: 90%;
  border-radius: 1rem;
}

.dialog {
  background: var(--primary-color);
  box-shadow: 0px 0px 12px black;
  border-radius: 12px;
  padding: 1rem;
  color: white;
}

.code-block {
  background: #00000040;
  padding: 3px;
  border-radius: 3px;
}

.popin {
  animation: popIn 0.3s;
}

.popout {
  animation: popOut 0.3s;
}

@keyframes popIn {
  from {
    transform: scale(0);
  }

  to {
    transform: scale(1);
  }
}

@keyframes popOut {
  from {
    transform: scale(1);
  }

  to {
    transform: scale(0);
  }
}
</style>
