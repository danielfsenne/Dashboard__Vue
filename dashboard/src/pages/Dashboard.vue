<script setup>
import { ref } from "vue"

import AttendantList from "../components/AttendantList.vue"
import AttendantForm from "../components/AttendantForm.vue"
import InfoBox from "../components/InfoBox.vue"
import HistoryForm from "../components/HistoryForm.vue"
import HistoryList from "../components/HistoryList.vue"
import { Calendar, Clock, Phone, User, Mail, MessageCircle } from "lucide-vue-next"


const attendants = ref([
  { nome: "Maria Silva", telefone: "(11) 90000-0000", profissao: "Suporte" },
  { nome: "João Oliveira", telefone: "(11) 98888-0000", profissao: "Atendente" }
])

const history = ref([])

function addAttendant(a) {
  attendants.value.push(a)
}

function addMessage(msg) {
  history.value.push({
    text: msg,
    date: new Date().toLocaleDateString(),
    hour: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
  })
}
</script>

<template>
  <div class="p-6 md:p-12">

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">

      <div class="flex flex-col gap-6">
        <AttendantList :attendants="attendants" />
        <AttendantForm @add="addAttendant" />

        <InfoBox 
          title="Informações Gerais"
          :items="[
            'Total de atendentes: ' + attendants.length,
            'Status: sistema ativo',
            'Prioridade: normal'
          ]"
        />

        <InfoBox 
          title="Configurações"
          :items="[
            'Tema: claro',
            'Notificações: ativadas',
            'Logs: habilitados'
          ]"
        />
      </div>

      <div class="md:col-span-2 flex flex-col gap-6">
        <HistoryForm @newMessage="addMessage" />
        <HistoryList :items="history" />
      </div>
    </div>
  </div>
</template>
