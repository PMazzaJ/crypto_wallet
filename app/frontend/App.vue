<!-- app/frontend/App.vue -->
<template>
  <div>
    <h1>Vue App!</h1>
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/about">About</router-link>
    </nav>
    <router-view />
  </div>
</template>

<script setup>
</script>

<style lang="scss" scoped>
h1 { color: red; }
nav { margin-bottom: 1em; }
router-link { margin: 0 0.5em; }
</style>