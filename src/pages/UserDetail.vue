<template>
  <PageLayout title="User Details">
    <div class="mb-6">
      <el-breadcrumb separator="/">
        <el-breadcrumb-item>
          <router-link to="/users" class="hover:text-blue-600">User Management</router-link>
        </el-breadcrumb-item>
        <el-breadcrumb-item>User Details</el-breadcrumb-item>
      </el-breadcrumb>
      <h1 class="text-3xl font-bold text-gray-800 mt-4">User Details</h1>
    </div>

    <div v-if="user" class="space-y-6">
      <!-- User Basic Information -->
      <el-card shadow="never">
        <template #header>
          <div class="flex items-center justify-between">
            <h2 class="text-xl font-semibold">Basic Information</h2>
            <el-button type="primary" @click="editMode = !editMode">
              {{ editMode ? 'Cancel' : 'Edit' }}
            </el-button>
          </div>
        </template>

        <div v-if="!editMode">
          <el-row :gutter="24">
            <el-col :span="8">
              <div class="flex flex-col items-center text-center">
                <el-avatar :size="120" class="mb-4">
                  {{ user.name.charAt(0).toUpperCase() }}
                </el-avatar>
                <h3 class="text-2xl font-bold text-gray-800">{{ user.name }}</h3>
                <p class="text-gray-600">{{ user.email }}</p>
              </div>
            </el-col>
            <el-col :span="16">
              <el-descriptions :column="2" border>
                <el-descriptions-item label="User ID">#{{ user.id }}</el-descriptions-item>
                <el-descriptions-item label="Role">
                  <el-tag :type="getRoleTagType(user.role)">{{ user.role }}</el-tag>
                </el-descriptions-item>
                <el-descriptions-item label="Registration Status">
                  <el-tag :type="getRegistrationStatusTagType(user.registrationStatus)">
                    {{ user.registrationStatus }}
                  </el-tag>
                </el-descriptions-item>
                <el-descriptions-item label="Account Status">
                  <el-tag :type="user.status === 'Active' ? 'success' : 'danger'">
                    {{ user.status }}
                  </el-tag>
                </el-descriptions-item>
                <el-descriptions-item label="Join Date">{{
                  user.joinDate || 'N/A'
                }}</el-descriptions-item>
                <el-descriptions-item label="Last Login">{{
                  user.lastLogin || 'N/A'
                }}</el-descriptions-item>
              </el-descriptions>
            </el-col>
          </el-row>
        </div>

        <!-- Edit Form -->
        <div v-else>
          <el-form :model="editForm" label-width="140px" label-position="left">
            <el-row :gutter="24">
              <el-col :span="12">
                <el-form-item label="Name">
                  <el-input v-model="editForm.name" />
                </el-form-item>
              </el-col>
              <el-col :span="12">
                <el-form-item label="Email">
                  <el-input v-model="editForm.email" />
                </el-form-item>
              </el-col>
            </el-row>
            <el-row :gutter="24">
              <el-col :span="12">
                <el-form-item label="Role">
                  <el-select v-model="editForm.role" style="width: 100%">
                    <el-option label="Customer" value="Customer" />
                    <el-option label="Admin" value="Admin" />
                    <el-option label="Manager" value="Manager" />
                  </el-select>
                </el-form-item>
              </el-col>
              <el-col :span="12">
                <el-form-item label="Registration Status">
                  <el-select v-model="editForm.registrationStatus" style="width: 100%">
                    <el-option label="Registered" value="Registered" />
                    <el-option label="Pending" value="Pending" />
                    <el-option label="Verified" value="Verified" />
                    <el-option label="Suspended" value="Suspended" />
                  </el-select>
                </el-form-item>
              </el-col>
            </el-row>
            <el-form-item label="Account Status">
              <el-switch
                v-model="editForm.active"
                active-text="Active"
                inactive-text="Inactive"
                :active-value="true"
                :inactive-value="false"
              />
            </el-form-item>
            <el-form-item>
              <el-button type="primary" @click="saveUser">Save Changes</el-button>
              <el-button @click="editMode = false">Cancel</el-button>
            </el-form-item>
          </el-form>
        </div>
      </el-card>

      <!-- User Orders (only show if user is active) -->
      <el-card v-if="user.status === 'Active'" shadow="never">
        <template #header>
          <div class="flex items-center justify-between">
            <h2 class="text-xl font-semibold">Order History</h2>
            <el-tag type="info">{{ userOrders.length }} orders</el-tag>
          </div>
        </template>

        <el-table :data="userOrders" style="width: 100%" stripe>
          <el-table-column prop="id" label="Order ID" width="120">
            <template #default="{ row }">
              <span class="font-medium">#{{ row.id }}</span>
            </template>
          </el-table-column>

          <el-table-column prop="date" label="Date" width="120" />

          <el-table-column prop="amount" label="Amount" width="120">
            <template #default="{ row }">
              <span class="font-semibold text-green-600">${{ row.amount }}</span>
            </template>
          </el-table-column>

          <el-table-column prop="status" label="Status" width="120">
            <template #default="{ row }">
              <el-tag :type="getOrderStatusTagType(row.status)">
                {{ row.status }}
              </el-tag>
            </template>
          </el-table-column>

          <el-table-column prop="items" label="Items" min-width="200">
            <template #default="{ row }">
              <span class="text-gray-600">{{ row.items }} items</span>
            </template>
          </el-table-column>

          <el-table-column label="Actions" width="100">
            <template #default="{ row }">
              <el-button type="primary" size="small" @click="viewOrder(row)" circle :icon="Eye" />
            </template>
          </el-table-column>
        </el-table>

        <div v-if="userOrders.length === 0" class="text-center py-8 text-gray-500">
          <el-icon size="48"><ShoppingCart /></el-icon>
          <p class="mt-2">No orders found for this user</p>
        </div>
      </el-card>

      <!-- Inactive User Message -->
      <el-card v-else shadow="never">
        <div class="text-center py-8 text-gray-500">
          <el-icon size="48"><UserX /></el-icon>
          <p class="mt-2">Order history is only available for active users</p>
        </div>
      </el-card>
    </div>

    <!-- Loading State -->
    <div v-else class="flex justify-center items-center h-64">
      <el-loading-spinner size="32" />
    </div>
  </PageLayout>
