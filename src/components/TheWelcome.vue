<template>
  <!-- Hero Section -->
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden">
    <!-- Slideshow Background -->
    <transition-group name="slide-fade">
      <div
        v-for="(slide, index) in slides"
        :key="index"
        v-show="currentSlide === index"
        class="absolute inset-0"
      >
        <img :src="slide.image" :alt="slide.title" class="w-full h-full object-cover" />
        <div class="absolute inset-0" :class="slide.overlay"></div>
        <div
          class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent"
        ></div>
      </div>
    </transition-group>

    <div class="absolute bottom-32 left-20 text-6xl opacity-15 -rotate-12 select-none">🌿</div>

    <!-- Hero Content -->
    <div class="relative z-10 text-center px-6 max-w-4xl mx-auto">
      <div
        class="inline-flex items-center gap-2 bg-white/10 backdrop-blur-sm text-emerald-200 text-sm px-4 py-2 rounded-full mb-6 border border-white/20"
      >
        <span>✨</span>
        <span>สัมผัสธรรมชาติแท้ๆ กับเรา</span>
      </div>

      <!-- Animated Title per Slide -->
      <transition name="title-slide" mode="out-in">
        <div :key="currentSlide">
          <h1 class="text-5xl md:text-7xl font-bold text-white leading-tight mb-4">
            {{ currentSlideData.title }}<br />
            <span class="text-emerald-300">{{ currentSlideData.highlight }}</span>
          </h1>
          <p class="text-emerald-100 text-lg md:text-xl max-w-2xl mx-auto mb-10 leading-relaxed">
            {{ currentSlideData.desc }}
          </p>
        </div>
      </transition>

      <div class="flex flex-col sm:flex-row gap-4 justify-center">
        <button
          class="bg-emerald-400 hover:bg-emerald-300 text-emerald-950 font-bold px-8 py-4 rounded-full text-lg transition-all hover:scale-105 shadow-lg shadow-emerald-900/50"
        >
          สำรวจเส้นทาง 🗺️
        </button>
        <button
          class="border border-white/30 text-white hover:bg-white/10 px-8 py-4 rounded-full text-lg transition-all backdrop-blur-sm"
        >
          ดูรีวิวจากนักเดินทาง
        </button>
      </div>

      <!-- Slide Dots -->
      <div class="flex justify-center gap-3 mt-10">
        <button
          v-for="(_, index) in slides"
          :key="index"
          @click="goToSlide(index)"
          class="h-2 rounded-full transition-all duration-300"
          :class="
            currentSlide === index ? 'w-8 bg-emerald-300' : 'w-2 bg-white/30 hover:bg-white/50'
          "
        ></button>
      </div>

      <!-- Stats -->
      <div class="mt-10 grid grid-cols-3 gap-8 max-w-lg mx-auto">
        <div class="text-center">
          <div class="text-3xl font-bold text-white">50+</div>
          <div class="text-emerald-300 text-sm mt-1">เส้นทางธรรมชาติ</div>
        </div>
        <div class="text-center border-x border-white/20">
          <div class="text-3xl font-bold text-white">10K+</div>
          <div class="text-emerald-300 text-sm mt-1">นักเดินทาง</div>
        </div>
        <div class="text-center">
          <div class="text-3xl font-bold text-white">4.9⭐</div>
          <div class="text-emerald-300 text-sm mt-1">คะแนนรีวิว</div>
        </div>
      </div>
    </div>

    <!-- Wave bottom -->
    <div class="absolute bottom-0 left-0 w-full">
      <svg viewBox="0 0 1440 80" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path
          d="M0 80L60 69.3C120 59 240 37 360 32C480 27 600 37 720 42.7C840 48 960 48 1080 42.7C1200 37 1320 27 1380 21.3L1440 16V80H1380C1320 80 1200 80 1080 80C960 80 840 80 720 80C600 80 480 80 360 80C240 80 120 80 60 80H0Z"
          fill="#fafaf9"
        />
      </svg>
    </div>
  </section>

  <!-- Features Section -->
  <section class="py-24 px-6 bg-stone-50">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <span class="text-emerald-600 font-semibold text-sm uppercase tracking-widest"
          >ทำไมต้องเลือกเรา</span
        >
        <h2 class="text-4xl md:text-5xl font-bold text-stone-800 mt-3 mb-4">จุดเด่นของ Khagee</h2>
        <p class="text-stone-500 max-w-xl mx-auto text-lg">
          เราคัดสรรทุกเส้นทางอย่างพิถีพิถัน เพื่อให้คุณได้สัมผัสธรรมชาติอย่างแท้จริงและปลอดภัย
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(feature, index) in features"
          :key="feature.title"
          :ref="(el) => setRef(featureRefs, el, index)"
          class="group bg-white rounded-3xl p-8 shadow-sm hover:shadow-xl border border-stone-100 transition-all duration-500 hover:-translate-y-2"
          :class="featureVisible[index] ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'"
          :style="{ transitionDelay: featureVisible[index] ? `${index * 100}ms` : '0ms' }"
        >
          <div
            class="w-14 h-14 rounded-2xl flex items-center justify-center text-2xl mb-5 group-hover:scale-110 transition-transform duration-300"
            :class="feature.bgColor"
          >
            {{ feature.icon }}
          </div>
          <h3 class="text-xl font-bold text-stone-800 mb-3">{{ feature.title }}</h3>
          <p class="text-stone-500 leading-relaxed">{{ feature.description }}</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Destinations Section -->
  <section class="py-24 px-6 bg-emerald-950">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <span class="text-emerald-400 font-semibold text-sm uppercase tracking-widest"
          >จุดหมายยอดนิยม</span
        >
        <h2 class="text-4xl md:text-5xl font-bold text-white mt-3">เส้นทางที่คุณไม่ควรพลาด</h2>
      </div>

      <div class="grid md:grid-cols-3 gap-6">
        <div
          v-for="(dest, index) in destinations"
          :key="dest.name"
          :ref="(el) => setRef(destRefs, el, index)"
          class="group relative rounded-3xl overflow-hidden cursor-pointer transition-all duration-700"
          :class="destVisible[index] ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-16'"
          :style="{ transitionDelay: destVisible[index] ? `${index * 150}ms` : '0ms' }"
        >
          <div class="h-80 flex items-end p-6 relative" :style="{ background: dest.gradient }">
            <div
              class="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent group-hover:from-black/80 transition-all duration-300"
            ></div>
            <div
              class="absolute top-6 left-0 right-0 text-center text-5xl select-none group-hover:scale-110 transition-transform duration-300"
            >
              {{ dest.emoji }}
            </div>
            <div class="relative z-10 w-full">
              <span
                class="bg-emerald-400/20 text-emerald-300 text-xs px-3 py-1 rounded-full border border-emerald-400/30"
              >
                {{ dest.tag }}
              </span>
              <h3 class="text-white text-2xl font-bold mt-2">{{ dest.name }}</h3>
              <p class="text-stone-300 text-sm mt-1">{{ dest.location }}</p>
              <div class="flex items-center justify-between mt-3">
                <span class="text-emerald-300 font-bold">{{ dest.price }}</span>
                <button
                  class="bg-white/20 hover:bg-white/40 backdrop-blur-sm text-white text-sm px-4 py-2 rounded-full transition-all border border-white/20 group-hover:translate-x-1 duration-300"
                >
                  ดูเพิ่มเติม →
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA Section -->
  <section
    class="py-24 px-6 bg-gradient-to-br from-emerald-600 to-teal-600 relative overflow-hidden"
  >
    <div class="absolute top-0 right-0 text-9xl opacity-10 select-none">🌲</div>
    <div class="absolute bottom-0 left-0 text-8xl opacity-10 select-none">🍃</div>
    <div class="max-w-3xl mx-auto text-center relative z-10">
      <h2 class="text-4xl md:text-5xl font-bold text-white mb-6">พร้อมออกเดินทางแล้วหรือยัง?</h2>
      <p class="text-emerald-100 text-xl mb-10">
        จองทริปธรรมชาติของคุณวันนี้ รับส่วนลด 15% สำหรับการจองล่วงหน้า
      </p>
      <button
        class="bg-white text-emerald-700 font-bold px-10 py-5 rounded-full text-xl hover:bg-stone-100 transition-all hover:scale-105 shadow-xl"
      >
        เริ่มวางแผนการเดินทาง 🌿
      </button>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-emerald-950 text-stone-400 py-12 px-6">
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-4">
      <div class="flex items-center gap-2">
        <span class="text-2xl">🌿</span>
        <span class="text-white font-bold text-lg">Khagee</span>
      </div>
      <p class="text-sm">© 2025 Khagee. สงวนลิขสิทธิ์ทุกประการ</p>
      <div class="flex gap-6 text-sm">
        <a href="#" class="hover:text-white transition-colors">นโยบาย</a>
        <a href="#" class="hover:text-white transition-colors">เงื่อนไข</a>
        <a href="#" class="hover:text-white transition-colors">ติดต่อ</a>
      </div>
      <SocialLinks />
    </div>
  </footer>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import type { ComponentPublicInstance } from 'vue'
