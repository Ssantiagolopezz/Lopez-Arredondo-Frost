<template>
  <h1>Compra y Venta de Dólares</h1>

  <div class="contpadre">
    <div class="div" v-for="dolar in dolares" :key="dolar.tipodolar">
      <h2>{{ dolar.nombre }}</h2>
      <p>Compra: ${{ dolar.compra }}</p>
      <p>Venta: ${{ dolar.venta }}</p>
    </div>
  </div>

  <h1>Simulador de Compra/Venta</h1>

  <form @submit.prevent="calcular">
    <label>Elija qué tipo de dólar desea:</label>
    <select v-model="tipodolar">
      <option value="">Seleccione un tipo de dólar</option>
      <option value="Oficial">Oficial</option>
      <option value="Blue">Blue</option>
      <option value="Bolsa">Bolsa</option>
      <option value="Mayorista">Mayorista</option>
      <option value="Tarjeta">Tarjeta</option>
      <option value="Cripto">Cripto</option>
      <option value="Contado con liquidación">CCL</option>
    </select>
    <br />

    <label>Ingrese su monto en pesos ($):</label>
    <input type="number" v-model="montopesos" />
    <br />

    <label>Ingrese su monto en dólares (USD):</label>
    <input type="number" v-model="montodolares" />
    <br />

    <label>¿Desea Comprar o Vender?</label>
    <select v-model="opciones">
      <option value="">COMPRAR/VENDER</option>
      <option value="Comprar">COMPRAR</option>
      <option value="Vender">VENDER</option>
    </select>
    <br />

    <input type="submit" value="Consultar" />

  </form>
  <div v-if="totaldolares > 0 && opciones == 'Comprar'">
    <p>Usted puede comprar USD {{ totaldolares }}</p>
  </div>

  <div v-if="totalpesos > 0 && opciones == 'Vender'">
    <p>Usted recibirá ${{ totalpesos }}</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'


const opciones = ref("")
const montodolares = ref(0)
const montopesos = ref(0)
const tipodolar = ref("")
const totaldolares = ref(0)
const totalpesos = ref(0)


const dolares = ref([])


async function calcular() {
  totaldolares.value = 0
  totalpesos.value = 0

  try {
    const respuesta = await axios.get("https://dolarapi.com/v1/dolares");
    console.log("Respuesta de la API:", respuesta.data);

    dolares.value = respuesta.data


    const dolarSeleccionado = dolares.value.find(d => d.nombre === tipodolar.value)

    if (!dolarSeleccionado) {
      console.warn("No se encontró el tipo de dólar seleccionado.")
      return
    }

    const compra = parseFloat(dolarSeleccionado.compra)
    const venta = parseFloat(dolarSeleccionado.venta)

    console.log("Valor de tipodolar:", tipodolar.value);


    if (opciones.value === 'Comprar' && montopesos.value > 0) {
      totaldolares.value = (montopesos.value / venta).toFixed(2)
    } else if (opciones.value === 'Vender' && montodolares.value > 0) {
      totalpesos.value = (montodolares.value * compra).toFixed(2)
    }

  } catch (error) {
    console.error("Error al obtener datos del dólar:", error)
  }
}


onMounted(() => {
  calcular()
})
</script>

<style>
* {
  font-family: Arial, sans-serif;
}

body {
  background-color: rgb(56, 56, 98);
  margin: 0;
}

h1 {
  color: white;
  text-align: center;
  margin-top: 20px;
}

.contpadre {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  padding: 20px;
}

.div {
  border: 2px solid gray;
  width: 250px;
  border-radius: 5px;
  text-align: center;
  margin: 10px;
  padding: 15px;
  background-color: #4a4a7c;
  color: ghostwhite;
  box-shadow: 0 0 8px rgba(0,0,0,0.4);
}

form {
  border: 1px solid white;
  width: 40%;
  color: white;
  padding: 20px;
  margin: 20px auto;
  background-color: #4a4a7c;
  border-radius: 5px;
}

label {
  display: block;
  margin-top: 10px;
}

input, select {
  width: 100%;
  padding: 6px;
  margin-top: 5px;
  margin-bottom: 10px;
  border: none;
  border-radius: 4px;
}
</style>
