<script setup>
import { ref, reactive, computed } from "vue";
import Alerta from "./components/Alerta.vue";
import Spinner from "./components/Spinner.vue";
import useCripto from "./Composables/useCripto";
import Cotizacion from "./components/Cotizacion.vue";

const {
  monedas,
  cryptomonedas,
  cargando,
  cotizacion,
  obtenerCotizacion,
  mostrarResultado,
} = useCripto();

const error = ref("");
const cotizar = reactive({
  moneda: "",
  cryptomoneda: "",
});

const cotizarCrypto = () => {
  //validar que cotizar este lleno
  if (Object.values(cotizar).includes("")) {
    error.value = "Todos los campos son obligatorios";
    return;
  }
  error.value = "";
  obtenerCotizacion(cotizar);
};
</script>

<template>
  <div class="contenedor">
    <h1 class="titulo"><span>Cryptocurrency Price</span> Calculator</h1>

    <div class="contenido">
      <Alerta v-if="error">{{ error }}</Alerta>
      <form class="formulario" @submit.prevent="cotizarCrypto">
        <div class="campo">
          <label for="moneda">Moneda:</label>
          <select id="moneda" v-model="cotizar.moneda">
            <option value="">--Selecciona--</option>
            <option v-for="moneda in monedas" :value="moneda.codigo">
              {{ moneda.texto }}
            </option>
          </select>
        </div>

        <div class="campo">
          <label for="cryptomoneda">Cryptomoneda:</label>
          <select id="cryptomoneda" v-model="cotizar.cryptomoneda">
            <option value="">--Selecciona--</option>
            <option
              v-for="cryptomoneda in cryptomonedas"
              :value="cryptomoneda.CoinInfo.Name"
            >
              {{ cryptomoneda.CoinInfo.FullName }}
            </option>
          </select>
        </div>

        <input type="submit" value="Cotizar" />
      </form>

      <Spinner v-if="cargando" />
      <Cotizacion v-if="mostrarResultado" :cotizacion="cotizacion" />
    </div>
  </div>
</template>