import SocialLinks from '@/modules/shared/social-links.vue/SocialLinks.vue'
import slideMountain from '@/assets/pic/mountain-01.jpg'
import slideSea from '@/assets/pic/mountain-02.jpg'
import slideForest from '@/assets/pic/mountain-03.webp'

// ===== SLIDESHOW =====
interface Slide {
  title: string
  highlight: string
  desc: string
  image: string
  overlay: string
}

const slides: Slide[] = [
  {
    title: 'หลีกหนีสู่',
    highlight: 'ป่าเขาที่บริสุทธิ์',
    desc: 'ค้นพบความงามของป่าเขา น้ำตก และธรรมชาติที่ยังคงบริสุทธิ์',
    image: slideMountain,
    overlay: 'bg-emerald-950/60',
  },
  {
    title: 'สัมผัส',
    highlight: 'ทะเลสีครามใส',
    desc: 'ดำน้ำ พักผ่อน และเพลิดเพลินกับชายหาดและอ่าวสวยงาม',
    image: slideSea,
    overlay: 'bg-teal-950/60',
  },
  {
    title: 'นอนใต้ดาว',
    highlight: 'กลางป่าลึก',
    desc: 'แคมป์ปิ้งท่ามกลางธรรมชาติ หายใจรับอากาศบริสุทธิ์',
    image: slideForest,
    overlay: 'bg-green-950/60',
  },
]

