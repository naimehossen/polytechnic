<template>
  <section id="about" class="py-16 bg-gray-50">
    <div class="container mx-auto px-4">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">About Our Institute</h2>
        <div class="w-20 h-1 bg-primary-600 mx-auto"></div>
      </div>
      
      <div class="flex flex-col lg:flex-row items-center">
        <div class="lg:w-1/2 mb-10 lg:mb-0">
          <div class="relative">
            <img src="https://images.unsplash.com/photo-1562774053-701939374585?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" 
                 alt="Campus" class="rounded-xl shadow-lg w-full">
            <div class="absolute -bottom-5 -right-5 bg-primary-600 text-white p-6 rounded-xl shadow-lg">
              <div class="text-2xl font-bold">Since 1995</div>
              <div class="text-sm">Serving Technical Education</div>
            </div>
          </div>
        </div>
        
        <div class="lg:w-1/2 lg:pl-12">
          <h3 class="text-2xl font-bold text-gray-800 mb-6">Leading Polytechnic Institute Since 1995</h3>
          <p class="text-gray-600 mb-6">Delta Polytechnic Institute is a leading non-governmental technical education institution offering industry-relevant diploma courses in various engineering and technology fields. We are committed to providing quality education with modern facilities and experienced faculty.</p>
          
          <div class="space-y-4">
            <div class="flex items-start" v-for="feature in features" :key="feature.id">
              <div class="bg-primary-100 p-2 rounded-lg mr-4">
                <i :class="feature.icon" class="text-primary-600"></i>
              </div>
              <div>
                <h4 class="font-bold text-gray-800">{{ feature.title }}</h4>
                <p class="text-gray-600">{{ feature.description }}</p>
              </div>
            </div>
          </div>
          
          <div class="mt-8">
            <button @click="scrollToContact" class="bg-primary-600 text-white px-6 py-3 rounded-lg font-medium hover:bg-primary-700 transition">
              Contact Us <i class="ml-2 fas fa-arrow-right"></i>
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const features = ref([
  { id: 1, icon: 'fas fa-check-circle', title: 'BTEB Approved Courses', description: 'All our diploma courses are approved by Bangladesh Technical Education Board.' },
  { id: 2, icon: 'fas fa-industry', title: 'Industry Collaboration', description: 'Strong ties with industries for practical training and job placement.' },
  { id: 3, icon: 'fas fa-flask', title: 'Modern Laboratories', description: 'Well-equipped labs for practical learning in all technical subjects.' },
  { id: 4, icon: 'fas fa-user-graduate', title: 'Experienced Faculty', description: 'Highly qualified and experienced teachers and instructors.' }
]);

const scrollToContact = () => {
  const element = document.getElementById('contact');
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
};
</script>