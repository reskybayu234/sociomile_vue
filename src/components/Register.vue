<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100 px-4">
    <div class="max-w-md w-full bg-white rounded-lg shadow-md p-8">
      <h2 class="text-2xl font-bold text-center mb-6">Create Agent Account</h2>
      <form @submit.prevent="handleRegister" class="space-y-4">
        <div>
          <label class="block text-sm font-medium">Tenant ID</label>
          <input v-model="form.tenant_id" type="text" placeholder="e.g. tenant-1" 
                 class="w-full border rounded p-2 focus:ring-2 focus:ring-indigo-500" required>
        </div>
        <div>
          <label class="block text-sm font-medium">Email Address</label>
          <input v-model="form.email" type="email" 
                 class="w-full border rounded p-2 focus:ring-2 focus:ring-indigo-500" required>
        </div>
        <div>
          <label class="block text-sm font-medium">Password</label>
          <input v-model="form.password" type="password" 
                 class="w-full border rounded p-2 focus:ring-2 focus:ring-indigo-500" required>
        </div>
        <button type="submit" class="w-full bg-green-600 text-white py-2 rounded hover:bg-green-700 transition font-semibold">
          Register Agent
        </button>
        <p class="text-center text-sm text-gray-600 mt-4">
          Already have an account? 
          <router-link to="/login" class="text-indigo-600 hover:underline">Login here</router-link>
        </p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import api from '../utils/api'

const router = useRouter()
const form = ref({
  tenant_id: '',
  email: '',
  password: '',
  role: 'agent'
})

const handleRegister = async () => {
  try {
    await api.post('/register', form.value)
    alert('Registration successful! Please login.')
    router.push('/login')
  } catch (err) {
    alert('Registration failed: ' + (err.response?.data?.message || err.message))
  }
}
</script>