const currentSlide = ref(0)
const currentSlideData = computed<Slide>(() => slides[currentSlide.value] ?? slides[0]!)
let slideTimer: ReturnType<typeof setInterval>

function goToSlide(index: number) {
  currentSlide.value = index
  clearInterval(slideTimer)
  startSlideshow()
}

function startSlideshow() {
  slideTimer = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % slides.length
  }, 4000)
}

// ===== DATA =====
interface Feature {
  icon: string
  title: string
  description: string
  bgColor: string
}

interface Destination {
  name: string
  location: string
  tag: string
  price: string
  emoji: string
  gradient: string
}

const features: Feature[] = [
  {
    icon: '🗺️',
    title: 'เส้นทางคัดสรรพิเศษ',
    description:
      'ทีมผู้เชี่ยวชาญของเราสำรวจและคัดสรรเส้นทางที่ดีที่สุดในทุกภูมิภาค เพื่อประสบการณ์ที่ไม่เหมือนใคร',
    bgColor: 'bg-emerald-100',
  },
  {
    icon: '🛡️',
    title: 'ปลอดภัย 100%',
    description: 'ทุกทริปมีไกด์มืออาชีพและอุปกรณ์ความปลอดภัยครบครัน พร้อมประกันภัยการเดินทาง',
    bgColor: 'bg-teal-100',
  },
  {
    icon: '🌱',
    title: 'ท่องเที่ยวอย่างยั่งยืน',
    description: 'เราใส่ใจสิ่งแวดล้อม ทุกทริปได้รับการออกแบบให้กระทบธรรมชาติน้อยที่สุด',
    bgColor: 'bg-green-100',
  },
  {
    icon: '📸',
    title: 'จุดถ่ายภาพสวยงาม',
    description:
      'ค้นพบมุมถ่ายภาพที่สวยงามตามธรรมชาติ เหมาะสำหรับทั้งมือสมัครเล่นและช่างภาพมืออาชีพ',
    bgColor: 'bg-lime-100',
  },
  {
    icon: '🏕️',
    title: 'แคมป์ปิ้งสุดพิเศษ',
    description: 'นอนใต้ดาวท่ามกลางป่าและธรรมชาติ พร้อมอุปกรณ์แคมป์ปิ้งครบชุดสำหรับทุกคน',
    bgColor: 'bg-amber-100',
  },
  {
    icon: '🤝',
    title: 'กลุ่มเล็ก เป็นกันเอง',
    description: 'จำกัดกลุ่มละไม่เกิน 12 คน เพื่อให้ทุกคนได้รับความใส่ใจและประสบการณ์ที่ดีที่สุด',
    bgColor: 'bg-emerald-100',
  },
]

