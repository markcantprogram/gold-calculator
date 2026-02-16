<template>
  <div class="page login-container">
    <div class="glass-card login-card">
      <div class="card-header">
        <h2>Welcome Back</h2>
        <p class="subtitle">Login to access the Gold Calculator</p>
      </div>
      <form @submit.prevent="handleLogin" class="login-form">
        <div v-if="errorMessage" class="error-message">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"></circle>
            <line x1="12" y1="8" x2="12" y2="12"></line>
            <line x1="12" y1="16" x2="12.01" y2="16"></line>
          </svg>
          {{ errorMessage }}
        </div>
        <div class="form-group">
          <label for="email">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
              <polyline points="22,6 12,13 2,6"></polyline>
            </svg>
            Email Address
          </label>
          <input
            type="email"
            id="email"
            v-model="formData.email"
            required
            placeholder="Enter your email"
            class="input-field"
          />
        </div>
        <div class="form-group">
          <label for="password">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
            </svg>
            Password
          </label>
          <input
            type="password"
            id="password"
            v-model="formData.password"
            required
            placeholder="Enter your password"
            class="input-field"
          />
        </div>
        <button type="submit" class="btn btn-primary login-btn">
          <span>Login</span>
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="5" y1="12" x2="19" y2="12"></line>
            <polyline points="12 5 19 12 12 19"></polyline>
          </svg>
        </button>
        <div class="register-link">
          <p>Don't have an account?</p>
          <a href="#" @click.prevent="goToRegister" class="text-link register-btn">
            Register here
          </a>
        </div>
      </form>
    </div>
    
    <SuccessModal
      :show="showSuccessModal"
      title="Login Successful!"
      message="Welcome back! You can now access the Gold Calculator."
      @close="handleModalClose"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import SuccessModal from './SuccessModal.vue'

interface LoginData {
  email: string
  password: string
}

const emit = defineEmits<{
  loggedIn: [data: { name: string; email: string }]
  goToRegister: []
}>()

const formData = ref<LoginData>({
  email: '',
  password: ''
})

const errorMessage = ref('')
const showSuccessModal = ref(false)

const handleLogin = () => {
  errorMessage.value = ''
  
  // Get registered users from localStorage
  const registeredUsers = JSON.parse(localStorage.getItem('registeredUsers') || '[]')
  
  // Find user by email
  const user = registeredUsers.find((u: any) => u.email === formData.value.email)
  
  if (!user) {
    errorMessage.value = 'Email not found. Please register first.'
    return
  }
  
  if (user.password !== formData.value.password) {
    errorMessage.value = 'Incorrect password. Please try again.'
    return
  }
  
  // Show success modal
  showSuccessModal.value = true
}

const handleModalClose = () => {
  showSuccessModal.value = false
  // Emit logged in event after modal closes
  const registeredUsers = JSON.parse(localStorage.getItem('registeredUsers') || '[]')
  const user = registeredUsers.find((u: any) => u.email === formData.value.email)
  if (user) {
    emit('loggedIn', { name: user.name, email: user.email })
  }
}

const goToRegister = () => {
  emit('goToRegister')
}
</script>

<style scoped>
.login-container {
  width: 100%;
}

.login-card {
  padding: 48px;
  width: 100%;
  max-width: 480px;
  position: relative;
  overflow: hidden;
}

.login-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, rgba(251, 191, 36, 0.95) 0%, rgba(52, 211, 153, 0.9) 100%);
  opacity: 0.9;
}

.card-header {
  text-align: center;
  margin-bottom: 32px;
}

h2 {
  color: var(--text);
  margin-bottom: 8px;
  font-size: 2em;
  font-weight: 700;
}

.subtitle {
  color: var(--muted);
  font-size: 14px;
  margin: 0;
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.error-message {
  background: rgba(251, 113, 133, 0.12);
  color: rgba(255, 255, 255, 0.92);
  padding: 14px 16px;
  border-radius: 10px;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 10px;
  border: 1px solid rgba(251, 113, 133, 0.35);
  animation: shake 0.3s;
}

.error-message svg {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-5px); }
  75% { transform: translateX(5px); }
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

label {
  color: rgba(255, 255, 255, 0.82);
  font-weight: 600;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 8px;
}

label svg {
  width: 18px;
  height: 18px;
  color: rgba(251, 191, 36, 0.95);
}

.input-field {
  /* Keep class for markup */
  font-size: 16px;
}

.input-field::placeholder {
  color: var(--muted-2);
}

.login-btn {
  margin-top: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
}

.login-btn svg {
  width: 20px;
  height: 20px;
}

.register-link {
  text-align: center;
  margin-top: 8px;
}

.register-link p {
  color: var(--muted);
  font-size: 14px;
  margin-bottom: 8px;
}

/* `.text-link` provides the styling; this class is just a hook for future tweaks */
</style>
