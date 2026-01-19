<template>
  <nav class="bg-white shadow-md sticky top-0 z-50">
    <div class="container mx-auto px-4 py-3 flex justify-between items-center">
      <!-- Logo -->
      <div class="flex items-center">
        <div class="bg-primary-600 text-white p-2 rounded-lg mr-3">
          <i class="fas fa-graduation-cap text-2xl"></i>
        </div>
        <div>
          <h1 class="text-xl font-bold text-primary-800">Delta Polytechnic</h1>
          <p class="text-xs text-gray-600">An ISO Certified Institute</p>
        </div>
      </div>
      
      <!-- Desktop Menu -->
      <div class="hidden md:flex space-x-8">
        <a href="#home" class="text-primary-700 font-medium hover:text-primary-900">Home</a>
        <a href="#about" class="text-gray-700 hover:text-primary-700">About</a>
        <a href="#courses" class="text-gray-700 hover:text-primary-700">Courses</a>
        <a href="#facilities" class="text-gray-700 hover:text-primary-700">Facilities</a>
        <a href="#admission" class="text-gray-700 hover:text-primary-700">Admission</a>
        <a href="#contact" class="text-gray-700 hover:text-primary-700">Contact</a>
      </div>
      
      <!-- CTA & Mobile Menu Button -->
      <div class="flex items-center space-x-4">
        <button @click="scrollToAdmission" class="bg-primary-600 text-white px-5 py-2 rounded-lg font-medium hover:bg-primary-700 transition">
          Apply Now
        </button>
        <button @click="toggleMobileMenu" class="md:hidden text-gray-700">
          <i class="fas fa-bars text-xl"></i>
        </button>
      </div>
    </div>
    
    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="md:hidden bg-white border-t px-4 py-3">
      <a @click="scrollToSection('home')" class="block py-2 text-gray-700 hover:text-primary-700">Home</a>
      <a @click="scrollToSection('about')" class="block py-2 text-gray-700 hover:text-primary-700">About</a>
      <a @click="scrollToSection('courses')" class="block py-2 text-gray-700 hover:text-primary-700">Courses</a>
      <a @click="scrollToSection('facilities')" class="block py-2 text-gray-700 hover:text-primary-700">Facilities</a>
      <a @click="scrollToSection('admission')" class="block py-2 text-gray-700 hover:text-primary-700">Admission</a>
      <a @click="scrollToSection('contact')" class="block py-2 text-gray-700 hover:text-primary-700">Contact</a>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue';

const mobileMenuOpen = ref(false);

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value;
};

const scrollToSection = (sectionId) => {
  const element = document.getElementById(sectionId);
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
    mobileMenuOpen.value = false;
  }
};

const scrollToAdmission = () => {
  const element = document.getElementById('admission');
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
};
</script>