<template>
  <div>
    <div class="mb-3">
      <label>Ingrese Temperatura °C: </label>
      <input 
        type="number" 
        v-model="celsius"
        class="form-control d-inline-block w-auto ms-2"
        placeholder="Ingrese valor"
      />
    </div>

    <!-- Solo se muestran si hay algo ingresado -->
    <p v-if="celsius !== ''" :style="{ color: colorTexto }">
      Conv Temperatura °F: {{ fahrenheit }}
    </p>
    <p v-if="celsius !== ''" :style="{ color: colorTexto }">
      Conv Temperatura °K: {{ kelvin }}
    </p>
  </div>
</template>

<script>
export default {
  name: 'Conversor',
  data() {
    return {
      celsius: '' // empieza vacío
    }
  },
  computed: {
    fahrenheit() {
      return (this.celsius * 9/5 + 32).toFixed(2)
    },
    kelvin() {
      return (parseFloat(this.celsius) + 273.15).toFixed(2)
    },
    colorTexto() {
      const valor = parseFloat(this.celsius)
      if (isNaN(valor)) return 'black'
      if (valor <= 0) return 'blue'
      else if (valor < 15) return 'magenta'
      else return 'red'
    }
  }
}
</script>

<style scoped>
label {
  font-weight: bold;
}
</style>
