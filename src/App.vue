<template>
  <div id="app" class="min-h-screen">
    <Navbar />

    <main>
      <LandingSection />
      <HomeSection />
      <FeatureSection />
      <GallerySection />
      <PricingSection />
      <ContactSection />
    </main>

    <Footer />
  </div>
</template>

<script setup>
import Navbar from "./components/layout/Navbar.vue";
import Footer from "./components/layout/Footer.vue";
import LandingSection from "./components/sections/LandingSection.vue";
import HomeSection from "./components/sections/HomeSection.vue";
import FeatureSection from "./components/sections/FeatureSection.vue";
import GallerySection from "./components/sections/GallerySection.vue";
import PricingSection from "./components/sections/PricingSection.vue";
import ContactSection from "./components/sections/ContactSection.vue";
</script>

<style>
/* Global smooth scroll is handled in style.css */
</style>
