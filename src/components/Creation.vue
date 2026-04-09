
<script setup></script>

<template>
  <section class="container max-w-6xl mx-auto my-32 px-6 text-gray-900 md:px-0">
    
    <div class="flex justify-center mb-20 md:justify-between">
      <h2 class="text-4xl text-center uppercase md:text-left md:text-5xl">
        Our creations
      </h2>
      
      <button class="hidden md:block px-10 py-2 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white">
        See All
      </button>
    </div>

    <div class="grid grid-cols-1 gap-6 md:grid-cols-4 md:gap-8 text-2xl text-white uppercase">
      
      <div class="group relative overflow-hidden cursor-pointer">
        <img src="../assets/mobile/image-deep-earth.jpg" alt="Deep Earth Mobile" class="w-full md:hidden" />
        <img src="../assets/desktop/image-deep-earth.jpg" alt="Deep Earth Desktop" class="hidden w-full transition duration-200 md:block group-hover:scale-110" />
        
        <div class="absolute top-0 bottom-0 right-0 left-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-50 group-hover:to-white group-hover:opacity-70"></div>
        
        <h5 class="absolute px-6 bottom-4 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black md:px-10 md:bottom-8">
          Deep<br />earth
        </h5>
      </div>

      <div class="group relative overflow-hidden cursor-pointer">
        <img src="../assets/mobile/image-night-arcade.jpg" alt="Night Arcade Mobile" class="w-full md:hidden" />
        <img src="../assets/desktop/image-night-arcade.jpg" alt="Night Arcade Desktop" class="hidden w-full transition duration-200 md:block group-hover:scale-110" />
        <div class="absolute top-0 bottom-0 right-0 left-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-50 group-hover:to-white group-hover:opacity-70"></div>
        <h5 class="absolute px-6 bottom-4 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black md:px-10 md:bottom-8">
          Night<br />arcade
        </h5>
      </div>

      <div class="group relative overflow-hidden cursor-pointer">
        <img src="../assets/mobile/image-soccer-team.jpg" alt="Soccer Team VR Mobile" class="w-full md:hidden" />
        <img src="../assets/desktop/image-soccer-team.jpg" alt="Soccer Team VR Desktop" class="hidden w-full transition duration-200 md:block group-hover:scale-110" />
        <div class="absolute top-0 bottom-0 right-0 left-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-50 group-hover:to-white group-hover:opacity-70"></div>
        <h5 class="absolute px-6 bottom-4 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black md:px-10 md:bottom-8">
          Soccer<br />team VR
        </h5>
      </div>

      <div class="group relative overflow-hidden  cursor-pointer">
        <img src="../assets/mobile/image-grid.jpg" alt="The Grid Mobile" class="w-full md:hidden" />
        <img src="../assets/desktop/image-grid.jpg" alt="The Grid Desktop" class="hidden w-full transition duration-200 md:block group-hover:scale-110" />
        <div class="absolute top-0 bottom-0 right-0 left-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-50 group-hover:to-white group-hover:opacity-70"></div>
        <h5 class="absolute px-6 bottom-4 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black md:px-10 md:bottom-8">
          The<br />grid
        </h5>
      </div>

      <div class="group relative overflow-hidden  cursor-pointer">
        <img src="../assets/mobile/image-from-above.jpg" alt="From Up Above VR Mobile" class="w-full md:hidden" />
        <img src="../assets/desktop/image-from-above.jpg" alt="From Up Above VR Mobile" class="hidden w-full transition duration-200 md:block group-hover:scale-110" />
        <div class="absolute top-0 bottom-0 right-0 left-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-50 group-hover:to-white group-hover:opacity-70"></div>
        <h5 class="absolute px-6 bottom-4 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black md:px-10 md:bottom-8">
          FROM UP<br />ABOVE VR
        </h5>
      </div>

      <div class="group relative overflow-hidden  cursor-pointer">
        <img src="../assets/mobile/image-pocket-borealis.jpg" alt="Pocket Borealis" class="w-full md:hidden" />
        <img src="../assets/desktop/image-pocket-borealis.jpg" alt="Pocket Borealis" class="hidden w-full transition duration-200 md:block group-hover:scale-110" />
        <div class="absolute top-0 bottom-0 right-0 left-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-50 group-hover:to-white group-hover:opacity-70"></div>
        <h5 class="absolute px-6 bottom-4 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black md:px-10 md:bottom-8">
          Pocket<br />Borealis
        </h5>
      </div>

      <div class="group relative overflow-hidden cursor-pointer">
        <img src="../assets/mobile/image-curiosity.jpg" alt="The Curiosity" class="w-full md:hidden" />
        <img src="../assets/desktop/image-curiosity.jpg" alt="The Curiosity" class="hidden w-full transition duration-200 md:block group-hover:scale-110" />
        <div class="absolute top-0 bottom-0 right-0 left-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-50 group-hover:to-white group-hover:opacity-70"></div>
        <h5 class="absolute px-6 bottom-4 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black md:px-10 md:bottom-8">
          The<br />Curiosity
        </h5>
      </div>

      <div class="group relative overflow-hidden cursor-pointer">
        <img src="../assets/mobile/image-fisheye.jpg" alt="Make It Fisheye" class="w-full md:hidden" />
        <img src="../assets/desktop/image-fisheye.jpg" alt="Make It Fisheye" class="hidden w-full transition duration-200 md:block group-hover:scale-110" />
        <div class="absolute top-0 bottom-0 right-0 left-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-50 group-hover:to-white group-hover:opacity-70"></div>
        <h5 class="absolute px-6 bottom-4 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black md:px-10 md:bottom-8">
          Make It<br />Fisheye
        </h5>
      </div>
      

    </div>

    <div class="flex justify-center mt-10 md:hidden">
      <button class="w-full px-10 py-2 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white">
        See All
      </button>
    </div>

  </section>
</template>
<style></style>