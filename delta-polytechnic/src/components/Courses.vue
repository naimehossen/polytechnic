<template>
  <section id="courses" class="py-16 bg-white">
    <div class="container mx-auto px-4">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">Our Diploma Courses</h2>
        <p class="text-gray-600 max-w-2xl mx-auto">We offer a wide range of diploma courses designed to meet current industry demands and build successful technical careers.</p>
        <div class="w-20 h-1 bg-primary-600 mx-auto mt-4"></div>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div v-for="course in courses" :key="course.id" 
             class="bg-white rounded-xl shadow-lg overflow-hidden card-hover border border-gray-100">
          <div class="p-6">
            <div class="flex justify-between items-start mb-4">
              <div>
                <h3 class="text-xl font-bold text-gray-800">{{ course.name }}</h3>
                <p class="text-gray-600 text-sm mt-1">{{ course.duration }}</p>
              </div>
              <div :class="course.colorClass" class="p-3 rounded-lg">
                <i :class="course.icon" class="text-xl"></i>
              </div>
            </div>
            <p class="text-gray-600 mb-6">{{ course.description }}</p>
            
            <div class="space-y-3 mb-6">
              <div class="flex items-center text-sm text-gray-600">
                <i class="fas fa-user-graduate mr-2 text-primary-600"></i>
                <span>Seats: {{ course.seats }}</span>
              </div>
              <div class="flex items-center text-sm text-gray-600">
                <i class="fas fa-clock mr-2 text-primary-600"></i>
                <span>Total Credit: {{ course.credits }}</span>
              </div>
            </div>
            
            <div class="flex justify-between items-center">
              <span class="text-primary-700 font-bold">Apply Now</span>
              <button @click="viewCourseDetails(course.id)" 
                      class="text-primary-600 font-medium hover:text-primary-800 transition">
                Details <i class="fas fa-arrow-right ml-1"></i>
              </button>
            </div>
          </div>
        </div>
      </div>
      
      <div class="text-center mt-12">
        <button @click="scrollToAdmission" 
                class="bg-primary-600 text-white px-8 py-3 rounded-lg font-bold hover:bg-primary-700 transition">
          View All Courses & Admission Info
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const courses = ref([
  { 
    id: 1, 
    name: 'Diploma in Civil Engineering', 
    duration: '4 Years', 
    description: 'Learn construction technology, structural design, surveying, and project management.', 
    icon: 'fas fa-hard-hat', 
    seats: 120,
    credits: 164,
    colorClass: 'bg-blue-100 text-blue-700'
  },
  { 
    id: 2, 
    name: 'Diploma in Electrical Engineering', 
    duration: '4 Years', 
    description: 'Focus on electrical systems, power generation, transmission, and automation.', 
    icon: 'fas fa-bolt', 
    seats: 100,
    credits: 160,
    colorClass: 'bg-yellow-100 text-yellow-700'
  },
  { 
    id: 3, 
    name: 'Diploma in Computer Engineering', 
    duration: '4 Years', 
    description: 'Cover software development, networking, hardware, and programming.', 
    icon: 'fas fa-laptop-code', 
    seats: 150,
    credits: 166,
    colorClass: 'bg-purple-100 text-purple-700'
  },
  { 
    id: 4, 
    name: 'Diploma in Mechanical Engineering', 
    duration: '4 Years', 
    description: 'Study machine design, manufacturing, thermodynamics, and automotive technology.', 
    icon: 'fas fa-cogs', 
    seats: 110,
    credits: 162,
    colorClass: 'bg-red-100 text-red-700'
  },
  { 
    id: 5, 
    name: 'Diploma in Architecture', 
    duration: '4 Years', 
    description: 'Learn architectural design, building planning, and construction management.', 
    icon: 'fas fa-ruler-combined', 
    seats: 80,
    credits: 158,
    colorClass: 'bg-green-100 text-green-700'
  },
  { 
    id: 6, 
    name: 'Diploma in Electronics', 
    duration: '4 Years', 
    description: 'Focus on electronic circuits, communication systems, and embedded systems.', 
    icon: 'fas fa-microchip', 
    seats: 90,
    credits: 160,
    colorClass: 'bg-indigo-100 text-indigo-700'
  }
]);

const viewCourseDetails = (courseId) => {
  // In a real app, this would navigate to course details page
  alert(`Course details for ID: ${courseId} would be shown here.`);
};

const scrollToAdmission = () => {
  const element = document.getElementById('admission');
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
};
</script>