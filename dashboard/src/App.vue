<script setup>
import InfoBox from "./components/InfoBox.vue"
import AtendentesBlock from "./components/AtendentesBlock.vue"
import HistoryForm from "./components/HistoryForm.vue"
import HistoryItem from "./components/HistoryItem.vue"
import { ref } from "vue"

const messages = ref([])

function addMessage(msg) {
  messages.value.unshift(msg) 
}

const infoData = [
  { title: "Informações Gerais", items: ["Atendimentos: 20", "Pendentes: 5", "Online: 3"] },
  { title: "Alertas", items: ["Sistema OK", "Nova atualização disponível"] }
]
</script>

<template>
  <div class="dashboard">
    <div class="left-panel">
      <AtendentesBlock />
      <InfoBox v-for="(info, idx) in infoData" :key="idx" :title="info.title" :items="info.items" />
    </div>

    <div class="right-panel">
      <HistoryForm @add-message="addMessage" />
      <HistoryItem v-for="(msg, idx) in messages" :key="idx" :message="msg" />
    </div>
  </div>
</template>

<style>
.dashboard {
  display: flex;
  height: 100vh;
  gap: 20px;
  padding: 20px;
  font-family: 'Helvetica Neue', Arial, sans-serif;
}

.left-panel {
  width: 400px;             
  position: fixed;
  top: 20px;
  bottom: 20px;
  left: 20px;
  display: flex;
  flex-direction: column;
  gap: 20px;
  overflow-y: auto;
}

.right-panel {
  margin-left: 440px;        
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.history-container {
  display: flex;
  flex-direction: column;
  flex: 1;
  overflow-y: auto;
  gap: 10px;
  scroll-behavior: smooth;
}

@media (max-width: 1024px) {
  .left-panel {
    position: relative;
    width: 100%;
    margin-left: 0;
  }
  .right-panel {
    margin-left: 0;
  }
}
</style>