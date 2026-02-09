<template>
  <div class="start-screen-container">
    <div class="start-screen">
      <div class="title">
        <h1>Larimar</h1>
        <h2 class="subtitle">eine Geschichte deiner Interessen</h2>
      </div>
      <div class="frog"></div>
      <div class="start">
        <router-link to="/menu">
          Geschichte beginnen...
        </router-link>
      </div> 
    </div>
  </div>  
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { Howl } from 'howler'

const audio = ref(null)

onMounted(() => {
  audio.value = new Howl({
    src: new URL('@/assets/audio/frog_sleep.mp3', import.meta.url).href,
    loop: true,
    volume: 1
  })
  audio.value.play()
})

onBeforeUnmount(() => {
  if (audio.value) {
    audio.value.stop()
  }
})
</script>

<style lang="scss" scoped>
.start-screen-container {
  background-color: #030303;
}
</style>