</template>

<script setup>
import PageLayout from '@/components/PageLayout.vue'
import { ref, onMounted, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { Eye, ShoppingCart, UserX } from 'lucide-vue-next'
import { ElMessage } from 'element-plus'

const route = useRoute()
const router = useRouter()

const user = ref(null)
const editMode = ref(false)
const editForm = ref({})

// Mock user data - in real app, fetch from API
const users = [
  {
    id: 1,
    name: 'John Doe',
    email: 'john@example.com',
    role: 'Customer',
    status: 'Active',
    registrationStatus: 'Verified',
    joinDate: '2023-01-15',
    lastLogin: '2024-01-10 14:30',
  },
  {
    id: 2,
    name: 'Jane Smith',
    email: 'jane@example.com',
    role: 'Customer',
    status: 'Active',
    registrationStatus: 'Registered',
    joinDate: '2023-03-22',
    lastLogin: '2024-01-09 09:15',
  },
  {
    id: 3,
    name: 'Bob Johnson',
    email: 'bob@example.com',
    role: 'Admin',
    status: 'Active',
    registrationStatus: 'Verified',
    joinDate: '2022-11-08',
    lastLogin: '2024-01-10 16:45',
  },
  {
    id: 4,
    name: 'Alice Brown',
    email: 'alice@example.com',
    role: 'Customer',
    status: 'Inactive',
    registrationStatus: 'Pending',
    joinDate: '2023-12-01',
    lastLogin: '2023-12-15 11:20',
  },
  {
    id: 5,
    name: 'Charlie Wilson',
    email: 'charlie@example.com',
    role: 'Customer',
    status: 'Active',
    registrationStatus: 'Suspended',
    joinDate: '2023-08-10',
    lastLogin: '2024-01-08 13:10',
  },
]

// Mock orders data
const allOrders = [
  { id: 1001, userId: 1, date: '2024-01-08', amount: 299.99, status: 'Completed', items: 3 },
  { id: 1002, userId: 1, date: '2024-01-05', amount: 159.5, status: 'Shipped', items: 2 },
  { id: 1003, userId: 2, date: '2024-01-07', amount: 499.0, status: 'Processing', items: 1 },
  { id: 1004, userId: 2, date: '2024-01-03', amount: 89.99, status: 'Completed', items: 4 },
  { id: 1005, userId: 3, date: '2024-01-06', amount: 349.99, status: 'Pending', items: 2 },
  { id: 1006, userId: 5, date: '2024-01-04', amount: 199.99, status: 'Completed', items: 1 },
]

const userOrders = computed(() => {
  if (!user.value) return []
  return allOrders.filter((order) => order.userId === user.value.id)
})

onMounted(() => {
  const userId = parseInt(route.params.id)
  user.value = users.find((u) => u.id === userId)

  if (!user.value) {
    ElMessage.error('User not found')
    router.push('/users')
    return
  }

  // Initialize edit form
  editForm.value = {
    ...user.value,
    active: user.value.status === 'Active',
  }
})

const getRoleTagType = (role) => {
  const types = {
    Admin: 'danger',
    Manager: 'warning',
    Customer: 'primary',
  }
  return types[role] || 'default'
}

const getRegistrationStatusTagType = (status) => {
  const types = {
    Verified: 'success',
    Registered: 'primary',
    Pending: 'warning',
    Suspended: 'danger',
  }
  return types[status] || 'default'
}

const getOrderStatusTagType = (status) => {
  const types = {
    Completed: 'success',
    Processing: 'primary',
    Pending: 'warning',
    Shipped: 'info',
    Cancelled: 'danger',
  }
  return types[status] || 'default'
}

const saveUser = () => {
  // Update user data
  Object.assign(user.value, {
    ...editForm.value,
    status: editForm.value.active ? 'Active' : 'Inactive',
  })

  editMode.value = false
  ElMessage.success('User updated successfully!')
}

const viewOrder = (order) => {
  ElMessage.info(`Viewing order #${order.id}`)
  // In real app, navigate to order detail page
}
</script>

<style scoped>
.el-descriptions {
  margin-top: 20px;
}
</style>
