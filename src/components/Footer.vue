<template>
  <footer class="footer">
    <div class="footer-links">
      <a href="#" class="footer-link">Cookie Preferences</a>
      <span class="separator">·</span>
      <a href="#" class="footer-link">Report</a>
      <span class="separator">·</span>
      <a href="#" class="footer-link">Privacy</a>
    </div>
  </footer>
</template>

<script setup>
// Footer component
</script>

<style scoped>
.footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1rem 0 0.5rem 0;
  margin-top: 0.5rem;
  animation: fadeIn 0.8s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.footer-links {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.75rem;
  flex-wrap: wrap;
  justify-content: center;
}

.footer-link {
  color: rgba(255, 255, 255, 0.9);
  text-decoration: none;
  transition: all 0.2s ease;
}

.footer-link:hover {
  color: #ffffff;
  text-decoration: underline;
}

.separator {
  color: rgba(255, 255, 255, 0.6);
  opacity: 0.7;
}

@media (max-width: 767px) {
  .footer {
    padding: 0.75rem 0 0.25rem 0;
  }

  .footer-links {
    font-size: 0.6875rem;
  }

  .footer-link {
    color: rgba(255, 255, 255, 0.9);
  }
}
</style>

