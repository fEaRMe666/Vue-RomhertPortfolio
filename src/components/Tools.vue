<script setup>
import { ref } from 'vue'
import { toolGroups } from '../data/toolGroups.js'

const activeGroup = ref(1)
</script>

<template>
  <section id="tools" class="portfolio-section tools-section" aria-labelledby="tools-title">
    <div class="tools-main-container">
      <h1 id="tools-title" class="text-paleyellow text-center">Tools</h1>

      <div class="tool-tabs" role="tablist" aria-label="Tool categories">
        <button
          v-for="(group, index) in toolGroups"
          :key="group.title"
          type="button"
          class="tool-tab"
          :class="{ active: activeGroup === index }"
          :aria-selected="activeGroup === index"
          role="tab"
          @click="activeGroup = index"
        >
          {{ group.title }}
        </button>
      </div>

      <div class="tool-category-container" role="tabpanel">
        <div class="tool-grid">
          <img
            v-for="tool in toolGroups[activeGroup].tools"
            :key="tool.name"
            :src="tool.image"
            :alt="tool.name"
            :title="tool.name"
            class="tool-icon"
          />
        </div>
      </div>
    </div>
  </section>
</template>
