<template>
  <ThreeModelViewer :model-url="modelUrl" />
</template>

<script setup>
import ThreeModelViewer from './components/ThreeModelViewer.vue'

// Example GLB model of a shoe (Fashion/Clothing related)
const modelUrl = 'https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/MaterialsVariantsShoe/glTF-Binary/MaterialsVariantsShoe.glb'
</script>

<style>
/* Reset global styles */
body {
  margin: 0;
  padding: 0;
  overflow: hidden;
}
#app {
  width: 100vw;
  height: 100vh;
}
</style>
