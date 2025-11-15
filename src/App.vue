<script>
import Calculadora from "./components/Calculadora.vue"

export default {
  components: { Calculadora }
}
</script>

<template>
  <div class="container">
    <h1>Calculadora Aritmética com VueJS</h1>
    <Calculadora />
  </div>
</template>

<style>
.container {
  max-width: 500px;
  margin: 40px auto;
  text-align: center;
  font-family: Arial;
}
</style>
