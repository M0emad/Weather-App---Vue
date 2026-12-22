<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>
  <header class="sticky top-0 bg-weather-primary shadow-lg">
    <nav class="container flex flex-col sm:flex-row items-center gap-4 text-white py-6">
      <RouterLink to="/">
        <div class="flex items-center gap-3 flix-1">
          <i> </i>
          <p>The Local Weather</p>
        </div>
      </RouterLink>

      <div class="fa-solid fa-circle-info text-xl hover:text-weather-secondary"></div>
    </nav>
  </header>
</template>
