<template>
  <nav
    class="fixed top-0 w-full z-50 transition-all duration-500"
    :class="scrolled ? 'shadow-lg shadow-amber-900/20' : 'bg-transparent'"
  >
    <!-- Gradient background (แสดงเมื่อ scroll) -->
    <transition name="fade">
      <div v-if="scrolled" class="absolute inset-0">
        <div
          class="absolute inset-0 bg-gradient-to-r from-amber-600 via-amber-500 to-orange-400"
        ></div>
        <div class="absolute inset-0 bg-gradient-to-b from-white/15 to-transparent"></div>
        <div
          class="absolute bottom-0 left-0 right-0 h-px bg-gradient-to-r from-transparent via-amber-200/50 to-transparent"
        ></div>
      </div>
    </transition>

    <div class="relative max-w-7xl mx-auto px-6 h-16 flex items-center justify-between">
      <!-- Logo -->
      <div class="flex rounded-xl shadow-sm hover:shadow-xl border border-stone-100 bg-white/95">
        <div class="flex items-center">
          <img :src="KhageeLogo" alt="Khagee" class="h-12 w-auto object-contain" />
        </div>
      </div>

      <!-- Menu Desktop -->
      <div class="hidden md:flex items-center gap-8 text-sm text-white/90">
        <a href="#" class="hover:text-white transition-colors drop-shadow">สำรวจ</a>
        <a href="#" class="hover:text-white transition-colors drop-shadow">แพ็คเกจ</a>
        <a href="#" class="hover:text-white transition-colors drop-shadow">รีวิว</a>
        <a href="#" class="hover:text-white transition-colors drop-shadow">ติดต่อ</a>
      </div>

      <!-- CTA Button -->
      <button
        class="font-semibold text-sm px-5 py-2 rounded-full transition-all duration-300 shadow-md"
        :class="
          scrolled
            ? 'bg-white/95 text-amber-600 hover:bg-white shadow-amber-900/20'
            : 'bg-white/20 text-white hover:bg-white/30 border border-white/40'
        "
      >
        จองเดี๋ยวนี้
      </button>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import KhageeLogo from '@/assets/Khagee_logo.png'

const scrolled = ref(false)

function handleScroll() {
  scrolled.value = window.scrollY > 50
}

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
