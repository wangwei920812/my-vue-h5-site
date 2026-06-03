<script setup>
import { RouterView } from 'vue-router';
import Header from './components/Header.vue';
</script>

<template>
  <div class="app-wrapper">
    <Header />
    <main class="main-content">
      <RouterView />
    </main>
  </div>
</template>

<style>
html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

#app {
  width: 100%;
  min-height: 100vh;
}

.app-wrapper {
  min-height: 100vh;
}

.main-content {
  min-height: calc(100vh - 60px);
}
</style>