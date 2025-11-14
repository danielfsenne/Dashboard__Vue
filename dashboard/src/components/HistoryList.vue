<script setup>
import HistoryItem from "./HistoryItem.vue"

defineProps({
  items: Array
})
</script>

<template>
  <div class="flex flex-col gap-4">
    <HistoryItem 
      v-for="(msg, index) in items"
      :key="index"
      :message="msg"
    />
  </div>
</template>
