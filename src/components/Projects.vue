<script setup>
import ProjectCard from './ProjectCard.vue'
import projects from '../data/projects.json'
</script>

<template>
  <section id="projects" class="portfolio-section works-section" aria-labelledby="works-title">
    <div class="works-main-container">
      <h1 id="works-title" class="text-paleyellow text-center">Works</h1>

      <div class="works-grid">
        <ProjectCard v-for="project in projects" :key="project.id" :project="project" />
      </div>
    </div>
  </section>
</template>
