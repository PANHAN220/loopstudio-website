<script setup>
import NavBar from '@/components/NavBar.vue'
import { ref } from 'vue';
import Feature from './components/Feature.vue';
import Creation from './components/Creation.vue';
import Footers from './components/Footers.vue';
const menuItems = ref([
    {name: "About", link: "#"},
    {name: "Careers", link: "#"},
    {name: "Events", link: "#"},
    {name: "Products", link: "#"},
    {name: "Supports", link: "#"}
])
</script>

<template>
  <NavBar :menuItems  />
  <Feature />
  <Creation />
  <Footers />
</template>


<style scoped></style>
