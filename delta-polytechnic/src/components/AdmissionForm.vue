<template>
  <section id="admission" class="py-16 bg-white">
    <div class="container mx-auto px-4">
      <div class="flex flex-col lg:flex-row">
        <div class="lg:w-1/2 mb-10 lg:mb-0">
          <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-6">Admission Process</h2>
          <p class="text-gray-600 mb-8">Admissions are open for the 2023-2024 academic year. Apply now to secure your seat in our diploma programs.</p>
          
          <div class="space-y-6">
            <div v-for="step in admissionSteps" :key="step.id" class="flex">
              <div class="flex-shrink-0">
                <div class="bg-primary-600 text-white rounded-full w-10 h-10 flex items-center justify-center font-bold mr-4">
                  {{ step.id }}
                </div>
              </div>
              <div>
                <h4 class="font-bold text-gray-800 mb-1">{{ step.title }}</h4>
                <p class="text-gray-600">{{ step.description }}</p>
              </div>
            </div>
          </div>
          
          <div class="mt-10">
            <h3 class="text-xl font-bold text-gray-800 mb-4">Important Dates</h3>
            <div class="bg-primary-50 p-5 rounded-lg">
              <div class="flex justify-between items-center mb-3">
                <span class="font-medium">Application Deadline:</span>
                <span class="font-bold text-primary-700">30 November 2023</span>
              </div>
              <div class="flex justify-between items-center mb-3">
                <span class="font-medium">Admission Test:</span>
                <span class="font-bold text-primary-700">10 December 2023</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="font-medium">Class Start:</span>
                <span class="font-bold text-primary-700">15 January 2024</span>
              </div>
            </div>
          </div>
          
          <div class="mt-10 bg-gray-50 p-6 rounded-lg">
            <h3 class="text-xl font-bold text-gray-800 mb-4">Required Documents</h3>
            <ul class="space-y-2">
              <li class="flex items-center text-gray-600">
                <i class="fas fa-check text-green-500 mr-2"></i>
                SSC/equivalent mark sheet & certificate
              </li>
              <li class="flex items-center text-gray-600">
                <i class="fas fa-check text-green-500 mr-2"></i>
                Recent passport size photographs (4 copies)
              </li>
              <li class="flex items-center text-gray-600">
                <i class="fas fa-check text-green-500 mr-2"></i>
                Birth certificate/NID copy
              </li>
              <li class="flex items-center text-gray-600">
                <i class="fas fa-check text-green-500 mr-2"></i>
                Transfer certificate (if applicable)
              </li>
            </ul>
          </div>
        </div>
        
        <div class="lg:w-1/2 lg:pl-12">
          <div class="bg-gray-50 p-8 rounded-xl shadow-lg">
            <h3 class="text-2xl font-bold text-gray-800 mb-6">Apply Now</h3>
            
            <form @submit.prevent="submitApplication" class="space-y-6">
              <div>
                <label class="block text-gray-700 mb-2">Full Name <span class="text-red-500">*</span></label>
                <input type="text" v-model="application.name" required 
                       class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent">
              </div>
              
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <label class="block text-gray-700 mb-2">Email Address <span class="text-red-500">*</span></label>
                  <input type="email" v-model="application.email" required 
                         class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent">
                </div>
                
                <div>
                  <label class="block text-gray-700 mb-2">Phone Number <span class="text-red-500">*</span></label>
                  <input type="tel" v-model="application.phone" required 
                         class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent">
                </div>
              </div>
              
              <div>
                <label class="block text-gray-700 mb-2">Select Course <span class="text-red-500">*</span></label>
                <select v-model="application.course" required 
                        class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent">
                  <option value="" disabled>Choose a course</option>
                  <option v-for="course in courses" :value="course.name">{{ course.name }}</option>
                </select>
              </div>
              
              <div>
                <label class="block text-gray-700 mb-2">Educational Background <span class="text-red-500">*</span></label>
                <textarea v-model="application.background" rows="3" required 
                          class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent"
                          placeholder="Mention your SSC/equivalent exam details, school name, GPA, etc."></textarea>
              </div>
              
              <div>
                <label class="block text-gray-700 mb-2">Address</label>
                <input type="text" v-model="application.address" 
                       class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent">
              </div>
              
              <div class="flex items-center">
                <input type="checkbox" v-model="application.agreeTerms" required 
                       class="h-4 w-4 text-primary-600 focus:ring-primary-500 border-gray-300 rounded">
                <label class="ml-2 block text-sm text-gray-700">
                  I agree to the <a href="#" class="text-primary-600 hover:underline">terms and conditions</a>
                </label>
              </div>
              
              <button type="submit" 
                      class="w-full bg-primary-600 text-white py-3 rounded-lg font-bold hover:bg-primary-700 transition disabled:opacity-50 disabled:cursor-not-allowed"
                      :disabled="isSubmitting">
                {{ isSubmitting ? 'Submitting...' : 'Submit Application' }}
              </button>
              
              <p v-if="applicationSubmitted" class="text-green-600 text-center font-medium mt-4">
                <i class="fas fa-check-circle mr-2"></i> Your application has been submitted successfully!
              </p>
              
              <p v-if="submitError" class="text-red-600 text-center font-medium mt-4">
                <i class="fas fa-exclamation-circle mr-2"></i> {{ submitError }}
              </p>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const isSubmitting = ref(false);
const applicationSubmitted = ref(false);
const submitError = ref('');

const courses = ref([
  'Diploma in Civil Engineering',
  'Diploma in Electrical Engineering',
  'Diploma in Computer Engineering',
  'Diploma in Mechanical Engineering',
  'Diploma in Architecture',
  'Diploma in Electronics'
]);

const admissionSteps = ref([
  { id: 1, title: 'Application Submission', description: 'Fill out the online application form or collect from campus.' },
  { id: 2, title: 'Document Verification', description: 'Submit required documents for verification process.' },
  { id: 3, title: 'Admission Test', description: 'Appear for the entrance examination (if applicable).' },
  { id: 4, title: 'Admission & Fee Payment', description: 'Complete admission formalities and pay required fees.' }
]);

const application = ref({
  name: '',
  email: '',
  phone: '',
  course: '',
  background: '',
  address: '',
  agreeTerms: false
});

const submitApplication = async () => {
  if (!application.value.agreeTerms) {
    submitError.value = 'Please agree to the terms and conditions';
    return;
  }
  
  isSubmitting.value = true;
  submitError.value = '';
  
  // Simulate API call
  setTimeout(() => {
    console.log('Application submitted:', application.value);
    applicationSubmitted.value = true;
    isSubmitting.value = false;
    
    // Reset form after 5 seconds
    setTimeout(() => {
      applicationSubmitted.value = false;
      application.value = {
        name: '',
        email: '',
        phone: '',
        course: '',
        background: '',
        address: '',
        agreeTerms: false
      };
    }, 5000);
  }, 1500);
};
</script>