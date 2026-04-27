<template>
  <div id="cesiumContainer"></div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import * as Cesium from 'cesium'

onMounted(() => {
  Cesium.Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiI0ZDhhMTQ5Yy0yYWI0LTQ4ZGYtYWUwNC00ZTI5NDE2ZWI1YmMiLCJpZCI6NDI0Mjg1LCJpYXQiOjE3NzcyOTc5Nzh9.f8kg1XpAAPXg5qvQY_DU1L9jh6c0jc-6UWaKXElYzpQ'
  
  const viewer = new Cesium.Viewer('cesiumContainer', {
    terrainProvider: new Cesium.EllipsoidTerrainProvider()
  })

viewer.camera.flyHome(0)

  // Optional: improves startup view
  viewer.camera.flyHome(0)
})
</script>

<style>
#cesiumContainer {
  width: 100vw;
  height: 100vh;
  margin: 0;
  padding: 0;
  overflow: hidden;
}
</style>