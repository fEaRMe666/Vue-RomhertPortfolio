<script setup>
import { ref } from 'vue'
import Navbar from './components/Navbar.vue'
import About from './components/About.vue'
import Projects from './components/Projects.vue'
import Tools from './components/Tools.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'

const activeSection = ref('home')

function showSection(section) {
  activeSection.value = section
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <div class="portfolio-shell">
    <Navbar :active-section="activeSection" @change-section="showSection" />

    <main class="portfolio-main">
      <About v-show="activeSection === 'home'" />
      <Projects v-show="activeSection === 'works'" />
      <Tools v-show="activeSection === 'tools'" />
      <Contact v-show="activeSection === 'contact'" />
    </main>

    <Footer @go-home="showSection('home')" />
  </div>
</template>
