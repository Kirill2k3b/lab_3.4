<template>
  <div>
    <h1>🌦️ Прогноз погоды</h1>

    <!-- 🌍 управление -->
    <div class="controls">
      <select v-model="selectedCity">
        <option disabled value="">Выберите город</option>
        <option v-for="city in cities" :key="city.name" :value="city">
          {{ city.name }}
        </option>
      </select>

      <button @click="loadWeather">Показать</button>

      <button @click="toggleTheme">
        {{ isDark ? "☀️" : "🌙" }}
      </button>
    </div>

    <!-- 📍 название города -->
    <h2 v-if="selectedCity">📍 {{ selectedCity.name }}</h2>

    <Loader v-if="isLoading" />

    <ErrorMessage
      v-else-if="error"
      :message="error"
      @retry="loadWeather"
    />

    <div v-else-if="weather">
      <!-- 📊 график -->
      <div class="chart">
        <WeatherChart
          :dates="weather.time"
          :max="weather.temperature_2m_max"
          :min="weather.temperature_2m_min"
        />
      </div>

      <!-- 🌤️ карточки -->
      <div class="cards">
        <WeatherCard
          v-for="(date, index) in weather.time"
          :key="date"
          :date="date"
          :max="weather.temperature_2m_max[index]"
          :min="weather.temperature_2m_min[index]"
          :code="weather.weathercode[index]"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { fetchWeather } from "./services/weatherService";

import WeatherCard from "./components/WeatherCard.vue";
import WeatherChart from "./components/WeatherChart.vue";
import Loader from "./components/Loader.vue";
import ErrorMessage from "./components/ErrorMessage.vue";

const cities = [
  { name: "Вильнюс", latitude: 54.6872, longitude: 25.2797 },
  { name: "Москва", latitude: 55.7558, longitude: 37.6173 },
  { name: "Берлин", latitude: 52.52, longitude: 13.405 },
  { name: "Париж", latitude: 48.8566, longitude: 2.3522 },
  { name: "Лондон", latitude: 51.5074, longitude: -0.1278 }
];

const selectedCity = ref("");
const weather = ref(null);
const isLoading = ref(false);
const error = ref(null);
const isDark = ref(false);

const loadWeather = async () => {
  if (!selectedCity.value) {
    error.value = "Выберите город";
    return;
  }

  try {
    isLoading.value = true;
    error.value = null;

    const { latitude, longitude } = selectedCity.value;
    const data = await fetchWeather(latitude, longitude);

    weather.value = data.daily;

  } catch (err) {
    error.value = err.message;
  } finally {
    isLoading.value = false;
  }
};

const toggleTheme = () => {
  isDark.value = !isDark.value;
  document.body.classList.toggle("dark");
};
</script>

<style>
body {
  font-family: Arial;
  background: #f5f7fa;
}

h1 {
  text-align: center;
}

h2 {
  text-align: center;
  margin-top: 10px;
  opacity: 0.8;
}

.controls {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin: 20px;
}

select, button {
  padding: 8px;
  border-radius: 6px;
  border: none;
}

button {
  background: #3498db;
  color: white;
  cursor: pointer;
}

.chart {
  max-width: 800px;
  margin: 0 auto;
}

/* 🔥 сетка карточек */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 15px;
  padding: 20px;
}

/* 🌙 темная тема */
body.dark {
  background: #121212;
  color: white;
}
</style>