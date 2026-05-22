<template>
  <div id="app">
    <MainMenu v-if="view === 'menu'" @play="startGame" />

    <SnakeGame v-else @exit="view = 'menu'" @restart="startGame" />
  </div>
</template>

<script>
import MainMenu from './components/MainMenu.vue'
import SnakeGame from './components/SnakeGame.vue'

export default {
  name: 'App',
  components: {
    MainMenu,
    SnakeGame
  },
  data() {
    return {
      view: 'menu'
    }
  },
  methods: {
    startGame() {
      this.view = 'game'
    }
  }
}
</script>

<style>
#app {
  min-height: 100vh;
}
</style>

