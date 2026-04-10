<template>
  <canvas ref="chartRef"></canvas>
</template>

<script setup>
import { onMounted, ref } from "vue";
import Chart from "chart.js/auto";

const props = defineProps({
  dates: Array,
  max: Array,
  min: Array
});

const chartRef = ref(null);

onMounted(() => {
  new Chart(chartRef.value, {
    type: "line",
    data: {
      labels: props.dates,
      datasets: [
        {
          label: "Макс температура",
          data: props.max,
          borderWidth: 3,
          tension: 0.4,
          pointRadius: 5
        },
        {
          label: "Мин температура",
          data: props.min,
          borderWidth: 3,
          tension: 0.4,
          pointRadius: 5
        }
      ]
    },
    options: {
      responsive: true,
      plugins: {
        legend: {
          labels: {
            color: "white"
          }
        }
      },
      scales: {
        x: {
          ticks: { color: "white" }
        },
        y: {
          ticks: { color: "white" }
        }
      }
    }
  });
});
</script>