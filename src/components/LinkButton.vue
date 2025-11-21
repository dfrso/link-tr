<template>
  <a 
    :href="url" 
    target="_blank" 
    rel="noopener noreferrer"
    class="link-button"
    @mouseenter="isHovered = true"
    @mouseleave="isHovered = false"
  >
    <span class="link-content">
      <span class="link-title">{{ title }}</span>
    </span>
    
    <span class="link-dots">
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
        <circle cx="10" cy="4" r="1.5" fill="currentColor"/>
        <circle cx="10" cy="10" r="1.5" fill="currentColor"/>
        <circle cx="10" cy="16" r="1.5" fill="currentColor"/>
      </svg>
    </span>
  </a>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  title: {
    type: String,
    required: true
  },
  url: {
    type: String,
    required: true
  },
  icon: {
    type: String,
    default: ''
  }
})

const isHovered = ref(false)
</script>

<style scoped>
.link-button {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem 1.25rem;
  min-height: 56px;
  border: 1px solid rgba(255, 255, 255, 0.6);
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.1);
  color: #ffffff;
  text-decoration: none;
  transition: all 0.3s ease;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  backdrop-filter: blur(10px);
  animation: slideIn 0.4s ease-out;
  animation-fill-mode: backwards;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.link-button:nth-child(1) { animation-delay: 0.1s; }
.link-button:nth-child(2) { animation-delay: 0.2s; }
.link-button:nth-child(3) { animation-delay: 0.3s; }
.link-button:nth-child(4) { animation-delay: 0.4s; }
.link-button:nth-child(5) { animation-delay: 0.5s; }

.link-button:hover {
  background: rgba(255, 255, 255, 0.15);
  border-color: rgba(255, 255, 255, 0.9);
  transform: translateY(-2px);
}

.link-button:active {
  transform: translateY(0);
}

.link-content {
  display: flex;
  align-items: center;
  justify-content: center;
  flex: 1;
}

.link-title {
  font-size: 0.9375rem;
  font-weight: 500;
  line-height: 1.4;
  text-align: center;
  color: #ffffff;
}

.link-dots {
  display: flex;
  align-items: center;
  position: absolute;
  right: 1rem;
  opacity: 0.7;
  transition: opacity 0.3s ease;
  color: #ffffff;
}

.link-button:hover .link-dots {
  opacity: 1;
}

@media (max-width: 768px) {
  .link-button {
    padding: 0.875rem 1rem;
    min-height: 52px;
  }

  .link-title {
    font-size: 0.875rem;
  }
}
</style>

