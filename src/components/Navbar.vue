<script setup>
defineProps({
  activeSection: {
    type: String,
    required: true,
  },
})

defineEmits(['change-section'])

const navItems = [
  { label: 'Home', section: 'home' },
  { label: 'Works', section: 'works' },
  { label: 'Tools', section: 'tools' },
  { label: 'Hire!', section: 'contact' },
]
</script>

<template>
  <nav id="nav" class="navbar navbar-expand portfolio-navbar" aria-label="Main navigation">
    <div class="container-fluid px-3">
      <button
        type="button"
        class="navbar-brand logo-button d-none d-sm-block"
        aria-label="Show home section"
        @click="$emit('change-section', 'home')"
      >
        <img
          src="/images/brand/portfolio-icon.jpg"
          width="60"
          height="60"
          class="rounded-circle"
          alt="Romhert Alteza portfolio logo"
        />
      </button>

      <ul class="navbar-nav ms-auto gap-md-5">
        <li v-for="item in navItems" :key="item.section" class="nav-item">
          <button
            type="button"
            class="nav-link nav-button"
            :class="{ active: activeSection === item.section }"
            :aria-current="activeSection === item.section ? 'page' : undefined"
            @click="$emit('change-section', item.section)"
          >
            {{ item.label }}
          </button>
        </li>
      </ul>
    </div>
  </nav>
</template>
