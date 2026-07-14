<template>
  <Navbar :lang="lang" @toggle-language="toggleLanguage" />

  <main>
    <Hero :lang="lang" />
    <About :lang="lang" />
    <Skills :lang="lang" />
    <Projects :lang="lang" />
    <Contact :lang="lang" />
    <FinalMission :lang="lang" />
   

    

  </main>
  
</template>

<script setup>
import { onMounted, ref, watch } from 'vue'
import Navbar from './components/Navbar.vue'

import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Skills from './components/Skills.vue'
import Projects from './components/Projects.vue'
import Contact from './components/Contact.vue'
import FinalMission from './components/FinalMission.vue'


const savedLanguage = localStorage.getItem('portfolio-language')
const lang = ref(savedLanguage === 'en' ? 'en' : 'uk')

const setDocumentLanguage = value => {
  document.documentElement.lang = value === 'uk' ? 'uk' : 'en'
}

const toggleLanguage = () => {
  lang.value = lang.value === 'uk' ? 'en' : 'uk'
}

watch(lang, value => {
  localStorage.setItem('portfolio-language', value)
  setDocumentLanguage(value)
})

onMounted(() => {
  setDocumentLanguage(lang.value)
})
</script>
