<script setup>
import { ref } from 'vue' 

defineProps({
  menuItems: {
    type: Array,
    required: true
  }
})

const isMobileMenuOpen = ref(false)
</script>

<template>
  <section class="bg-[url('assets/mobile/image-hero.jpg')] bg-no-repeat bg-cover md:bg-[url('assets/desktop/image-hero.jpg')] relative">
    <div class="container max-w-6xl mx-auto px-6 py-12">
      <nav class="flex items-center justify-between font-bold text-white relative z-50">
        <img src="../assets/logo.svg" alt="LoopStudio" />
        
        <div class="hidden h-10 font-sans md:flex md:space-x-8">
          <div v-for="item in menuItems" :key="item.name" class="group">
            <a :href="item.link">{{ item.name }}</a>
            <div class="mx-2 mt-2 border-b-2 border-transparent group-hover:border-blue-50"></div>
          </div>
        </div>

        <button 
          @click="isMobileMenuOpen = !isMobileMenuOpen" 
          class="block md:hidden focus:outline-none"
        >
          <img v-if="!isMobileMenuOpen" src="../assets/icon-hamburger.svg" alt="Open Menu" />
          <img v-else src="../assets/icon-close.svg" alt="Close Menu" />
        </button>
      </nav>

      <div 
        v-if="isMobileMenuOpen" 
        class="absolute top-0 left-0 w-full h-screen bg-black flex flex-col items-start pt-40 px-6 z-40 md:hidden"
      >
        <div v-for="item in menuItems" :key="item.name" class="mb-6 font-sans text-3xl font-light text-white uppercase">
          <a :href="item.link" class="hover:text-gray-400">{{ item.name }}</a>
        </div>
      </div>

      <div class="max-w-lg mt-32 mb-32 p-6 md:p-10 border-2 border-white text-white font-sans text-4xl md:text-6xl uppercase font-thin relative z-10">
        Impressive<br>
        experiences<br>
        that deliver
      </div>
      
    </div>
  </section>
</template>