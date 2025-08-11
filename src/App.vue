<script setup>
import { ref } from 'vue'

const message = ref('hello vue!')
</script>

<template>
  <div class="container">
    <h1>{{ message }}</h1>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background-color: #f0f0f0;
}

h1 {
  font-size: 3rem;
  color: #42b883;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
}
</style>