const destinations: Destination[] = [
  {
    name: 'ดอยอินทนนท์',
    location: 'เชียงใหม่, ไทย',
    tag: 'ยอดนิยม',
    price: 'เริ่มต้น ฿2,900',
    emoji: '⛰️🌫️🌲',
    gradient: 'linear-gradient(135deg, #064e3b, #065f46)',
  },
  {
    name: 'เขาใหญ่',
    location: 'นครราชสีมา, ไทย',
    tag: 'Wildlife',
    price: 'เริ่มต้น ฿3,500',
    emoji: '🌳🦜🐘',
    gradient: 'linear-gradient(135deg, #14532d, #166534)',
  },
  {
    name: 'อ่าวมาหยา',
    location: 'กระบี่, ไทย',
    tag: 'ทะเล',
    price: 'เริ่มต้น ฿4,200',
    emoji: '🏝️🌊🐠',
    gradient: 'linear-gradient(135deg, #0f766e, #0d9488)',
  },
]

// ===== SCROLL ANIMATION =====
const featureRefs = ref<(Element | null)[]>([])
const featureVisible = ref<boolean[]>(features.map(() => false))

const destRefs = ref<(Element | null)[]>([])
const destVisible = ref<boolean[]>(destinations.map(() => false))

function setRef(
  refArray: (Element | null)[],
  el: Element | ComponentPublicInstance | null,
  index: number,
) {
  refArray[index] = el as Element | null
}

let observers: IntersectionObserver[] = []

function setupObservers() {
  const makeObserver = (refs: (Element | null)[], visible: typeof featureVisible) => {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          const index = refs.indexOf(entry.target)
          if (entry.isIntersecting && index !== -1) {
            visible.value[index] = true
          }
        })
      },
      { threshold: 0.15 },
    )
    refs.forEach((el) => {
      if (el) observer.observe(el)
    })
    return observer
  }

  observers.push(makeObserver(featureRefs.value, featureVisible))
  observers.push(makeObserver(destRefs.value, destVisible))
}

onMounted(() => {
  startSlideshow()
  setTimeout(setupObservers, 100)
})

onUnmounted(() => {
  clearInterval(slideTimer)
  observers.forEach((o) => o.disconnect())
})
</script>

<style scoped>
/* Slideshow background */
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: opacity 1.2s ease;
}
.slide-fade-enter-from,
.slide-fade-leave-to {
  opacity: 0;
}

/* Title slide */
.title-slide-enter-active {
  transition: all 0.6s ease;
}
.title-slide-leave-active {
  transition: all 0.3s ease;
}
.title-slide-enter-from {
  opacity: 0;
  transform: translateY(24px);
}
.title-slide-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* Emoji pop */
.emoji-pop-enter-active {
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.emoji-pop-leave-active {
  transition: all 0.2s ease;
}
.emoji-pop-enter-from {
  opacity: 0;
  transform: scale(0.4) rotate(-20deg);
}
.emoji-pop-leave-to {
  opacity: 0;
  transform: scale(1.3);
}
</style>
