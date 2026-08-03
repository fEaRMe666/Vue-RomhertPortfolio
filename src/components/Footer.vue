<script setup>
defineEmits(['go-home'])
</script>

<template>
  <footer id="footer" class="fixed-bottom py-0 general-footer">
    <div class="d-flex align-items-center justify-content-between footer-box">
      <button type="button" class="footer-brand" @click="$emit('go-home')">
        <img
          src="/images/brand/portfolio-icon.jpg"
          width="60"
          height="60"
          class="rounded-circle"
          alt="Romhert Alteza portfolio logo"
        />
        <span class="ms-2 text-paleyellow">Romhert Alteza</span>
      </button>

      <div class="d-none d-md-flex text-paleyellow">My Portfolio | 2026-06-24</div>

      <div class="d-flex footer-socials">
        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" aria-label="Facebook">
          <img class="rounded-circle footer-social-icon" src="/images/social/facebook.png" width="38" height="38" alt="" />
        </a>
        <a href="https://www.instagram.com/" target="_blank" rel="noopener noreferrer" aria-label="Instagram">
          <img class="footer-social-icon" src="/images/social/instagram.png" width="38" height="38" alt="" />
        </a>
        <a
          href="https://www.linkedin.com/in/romhert-alteza-716032124"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="LinkedIn"
        >
          <img class="footer-social-icon" src="/images/social/linkedin.png" width="38" height="38" alt="" />
        </a>
      </div>
    </div>
  </footer>
</template>
