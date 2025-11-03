<template>
  <PageLayout title="User Management">
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">User Management</h1>
      <p class="text-gray-600 mt-1">管理系统用户</p>
    </div>

    <!-- Search and Filter Section -->
    <el-card class="mb-6" shadow="never">
      <div class="flex gap-4 items-center">
        <el-input
          v-model="searchQuery"
          placeholder="Search users by name or email..."
          :prefix-icon="Search"
          style="width: 400px"
          clearable
        />
        <el-select
          v-model="selectedRegistrationStatus"
          placeholder="Filter by registration status"
          style="width: 200px"
          clearable
        >
          <el-option label="All Status" value="" />
          <el-option label="Registered" value="Registered" />
          <el-option label="Pending" value="Pending" />
          <el-option label="Verified" value="Verified" />
          <el-option label="Suspended" value="Suspended" />
        </el-select>
      </div>
    </el-card>

    <!-- Users Table -->
    <el-card shadow="never">
      <el-table :data="filteredUsers" style="width: 100%" stripe>
        <el-table-column prop="id" label="ID" width="80" />

        <el-table-column prop="name" label="Name" min-width="150">
          <template #default="{ row }">
            <div class="flex items-center gap-3">
              <el-avatar :size="32">
                {{ row.name.charAt(0).toUpperCase() }}
              </el-avatar>
              <span class="font-medium">{{ row.name }}</span>
            </div>
          </template>
        </el-table-column>

        <el-table-column prop="email" label="Email" min-width="200" />

        <el-table-column prop="role" label="Role" width="120">
          <template #default="{ row }">
            <el-tag :type="getRoleTagType(row.role)">
              {{ row.role }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column prop="registrationStatus" label="Registration Status" width="150">
          <template #default="{ row }">
            <el-tag :type="getRegistrationStatusTagType(row.registrationStatus)">
              {{ row.registrationStatus }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column prop="status" label="Status" width="120">
          <template #default="{ row }">
            <el-tag :type="row.status === 'Active' ? 'success' : 'danger'">
              {{ row.status }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column label="Actions" width="150">
          <template #default="{ row }">
            <div class="flex gap-2">
              <el-button type="primary" size="small" @click="editUser(row)" :icon="Edit" circle />
              <el-button
                :type="row.status === 'Active' ? 'warning' : 'success'"
                size="small"
                @click="toggleUserStatus(row)"
                :icon="Ban"
                circle
              />
            </div>
          </template>
        </el-table-column>
      </el-table>
    </el-card>

    <!-- Edit User Dialog -->
    <el-dialog v-model="showModal" title="Edit User" width="500px" :before-close="closeModal">
      <el-form v-if="currentUser" :model="currentUser" label-width="140px" label-position="left">
        <el-form-item label="Name">
          <el-input v-model="currentUser.name" />
        </el-form-item>

        <el-form-item label="Email">
          <el-input v-model="currentUser.email" />
        </el-form-item>

        <el-form-item label="Role">
          <el-select v-model="currentUser.role" style="width: 100%">
            <el-option label="Customer" value="Customer" />
            <el-option label="Admin" value="Admin" />
            <el-option label="Manager" value="Manager" />
          </el-select>
        </el-form-item>

        <el-form-item label="Registration Status">
          <el-select v-model="currentUser.registrationStatus" style="width: 100%">
            <el-option label="Registered" value="Registered" />
            <el-option label="Pending" value="Pending" />
            <el-option label="Verified" value="Verified" />
            <el-option label="Suspended" value="Suspended" />
          </el-select>
        </el-form-item>

        <el-form-item label="Status">
          <el-switch
            v-model="currentUser.active"
            active-text="Active"
            inactive-text="Inactive"
            :active-value="true"
            :inactive-value="false"
          />
        </el-form-item>
      </el-form>

      <template #footer>
        <div class="flex gap-2 justify-end">
          <el-button @click="closeModal">Cancel</el-button>
          <el-button type="primary" @click="saveUser">Save Changes</el-button>
        </div>
      </template>
    </el-dialog>
  </PageLayout>
</template>

<script setup>
import PageLayout from '@/components/PageLayout.vue'
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { Search, Edit, Ban } from 'lucide-vue-next'
import { ElMessage } from 'element-plus'

const router = useRouter()

const users = ref([
  {
    id: 1,
    name: 'John Doe',
    email: 'john@example.com',
    role: 'Customer',
    status: 'Active',
    registrationStatus: 'Verified',
  },
  {
    id: 2,
    name: 'Jane Smith',
    email: 'jane@example.com',
    role: 'Customer',
    status: 'Active',
    registrationStatus: 'Registered',
  },
  {
    id: 3,
    name: 'Bob Johnson',
    email: 'bob@example.com',
    role: 'Admin',
    status: 'Active',
    registrationStatus: 'Verified',
  },
  {
    id: 4,
    name: 'Alice Brown',
    email: 'alice@example.com',
    role: 'Customer',
    status: 'Inactive',
    registrationStatus: 'Pending',
  },
  {
    id: 5,
    name: 'Charlie Wilson',
    email: 'charlie@example.com',
    role: 'Customer',
    status: 'Active',
    registrationStatus: 'Suspended',
  },
])

const searchQuery = ref('')
const selectedRegistrationStatus = ref('')
const showModal = ref(false)
const currentUser = ref(null)

const filteredUsers = computed(() => {
  let filtered = users.value

  // Filter by search query
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    filtered = filtered.filter(
      (user) => user.name.toLowerCase().includes(query) || user.email.toLowerCase().includes(query)
    )
  }

  // Filter by registration status
  if (selectedRegistrationStatus.value) {
    filtered = filtered.filter(
      (user) => user.registrationStatus === selectedRegistrationStatus.value
    )
  }

  return filtered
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

const editUser = (user) => {
  // Navigate to user detail page instead of opening modal
  router.push(`/users/${user.id}`)
}

const saveUser = () => {
  const index = users.value.findIndex((u) => u.id === currentUser.value.id)
  users.value[index] = {
    ...currentUser.value,
    status: currentUser.value.active ? 'Active' : 'Inactive',
  }
  ElMessage.success('User updated successfully!')
  closeModal()
}

const toggleUserStatus = (user) => {
  user.status = user.status === 'Active' ? 'Inactive' : 'Active'
  const action = user.status === 'Active' ? 'activated' : 'deactivated'
  ElMessage.success(`User ${action} successfully!`)
}

const closeModal = () => {
  showModal.value = false
  currentUser.value = null
}
</script>
