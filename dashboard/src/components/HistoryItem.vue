<script setup>
import { Calendar, Clock, MessageCircle } from "lucide-vue-next"
defineProps({ message: Object })
</script>

<template>
  <div class="history-item">
    <div class="history-card glassmorphism">
      <div class="history-header">
        <div class="history-title">
          <MessageCircle size="16" /> Mensagem
        </div>
        <div class="history-meta">
          <span class="meta-item">
            <Calendar size="14" color="#b64b4b" />
            {{ message.date }}
          </span>
          <span class="meta-item">
            <Clock size="14" color="#b64b4b" />
            {{ message.hour }}
          </span>
        </div>
      </div>
      <p class="history-text">{{ message.text }}</p>
    </div>
  </div>
</template>

<style scoped>
.history-item {
  margin-bottom: 12px;
}

.history-card {
  padding: 15px 20px;
  border-radius: 12px;
  background: rgba(255 255 255 / 0.7);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.history-card:hover {
  transform: translateY(-2px);
}

.history-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.history-title {
  font-weight: 700;
  color: #b64b4b;
  display: flex;
  align-items: center;
  gap: 6px;
}

.history-meta {
  display: flex;
  gap: 10px;
  font-size: 12px;
  color: #b64b4b;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 4px;
}

.history-text {
  font-size: 14px;
  color: #333;
  line-height: 1.3;
}
</style>
