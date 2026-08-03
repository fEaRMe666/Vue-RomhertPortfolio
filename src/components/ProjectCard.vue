<script setup>
defineProps({
  project: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <article class="work-item">
    <img :src="project.image" class="work-image" :alt="`${project.title} project preview`" />
    <h2 class="work-title text-paleyellow">{{ project.title }}</h2>
    <p class="work-description">{{ project.description }}</p>
  </article>
</template>
