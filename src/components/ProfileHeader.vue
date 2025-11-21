<template>
  <div class="profile-header">
    <div class="avatar-container">
      <img 
        :src="avatar" 
        :alt="username"
        class="avatar"
        @error="handleImageError"
      />
    </div>
    
    <h1 class="username">{{ username }}</h1>
    
    <p class="bio" v-if="bio">{{ bio }}</p>
  </div>
</template>

<script setup>
defineProps({
  username: {
    type: String,
    required: true
  },
  avatar: {
    type: String,
    required: true
  },
  bio: {
    type: String,
    default: ''
  }
})

const handleImageError = (e) => {
  e.target.src = 'https://via.placeholder.com/96?text=Avatar'
}
</script>

<style scoped>
.profile-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  margin-bottom: 1.5rem;
  animation: fadeIn 0.6s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.avatar-container {
  margin-bottom: 1rem;
}

.avatar {
  width: 96px;
  height: 96px;
  border-radius: 50%;
  object-fit: cover;
  border: none;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  transition: transform 0.3s ease;
}

.avatar:hover {
  transform: scale(1.05);
}

.username {
  font-size: 1.25rem;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 0.5rem;
  letter-spacing: -0.3px;
}

.bio {
  font-size: 0.875rem;
  font-weight: 400;
  color: #ffffff;
  line-height: 1.5;
  max-width: 90%;
  white-space: pre-line;
  margin-top: 0.25rem;
  opacity: 0.95;
}

@media (max-width: 767px) {
  .avatar {
    width: 80px;
    height: 80px;
  }

  .username {
    font-size: 1.125rem;
  }

  .bio {
    font-size: 0.8125rem;
    max-width: 95%;
  }
}
</style>

