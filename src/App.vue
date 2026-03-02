<script setup>
import {ref} from 'vue'

const contador = ref (0)
const number = ref('1')

function incrementarContador() {
  if (contador.value >= 10) {
    contador.value = 10; // Limita o contador a 10
  } else {
    if (contador.value + number.value > 10) {
      contador.value = 10; // Limita o contador a 10
    } else {
      contador.value += number.value;
    }
  }
}
function decrementarContador() {
  if (contador.value < 0) {
  contador.value = 0;
  } else {
    if (contador.value - number.value < 0) {
      contador.value = 0; // Limita o contador a 0
  } else {
    contador.value -= number.value;
  }
}
}


</script>

<template>
  <div class="topo">
    <h1>Contador: {{ contador }}</h1>
  <div class="valor">
    <p>Valor a incrementar/decrementar:</p>
    <input type="number" v-model="number" min="0" max="10">
  </div>
  
<div>
  <button :disabled="contador >= 10" @click="incrementarContador">Incrementar</button>
  <button :disabled="contador <= 0" @click="decrementarContador">Decrementar</button>

</div>
<div v-if="contador == 10" class="maximo">
  <p>Contador atingiu o valor máximo de 10!</p>
</div>
<div v-else-if="contador == 0" class="minimo">
  <p>Contador atingiu o valor mínimo de 0!</p>
</div>
</div>


</template>


<style scoped>

.topo {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 20px;
  text-align: center;
  color: white;
  padding: 20px;
  border-radius: 4px;
}
h1 {
  color: #B266FF;
  font-size: 40px;
}
.valor {
  display: flex;
  gap: 10px;
  align-items: center;
  margin-bottom: 20px;
}
.valor p {
  color: #D1D5DB;
  font-size: 18px;
}
input {
  background-color: #1E1B2E;
  border: 1px solid #A855F7;
  color: white;
  padding: 5px;
  width: 50px; 
  border-radius: 4px;
}

button {
  background-color: #8A2BE2;
  color: white;
  font-size: 20px;
  border: none;
  padding: 10px 20px;
  margin: 10px;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background-color: #A855F7;
}
button:disabled {
  background-color: #927ca8cd;
  cursor: not-allowed;
}
.minimo {
  background-color: #93C5FD;
  color: #2a5c9a;
  font-size: 16px;
  padding: 8px;
  border-radius: 6px;
}
.maximo {
  background-color: #F9A8D4;
  color: #e24697;
  font-size: 16px;
  padding: 8px;
  border-radius: 6px ;
}
</style>
