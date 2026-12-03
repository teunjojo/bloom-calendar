<script setup lang="ts">
import { ref } from 'vue'
import type { Forecast } from '@/types/Forecast'
import FlowerList from '@/components/FlowerList.vue'

const props = defineProps<{
  forecast: Forecast
  loading?: boolean
  editMode?: boolean
}>()

const forecastError = ref<boolean>(false)
const forecastErrorMessage = ref<string>('')

const forecast = ref<Forecast>(props.forecast)
</script>

<template>
  <div class="forecast">
    <div v-if="forecastError" class="error-message mb-3">
      <span class="icon attention-icon"></span>An error occurred: {{ forecastErrorMessage }}
    </div>
    <span class="flex items-center justify-between gap-2 mb-2">
      <h2 class="text-xl font-bold flex-grow">
        {{ forecast.name }}
      </h2>
      <a class="button button-outline button-white max-h-[2rem]" v-if="forecast.blogLink"
        :href="forecast.blogLink" target="_blank" rel="noopener noreferrer">
        <span class="icon forward-icon max-h-[1rem]"></span>
      </a>
    </span>

    <div class="flex flex-col items-stretch justify-between gap-4">
      <div>
        <FlowerList v-if="forecast.flowerOfTheMonth" class="" :flowers="[forecast.flowerOfTheMonth]"
          name="Flower of the Month" />
      </div>
      <div>
        <FlowerList v-if="forecast.bigFlowers" class="big-flower-forecast" :flowers="forecast.bigFlowers"
          name="Big Flowers" />
      </div>
    </div>
  </div>
</template>

<style scoped>
@reference "tailwindcss";

.forecast {
  background: linear-gradient(135deg, var(--tertiary-color), var(--tertiary-color-dark));
  @apply p-3 rounded-2xl text-white;

}

.flower-container img {
  border-radius: 0.5rem;
  background: white;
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

input,
select {
  background: #ffffff40;
  border: solid 2px white;
  border-radius: 12px;
  padding: 0;
}
</style>
