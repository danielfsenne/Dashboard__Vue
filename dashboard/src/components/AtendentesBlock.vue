<script setup>
import { ref } from "vue"
import { User, Phone } from "lucide-vue-next" 

const attendants = ref([
  { name: "Ana", phone: "16 99728-6788", role: "Suporte" },
  { name: "Carlos", phone: "16 993160-0098", role: "Vendas" }
])

const newAttendant = ref({ name: "", phone: "", role: "" })

function addAttendant() {
  if (newAttendant.value.name && newAttendant.value.phone && newAttendant.value.role) {
    attendants.value.push({ ...newAttendant.value })
    newAttendant.value = { name: "", phone: "", role: "" }
  }
}
</script>

<template>
  <div class="attendant-list">
    <div class="attendant-block glassmorphism">
      <h3>Atendentes</h3>
      <ul>
        <li v-for="(att, idx) in attendants" :key="idx">
          <User class="icon" /> {{ att.name }} - 
          <Phone class="icon" /> {{ att.phone }} ({{ att.role }})
        </li>
      </ul>
    </div>

    <form @submit.prevent="addAttendant" class="form-attendant glassmorphism">
      <div class="input-with-icon">
        <!-- <User class="icon-input" /> -->
        <input v-model="newAttendant.name" placeholder="Nome" />
      </div>
      <div class="input-with-icon">
        <!-- <Phone class="icon-input" /> -->
        <input v-model="newAttendant.phone" placeholder="Telefone" />
      </div>
      <input v-model="newAttendant.role" placeholder="Profissão" />
      <button type="submit">Adicionar</button>
    </form>
  </div>
</template>

<style scoped>
.attendant-list {
  margin-bottom: 20px;
}

.attendant-block {
  padding: 15px 20px;
  border-radius: 12px;
  background: rgba(255 255 255 / 0.7);
  box-shadow: 0 8px 16px rgba(0,0,0,0.08), inset 0 0 10px rgba(255,255,255,0.3);
  margin-bottom: 15px;
}

.attendant-block h3 {
  margin-bottom: 10px;
  color: #b64b4b;
}

.attendant-block ul {
  list-style: none;
  padding: 0;
}

.attendant-block li {
  font-size: 14px;
  color: #333;
  padding: 5px 0;
  display: flex;
  align-items: center;
  gap: 8px;
}

.icon {
  width: 16px;
  height: 16px;
  color: #b64b4b;
}

.form-attendant {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 15px 20px;
  border-radius: 12px;
  background: rgba(255 255 255 / 0.7);
  box-shadow: 0 8px 16px rgba(0,0,0,0.08), inset 0 0 10px rgba(255,255,255,0.3);
}

.input-with-icon {
  position: relative;
}

.icon-input {
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  width: 16px;
  height: 16px;
  color: #b64b4b;
}

.input-with-icon input {
  padding-left: 32px;
}

.form-attendant input {
  padding: 10px 12px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

.form-attendant button {
  padding: 10px;
  border-radius: 8px;
  border: none;
  background-color: #b64b4b;
  color: white;
  font-weight: 600;
  cursor: pointer;
}

.form-attendant button:hover {
  background-color: #993838;
}
</style>
