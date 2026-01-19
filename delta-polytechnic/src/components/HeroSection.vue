<template>
  <section id="home" class="hero-gradient text-white">
    <div class="container mx-auto px-4 py-16 md:py-24">
      <div class="flex flex-col md:flex-row items-center">
        <div class="md:w-1/2 mb-10 md:mb-0">
          <h2 class="text-4xl md:text-5xl font-bold mb-4">Shape Your Career with Technical Education</h2>
          <p class="text-lg mb-8 opacity-90">Delta Polytechnic Institute offers industry-relevant diploma courses with modern facilities and experienced faculty to build your successful career.</p>
          <div class="flex flex-wrap gap-4">
            <button @click="scrollToCourses" class="bg-white text-primary-700 px-6 py-3 rounded-lg font-bold hover:bg-gray-100 transition">
              Explore Courses <i class="ml-2 fas fa-arrow-right"></i>
            </button>
            <button class="border-2 border-white text-white px-6 py-3 rounded-lg font-bold hover:bg-white hover:text-primary-700 transition">
              <i class="fas fa-play-circle mr-2"></i> Virtual Tour
            </button>
          </div>
          
          <!-- Stats -->
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mt-12">
            <div class="text-center">
              <div class="text-3xl font-bold mb-1">{{ stats.students }}+</div>
              <div class="text-sm opacity-90">Current Students</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold mb-1">{{ stats.courses }}</div>
              <div class="text-sm opacity-90">Diploma Courses</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold mb-1">{{ stats.placements }}%</div>
              <div class="text-sm opacity-90">Placement Rate</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold mb-1">{{ stats.faculty }}+</div>
              <div class="text-sm opacity-90">Expert Faculty</div>
            </div>
          </div>
        </div>
        
        <div class="md:w-1/2">
          <div class="relative">
            <img src="https://images.unsplash.com/photo-1523050854058-8df90110c9f1?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" 
                 alt="Polytechnic Students" class="rounded-xl shadow-2xl w-full">
            <div class="absolute -bottom-6 -left-6 bg-white text-primary-800 p-6 rounded-xl shadow-lg hidden md:block">
              <div class="text-2xl font-bold">25+ Years</div>
              <div class="text-sm">Of Excellence in Technical Education</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const stats = ref({
  students: 2500,
  courses: 12,
  placements: 92,
  faculty: 85
});

const scrollToCourses = () => {
  const element = document.getElementById('courses');
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
};
</script>