<template>
  <div class="min-h-screen bg-gray-50">
    <Navbar />
    <HeroSection />
    <AboutSection />
    <Courses />
    <Facilities />
    <AdmissionForm />
    <ContactSection />
    <Footer />
  </div>
</template>

<script setup>
import Navbar from '../components/Navbar.vue';
import HeroSection from '../components/HeroSection.vue';
import AboutSection from '../components/AboutSection.vue';
import Courses from '../components/Courses.vue';
import Facilities from '../components/Facilities.vue';
import AdmissionForm from '../components/AdmissionForm.vue';
import ContactSection from '../components/ContactSection.vue';
import Footer from '../components/Footer.vue';
</script>