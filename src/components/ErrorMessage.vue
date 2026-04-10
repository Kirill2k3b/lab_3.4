<!-- <template>
  <div>
    <p>Ошибка: {{ message }}</p>
    <button @click="$emit('retry')">Повторить</button>
  </div>
</template>

<script setup>
defineProps({
  message: String
});
</script> -->


<template>
  <div class="error">
    <p>{{ message }}</p>
    <button @click="onRetry">Повторить</button>
  </div>
</template>

<script setup>
defineProps({
  message: String,
  onRetry: Function
});
</script>

<style scoped>
.error {
  background: #fee2e2;
  color: #991b1b;
  padding: 16px;
  border-radius: 8px;
  text-align: center;
}

button {
  margin-top: 10px;
  padding: 8px 12px;
  border: none;
  background: #ef4444;
  color: white;
  border-radius: 6px;
  cursor: pointer;
}
</style>