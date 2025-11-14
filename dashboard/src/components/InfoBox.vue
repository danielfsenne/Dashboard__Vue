<script setup>
defineProps({
  title: String,
  items: Array
})
</script>

<template>
  <div class="info-block glassmorphism">
    <h3>{{ title }}</h3>
    <ul>
      <li v-for="(item, index) in items" :key="index">{{ item }}</li>
    </ul>
  </div>
</template>

<style scoped>
.info-block {
  padding: 20px;
  border-radius: 14px;
  background: rgba(255 255 255 / 0.75);
  box-shadow: 0 10px 25px rgba(0,0,0,0.08), inset 0 0 15px rgba(255,255,255,0.3);
  margin-bottom: 20px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.info-block:hover {
  transform: translateY(-3px);
  box-shadow: 0 14px 28px rgba(0,0,0,0.12), inset 0 0 15px rgba(255,255,255,0.35);
}
</style>
