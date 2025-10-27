<template>
  <div class="container mt-4">
    <h2>Conversor de Temperatura</h2>
    <Conversor />
    <Respuestas />
  </div>
</template>

<script>
import Conversor from './components/Conversor.vue'
import Respuestas from './components/Respuestas.vue'

export default {
  components: {
    Conversor,
    Respuestas
  }
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
  padding: 20px;
}
</style>

