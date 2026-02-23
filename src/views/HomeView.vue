<script setup lang="ts">
import TheWelcome from '../components/TheWelcome.vue'
import NavBar from '@/modules/shared/tool-bar/NavBar.vue'
</script>

<template>
  <NavBar />
  <main class="min-h-screen bg-stone-50 font-sans overflow-x-hidden">
    <TheWelcome />
  </main>
</template>
