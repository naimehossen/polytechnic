<template>
  <footer class="bg-gray-800 text-white py-12">
    <div class="container mx-auto px-4">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
        <div>
          <div class="flex items-center mb-6">
            <div class="bg-primary-600 p-2 rounded-lg mr-3">
              <i class="fas fa-graduation-cap text-2xl"></i>
            </div>
            <div>
              <h2 class="text-xl font-bold">Delta Polytechnic</h2>
              <p class="text-sm text-gray-300">Excellence in Technical Education</p>
            </div>
          </div>
          <p class="text-gray-300 mb-6">A leading non-governmental polytechnic institute providing quality technical education since 1995.</p>
          <div class="flex space-x-4">
            <a href="#" class="bg-gray-700 p-2 rounded-lg hover:bg-primary-600 transition">
              <i class="fab fa-facebook-f"></i>
            </a>
            <a href="#" class="bg-gray-700 p-2 rounded-lg hover:bg-primary-600 transition">
              <i class="fab fa-youtube"></i>
            </a>
            <a href="#" class="bg-gray-700 p-2 rounded-lg hover:bg-primary-600 transition">
              <i class="fab fa-linkedin-in"></i>
            </a>
            <a href="#" class="bg-gray-700 p-2 rounded-lg hover:bg-primary-600 transition">
              <i class="fab fa-twitter"></i>
            </a>
          </div>
        </div>
        
        <div>
          <h3 class="text-lg font-bold mb-6">Quick Links</h3>
          <ul class="space-y-3">
            <li><a @click="scrollToSection('home')" class="text-gray-300 hover:text-white cursor-pointer">Home</a></li>
            <li><a @click="scrollToSection('about')" class="text-gray-300 hover:text-white cursor-pointer">About Us</a></li>
            <li><a @click="scrollToSection('courses')" class="text-gray-300 hover:text-white cursor-pointer">Courses</a></li>
            <li><a @click="scrollToSection('facilities')" class="text-gray-300 hover:text-white cursor-pointer">Facilities</a></li>
            <li><a @click="scrollToSection('admission')" class="text-gray-300 hover:text-white cursor-pointer">Admission</a></li>
          </ul>
        </div>
        
        <div>
          <h3 class="text-lg font-bold mb-6">Our Courses</h3>
          <ul class="space-y-3">
            <li v-for="course in courses" :key="course.id" class="text-gray-300 hover:text-white">
              <a @click="scrollToSection('courses')" class="cursor-pointer">{{ course.name }}</a>
            </li>
          </ul>
        </div>
        
        <div>
          <h3 class="text-lg font-bold mb-6">Newsletter</h3>
          <p class="text-gray-300 mb-4">Subscribe to get updates on admission, events, and news.</p>
          <div class="flex mb-4">
            <input type="email" v-model="newsletterEmail" placeholder="Your email" 
                   class="flex-grow px-4 py-3 rounded-l-lg text-gray-800 focus:outline-none">
            <button @click="subscribeNewsletter" 
                    class="bg-primary-600 px-4 py-3 rounded-r-lg font-medium hover:bg-primary-700 transition">
              <i class="fas fa-paper-plane"></i>
            </button>
          </div>
          <p v-if="newsletterSubscribed" class="text-green-400 text-sm">
            <i class="fas fa-check-circle mr-1"></i> Subscribed successfully!
          </p>
          <p v-if="newsletterError" class="text-red-400 text-sm">
            <i class="fas fa-exclamation-circle mr-1"></i> {{ newsletterError }}
          </p>
        </div>
      </div>
      
      <div class="border-t border-gray-700 mt-10 pt-6">
        <div class="flex flex-col md:flex-row justify-between items-center">
          <p class="text-gray-400">&copy; 2023 Delta Polytechnic Institute. All rights reserved.</p>
          
          <div class="flex space-x-6 mt-4 md:mt-0">
            <a href="#" class="text-gray-400 hover:text-white text-sm">Privacy Policy</a>
            <a href="#" class="text-gray-400 hover:text-white text-sm">Terms of Service</a>
            <a href="#" class="text-gray-400 hover:text-white text-sm">Sitemap</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref } from 'vue';

const courses = ref([
  { id: 1, name: 'Diploma in Civil Engineering' },
  { id: 2, name: 'Diploma in Electrical Engineering' },
  { id: 3, name: 'Diploma in Computer Engineering' },
  { id: 4, name: 'Diploma in Mechanical Engineering' },
  { id: 5, name: 'Diploma in Architecture' }
]);

const newsletterEmail = ref('');
const newsletterSubscribed = ref(false);
const newsletterError = ref('');

const scrollToSection = (sectionId) => {
  const element = document.getElementById(sectionId);
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
};

const subscribeNewsletter = () => {
  if (!newsletterEmail.value || !newsletterEmail.value.includes('@')) {
    newsletterError.value = 'Please enter a valid email address';
    return;
  }
  
  newsletterError.value = '';
  console.log('Newsletter subscription:', newsletterEmail.value);
  newsletterSubscribed.value = true;
  
  // Reset after 5 seconds
  setTimeout(() => {
    newsletterSubscribed.value = false;
    newsletterEmail.value = '';
  }, 5000);
};
</script>