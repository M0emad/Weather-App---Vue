<script setup>
import { RouterView } from 'vue-router'
import SiteNavigation from './components/siteNavigation.vue'
</script>

<template>
  <div class="flex flex-col min-h-screen font-roboto bg-weather-primary">
    <RouterView />
    <SiteNavigation />
  </div>
</template>
