<template>
  <section id="facilities" class="py-16 bg-gray-50">
    <div class="container mx-auto px-4">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">Our Facilities</h2>
        <p class="text-gray-600 max-w-2xl mx-auto">We provide state-of-the-art facilities to ensure the best learning environment for our students.</p>
        <div class="w-20 h-1 bg-primary-600 mx-auto mt-4"></div>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div v-for="facility in facilities" :key="facility.id" 
             class="bg-white p-6 rounded-xl shadow-md card-hover">
          <div :class="facility.colorClass" class="text-3xl mb-4 inline-block p-3 rounded-lg">
            <i :class="facility.icon"></i>
          </div>
          <h3 class="text-xl font-bold text-gray-800 mb-3">{{ facility.name }}</h3>
          <p class="text-gray-600">{{ facility.description }}</p>
        </div>
      </div>
      
      <!-- Additional Facilities -->
      <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-8">
        <div class="bg-white p-6 rounded-xl shadow-sm">
          <div class="flex items-center mb-4">
            <div class="bg-primary-100 p-3 rounded-lg mr-4">
              <i class="fas fa-wifi text-primary-600"></i>
            </div>
            <h3 class="text-lg font-bold text-gray-800">High-Speed Internet</h3>
          </div>
          <p class="text-gray-600">Campus-wide WiFi and computer labs with high-speed internet access.</p>
        </div>
        
        <div class="bg-white p-6 rounded-xl shadow-sm">
          <div class="flex items-center mb-4">
            <div class="bg-primary-100 p-3 rounded-lg mr-4">
              <i class="fas fa-bus text-primary-600"></i>
            </div>
            <h3 class="text-lg font-bold text-gray-800">Transportation</h3>
          </div>
          <p class="text-gray-600">College bus service for students from different parts of the city.</p>
        </div>
        
        <div class="bg-white p-6 rounded-xl shadow-sm">
          <div class="flex items-center mb-4">
            <div class="bg-primary-100 p-3 rounded-lg mr-4">
              <i class="fas fa-utensils text-primary-600"></i>
            </div>
            <h3 class="text-lg font-bold text-gray-800">Cafeteria</h3>
          </div>
          <p class="text-gray-600">Clean and hygienic cafeteria serving nutritious meals at affordable prices.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const facilities = ref([
  { 
    id: 1, 
    name: 'Modern Laboratories', 
    icon: 'fas fa-flask', 
    description: 'Well-equipped labs for practical learning in all technical subjects.',
    colorClass: 'text-blue-600'
  },
  { 
    id: 2, 
    name: 'Library & E-Resources', 
    icon: 'fas fa-book', 
    description: 'Extensive collection of books, journals, and online resources.',
    colorClass: 'text-green-600'
  },
  { 
    id: 3, 
    name: 'Hostel Facilities', 
    icon: 'fas fa-home', 
    description: 'Safe and comfortable accommodation for outstation students.',
    colorClass: 'text-purple-600'
  },
  { 
    id: 4, 
    name: 'Career Counseling', 
    icon: 'fas fa-user-graduate', 
    description: 'Guidance for career development and job placement.',
    colorClass: 'text-orange-600'
  }
]);
</script>