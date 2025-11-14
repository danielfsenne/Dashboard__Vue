<script setup>
import { ref } from "vue"
const emit = defineEmits(["add-message"])
const newMessage = ref("")

function submitMessage() {
  if (newMessage.value.trim() !== "") {
    const now = new Date()
    const message = {
      text: newMessage.value,
      date: now.toLocaleDateString("pt-BR"),   
      hour: now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) 
    }
    emit("add-message", message)
    newMessage.value = ""
  }
}
</script>

<template>
  <form @submit.prevent="submitMessage" class="form-input glassmorphism">
    <input 
      v-model="newMessage" 
      placeholder="Digite uma nova mensagem..." 
    />
    <button type="submit">Enviar</button>
  </form>
</template>

<style scoped>
.form-input {
  display: flex;
  gap: 10px;
  padding: 15px 20px;
  border-radius: 12px;
  background: rgba(255 255 255 / 0.7);
  box-shadow: 0 8px 16px rgba(0,0,0,0.08), inset 0 0 10px rgba(255,255,255,0.3);
}

.form-input input {
  flex: 1;
  padding: 10px 14px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

.form-input button {
  padding: 10px 16px;
  border-radius: 8px;
  border: none;
  background-color: #b64b4b;
  color: white;
  cursor: pointer;
}
.form-input button:hover {
  background-color: #993838;
}
</style>
