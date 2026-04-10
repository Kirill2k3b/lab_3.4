<template>
  <div class="card">
    <div class="header">
      <span>{{ formattedDate }}</span>
      <span class="icon">{{ icon }}</span>
    </div>

    <div class="temps">
      <div class="max">🌡️ {{ max }}°C</div>
      <div class="min">❄️ {{ min }}°C</div>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  date: String,
  max: Number,
  min: Number,
  code: Number
});

const formattedDate = computed(() => {
  const d = new Date(props.date);
  return d.toLocaleDateString("ru-RU", {
    weekday: "short",
    day: "numeric",
    month: "short"
  });
});

const icon = computed(() => {
  const c = props.code;

  if (c === 0) return "☀️";
  if ([1, 2].includes(c)) return "🌤️";
  if (c === 3) return "☁️";
  if ([45, 48].includes(c)) return "🌫️";
  if ([51, 53, 55].includes(c)) return "🌦️";
  if ([61, 63, 65].includes(c)) return "🌧️";
  if ([71, 73, 75].includes(c)) return "❄️";
  if (c === 95) return "⛈️";

  return "🌈";
});
</script>

<style scoped>
.card {
  background: linear-gradient(135deg, #74ebd5, #9face6);
  color: white;
  border-radius: 16px;
  padding: 16px;
  margin: 10px auto;
  max-width: 500px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.2);
}

.header {
  display: flex;
  justify-content: space-between;
  font-size: 18px;
}

.icon {
  font-size: 26px;
}

.temps {
  display: flex;
  justify-content: space-between;
  margin-top: 10px;
}
</style>