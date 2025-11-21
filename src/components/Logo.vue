<template>
  <div class="logo-container">
    <svg 
      version="1.1" 
      id="Layer_1" 
      xmlns="http://www.w3.org/2000/svg" 
      xmlns:xlink="http://www.w3.org/1999/xlink" 
      viewBox="0 0 80 97.7" 
      class="logo-svg"
    >
      <path d="M0.2,33.1h24.2L7.1,16.7l9.5-9.6L33,23.8V0h14.2v23.8L63.6,7.1l9.5,9.6L55.8,33H80v13.5H55.7l17.3,16.7l-9.5,9.4L40,49.1
        L16.5,72.7L7,63.2l17.3-16.7H0V33.1H0.2z M33.1,65.8h14.2v32H33.1V65.8z"/>
    </svg>
  </div>
</template>

<script setup>
// Logo component
</script>

<style scoped>
.logo-container {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  background: #22c55e;
  border-radius: 12px;
  padding: 10px;
  margin-bottom: 1rem;
  transition: all 0.3s ease;
}

.logo-container:hover {
  background: #16a34a;
  transform: scale(1.05);
}

.logo-svg {
  width: 100%;
  height: 100%;
  fill: #ffffff;
}

@media (max-width: 767px) {
  .logo-container {
    width: 40px;
    height: 40px;
    padding: 8px;
    margin-bottom: 0.75rem;
  }
}
</style>

