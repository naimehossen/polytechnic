<template>
  <section id="contact" class="py-16 bg-gray-50">
    <div class="container mx-auto px-4">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">Contact Us</h2>
        <p class="text-gray-600 max-w-2xl mx-auto">Get in touch with us for any queries regarding admission, courses, or campus facilities.</p>
        <div class="w-20 h-1 bg-primary-600 mx-auto mt-4"></div>
      </div>
      
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div class="bg-white p-8 rounded-xl shadow-lg">
          <div class="flex items-start mb-6">
            <div class="bg-primary-100 p-3 rounded-lg mr-4">
              <i class="fas fa-map-marker-alt text-primary-600 text-xl"></i>
            </div>
            <div>
              <h3 class="text-xl font-bold text-gray-800 mb-2">Our Location</h3>
              <p class="text-gray-600">123 Technical Street, Dhaka 1205, Bangladesh</p>
            </div>
          </div>
          
          <div class="flex items-start mb-6">
            <div class="bg-primary-100 p-3 rounded-lg mr-4">
              <i class="fas fa-phone-alt text-primary-600 text-xl"></i>
            </div>
            <div>
              <h3 class="text-xl font-bold text-gray-800 mb-2">Phone Numbers</h3>
              <p class="text-gray-600">+880 1234 567890</p>
              <p class="text-gray-600">+880 9876 543210</p>
            </div>
          </div>
          
          <div class="flex items-start mb-6">
            <div class="bg-primary-100 p-3 rounded-lg mr-4">
              <i class="fas fa-envelope text-primary-600 text-xl"></i>
            </div>
            <div>
              <h3 class="text-xl font-bold text-gray-800 mb-2">Email Address</h3>
              <p class="text-gray-600">info@deltapolytechnic.edu.bd</p>
              <p class="text-gray-600">admission@deltapolytechnic.edu.bd</p>
            </div>
          </div>
          
          <div class="flex items-start">
            <div class="bg-primary-100 p-3 rounded-lg mr-4">
              <i class="fas fa-clock text-primary-600 text-xl"></i>
            </div>
            <div>
              <h3 class="text-xl font-bold text-gray-800 mb-2">Office Hours</h3>
              <p class="text-gray-600">Saturday - Thursday: 9:00 AM - 5:00 PM</p>
              <p class="text-gray-600">Friday: 9:00 AM - 1:00 PM</p>
            </div>
          </div>
        </div>
        
        <div class="lg:col-span-2">
          <div class="bg-white p-8 rounded-xl shadow-lg h-full">
            <h3 class="text-2xl font-bold text-gray-800 mb-6">Send Us a Message</h3>
            
            <form @submit.prevent="sendMessage" class="space-y-6">
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <label class="block text-gray-700 mb-2">Your Name <span class="text-red-500">*</span></label>
                  <input type="text" v-model="contact.name" required 
                         class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent">
                </div>
                
                <div>
                  <label class="block text-gray-700 mb-2">Your Email <span class="text-red-500">*</span></label>
                  <input type="email" v-model="contact.email" required 
                         class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent">
                </div>
              </div>
              
              <div>
                <label class="block text-gray-700 mb-2">Subject <span class="text-red-500">*</span></label>
                <input type="text" v-model="contact.subject" required 
                       class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent">
              </div>
              
              <div>
                <label class="block text-gray-700 mb-2">Message <span class="text-red-500">*</span></label>
                <textarea v-model="contact.message" rows="5" required 
                          class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent"></textarea>
              </div>
              
              <button type="submit" 
                      class="bg-primary-600 text-white px-6 py-3 rounded-lg font-bold hover:bg-primary-700 transition disabled:opacity-50 disabled:cursor-not-allowed"
                      :disabled="isSending">
                {{ isSending ? 'Sending...' : 'Send Message' }} <i class="ml-2 fas fa-paper-plane"></i>
              </button>
              
              <p v-if="messageSent" class="text-green-600 font-medium mt-4">
                <i class="fas fa-check-circle mr-2"></i> Your message has been sent successfully!
              </p>
              
              <p v-if="messageError" class="text-red-600 font-medium mt-4">
                <i class="fas fa-exclamation-circle mr-2"></i> {{ messageError }}
              </p>
            </form>
          </div>
        </div>
      </div>
      
      <!-- Map Section -->
      <div class="mt-12 bg-white p-6 rounded-xl shadow-lg">
        <h3 class="text-2xl font-bold text-gray-800 mb-6 text-center">Find Us on Map</h3>
        <div class="h-64 bg-gray-200 rounded-lg flex items-center justify-center">
          <div class="text-center">
            <i class="fas fa-map-marked-alt text-4xl text-primary-600 mb-4"></i>
            <p class="text-gray-600">Map integration would be here in a real application</p>
            <p class="text-sm text-gray-500 mt-2">123 Technical Street, Dhaka 1205, Bangladesh</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const isSending = ref(false);
const messageSent = ref(false);
const messageError = ref('');

const contact = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
});

const sendMessage = async () => {
  isSending.value = true;
  messageError.value = '';
  
  // Simulate API call
  setTimeout(() => {
    console.log('Message sent:', contact.value);
    messageSent.value = true;
    isSending.value = false;
    
    // Reset form after 5 seconds
    setTimeout(() => {
      messageSent.value = false;
      contact.value = {
        name: '',
        email: '',
        subject: '',
        message: ''
      };
    }, 5000);
  }, 1500);
};
</script>