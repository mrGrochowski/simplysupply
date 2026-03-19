<script setup lang="ts">
// This starter template is using Vue 3 <script setup> SFCs
// Check out https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
<main>
  <HelloWorld msg="Hello Vue 3 + TypeScript + Vite" />
</main>
</template>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

main {
  width:100vw;
  height:100vh;
  background-color: #f3f3f3;
  display:grid;
  align-items: center;
  justify-items: center;
}
</style>
