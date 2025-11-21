<template>
  <div class="app-wrapper">
    <div class="profile-card">
      <div class="card-top-bar">
        <button class="card-icon-button card-logo-button" @click="goToHome">
          <svg width="20" height="20" viewBox="0 0 80 97.7" xmlns="http://www.w3.org/2000/svg">
            <path d="M0.2,33.1h24.2L7.1,16.7l9.5-9.6L33,23.8V0h14.2v23.8L63.6,7.1l9.5,9.6L55.8,33H80v13.5H55.7l17.3,16.7l-9.5,9.4L40,49.1
              L16.5,72.7L7,63.2l17.3-16.7H0V33.1H0.2z M33.1,65.8h14.2v32H33.1V65.8z" fill="#000000"/>
          </svg>
        </button>
        <button class="card-icon-button card-share-button" @click="shareProfile">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="currentColor" viewBox="0 0 256 256">
            <path d="M216,112v96a16,16,0,0,1-16,16H56a16,16,0,0,1-16-16V112A16,16,0,0,1,56,96H80a8,8,0,0,1,0,16H56v96H200V112H176a8,8,0,0,1,0-16h24A16,16,0,0,1,216,112ZM93.66,69.66,120,43.31V136a8,8,0,0,0,16,0V43.31l26.34,26.35a8,8,0,0,0,11.32-11.32l-40-40a8,8,0,0,0-11.32,0l-40,40A8,8,0,0,0,93.66,69.66Z"></path>
          </svg>
        </button>
      </div>

      <ProfileHeader 
        :username="profile.username"
        :avatar="profile.avatar"
        :bio="profile.bio"
      />

      <div class="links-container">
        <LinkButton 
          v-for="link in profile.links"
          :key="link.id"
          :title="link.title"
          :url="link.url"
          :icon="link.icon"
        />
      </div>

      <div class="join-button-container">
        <button class="join-button" @click="goToLinktree">
          <span>linktr.ee/you</span>
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 4L4 12M4 4l8 8" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>

      <Footer />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ProfileHeader from './components/ProfileHeader.vue'
import LinkButton from './components/LinkButton.vue'
import Footer from './components/Footer.vue'
import { profileData } from './data/profile.js'

const profile = ref(profileData)

const goToHome = () => {
  window.location.href = 'https://linktr.ee'
}

const shareProfile = () => {
  if (navigator.share) {
    navigator.share({
      title: profile.value.username,
      text: profile.value.bio,
      url: window.location.href
    })
  } else {
    navigator.clipboard.writeText(window.location.href)
    alert('Link copied to clipboard!')
  }
}

const goToLinktree = () => {
  window.open('https://linktr.ee', '_blank')
}
</script>

<style scoped>
.app-wrapper {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  padding: 2rem 1rem;
  z-index: 1;
}

.profile-card {
  max-width: 480px;
  width: 100%;
  padding: 2rem;
  padding-top: 1.5rem;
  position: relative;
  z-index: 2;
  background: linear-gradient(180deg, #F0A5FF 0%, #E935F8 40%, #C91FD9 70%, #A01BB8 100%);
  border-radius: 24px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.card-top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.card-icon-button {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border: none;
  background: transparent;
  color: #ffffff;
  cursor: pointer;
  transition: all 0.2s ease;
  opacity: 0.9;
  padding: 0;
}

.card-logo-button {
  background: #ffffff;
  border-radius: 50%;
  padding: 6px;
}

.card-logo-button svg {
  width: 16px;
  height: 16px;
}

.card-logo-button:hover {
  opacity: 1;
  transform: scale(1.1);
  background: #f9fafb;
}

.card-share-button {
  background: #ffffff;
  border-radius: 50%;
  padding: 6px;
  color: #000000;
}

.card-share-button svg {
  width: 16px;
  height: 16px;
}

.card-share-button:hover {
  opacity: 1;
  transform: scale(1.1);
  background: #f9fafb;
}

.card-icon-button:hover {
  opacity: 1;
  transform: scale(1.1);
}

.card-icon-button:active {
  transform: scale(0.95);
}

.links-container {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 2rem;
  margin-bottom: 1.5rem;
}

.join-button-container {
  margin-top: 1.5rem;
  margin-bottom: 1.5rem;
  display: flex;
  justify-content: center;
  align-items: center;
}

.join-button {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.25rem;
  background: #ffffff;
  border: 1px solid rgba(0, 0, 0, 0.2);
  border-radius: 24px;
  color: #000000;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  animation: bounce 2s infinite;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  white-space: nowrap;
}

.join-button svg {
  flex-shrink: 0;
  opacity: 0.7;
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-8px);
  }
}

.join-button:hover {
  background: #f9fafb;
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  animation: none;
}

.join-button:active {
  transform: translateY(-2px);
  animation: none;
}

/* Mobile styles */
@media (max-width: 767px) {
  .app-wrapper {
    padding: 1rem;
    padding-top: 2rem;
  }

  .profile-card {
    padding: 1.5rem;
    padding-top: 1.25rem;
    max-width: 100%;
  }

  .card-top-bar {
    margin-bottom: 1rem;
  }

  .links-container {
    gap: 10px;
    margin-top: 1.5rem;
    margin-bottom: 1rem;
  }

  .join-button-container {
    margin-top: 1rem;
    margin-bottom: 1rem;
  }
}

@media (min-width: 1024px) {
  .profile-card {
    max-width: 520px;
  }
}
</style>

