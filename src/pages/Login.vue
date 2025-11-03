<template>
  <div
    class="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 flex items-center justify-center p-4"
  >
    <!-- Background decoration -->
    <div class="absolute inset-0 overflow-hidden">
      <div class="absolute top-20 left-10 w-72 h-72 bg-blue-500/10 rounded-full blur-3xl"></div>
      <div
        class="absolute bottom-20 right-10 w-72 h-72 bg-purple-500/10 rounded-full blur-3xl"
      ></div>
    </div>

    <!-- Login container -->
    <div class="relative w-full max-w-md">
      <!-- Logo and title -->
      <div class="text-center mb-8">
        <h1 class="text-4xl font-bold text-white mb-2">Secomm后台管理系统</h1>
        <p class="text-slate-400">教学用小电商后台</p>
      </div>

      <!-- Login card -->
      <div
        class="bg-slate-800/50 backdrop-blur-xl border border-slate-700 rounded-2xl p-8 shadow-2xl"
      >
        <div class="mb-8">
          <h2 class="text-2xl font-bold text-white mb-2">登 录</h2>
          <p class="text-slate-400">请选择登录的角色</p>
        </div>

        <form @submit.prevent="handleLogin" class="space-y-6">
          <!-- Name input -->
          <div>
            <label class="block text-sm font-medium text-slate-300 mb-2">姓名</label>
            <input
              v-model="formData.name"
              type="text"
              placeholder="John Doe"
              class="w-full px-4 py-2 bg-slate-700/50 border border-slate-600 rounded-lg text-white placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition"
              required
            />
          </div>

          <!-- Email input -->
          <div>
            <label class="block text-sm font-medium text-slate-300 mb-2">邮箱地址</label>
            <input
              v-model="formData.email"
              type="email"
              placeholder="john@example.com"
              class="w-full px-4 py-2 bg-slate-700/50 border border-slate-600 rounded-lg text-white placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition"
              required
            />
          </div>

          <!-- Role selection -->
          <div>
            <label class="block text-sm font-medium text-slate-300 mb-3">角色</label>
            <div class="space-y-2">
              <label
                v-for="role in roles"
                :key="role"
                class="flex items-center p-3 bg-slate-700/30 border border-slate-600 rounded-lg cursor-pointer hover:border-blue-500 transition"
                :class="{ 'border-blue-500 bg-blue-500/10': formData.role === role }"
              >
                <input
                  v-model="formData.role"
                  type="radio"
                  :value="role"
                  class="w-4 h-4 text-blue-500 cursor-pointer"
                />
                <span class="ml-3 flex-1">
                  <span class="block font-medium text-white">{{ getRoleDisplay(role) }}</span>
                  <span class="block text-xs text-slate-400">{{ getRoleDescription(role) }}</span>
                </span>
              </label>
            </div>
          </div>

          <!-- Submit button -->
          <button
            type="submit"
            class="w-full py-2.5 bg-gradient-to-r from-blue-600 to-blue-500 text-white font-semibold rounded-lg hover:from-blue-700 hover:to-blue-600 transition duration-200 shadow-lg hover:shadow-blue-500/50"
          >
            登 录
          </button>
        </form>

        <!-- Demo info -->
        <div class="mt-6 p-3 bg-slate-700/30 border border-slate-600 rounded-lg">
          <p class="text-xs text-slate-400">
            <span class="font-semibold text-slate-300">Demo Mode:</span> Enter any name and email,
            select a role, and click Sign In to explore the admin panel.
          </p>
        </div>
      </div>

      <!-- Footer -->
      <p class="text-center text-slate-500 text-sm mt-6">架构 Spring Framework + Vue 3</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import { roleConfigurations } from '@/config/roles'
import type { UserRole } from '@/config/roles'

const router = useRouter()
const authStore = useAuthStore()

const formData = ref({
  name: '',
  email: '',
  role: 'manager' as UserRole,
})

const roles: UserRole[] = ['admin', 'manager', 'staff']

function getRoleDisplay(role: UserRole): string {
  return roleConfigurations[role].displayName
}

function getRoleDescription(role: UserRole): string {
  return roleConfigurations[role].description
}

function handleLogin() {
  authStore.login(formData.value.name, formData.value.email, formData.value.role)
  router.push('/dashboard')
}
</script>
