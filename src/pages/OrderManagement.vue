<template>
  <PageLayout title="Order Management">
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">订单管理</h1>
      <p class="text-gray-600 mt-1">管理所有客户订单</p>
    </div>

    <!-- Filter Tabs -->
    <el-card class="mb-6" shadow="never">
      <el-radio-group v-model="filterStatus" size="default">
        <el-radio-button label="All">All</el-radio-button>
        <el-radio-button label="Pending">Pending</el-radio-button>
        <el-radio-button label="Processing">Processing</el-radio-button>
        <el-radio-button label="Shipped">Shipped</el-radio-button>
        <el-radio-button label="Completed">Completed</el-radio-button>
      </el-radio-group>
    </el-card>

    <!-- Orders Table -->
    <el-card shadow="never">
      <el-table :data="filteredOrders" style="width: 100%" stripe>
        <el-table-column prop="id" label="Order ID" width="120">
          <template #default="{ row }">
            <span class="font-medium">#{{ row.id }}</span>
          </template>
        </el-table-column>

        <el-table-column prop="customer" label="Customer" min-width="150" />

        <el-table-column prop="date" label="Date" width="120" />

        <el-table-column prop="amount" label="Amount" width="120">
          <template #default="{ row }">
            <span class="font-semibold text-green-600">${{ row.amount }}</span>
          </template>
        </el-table-column>

        <el-table-column prop="status" label="Status" width="120">
          <template #default="{ row }">
            <el-tag :type="getStatusTagType(row.status)">
              {{ row.status }}
            </el-tag>
          </template>
        </el-table-column>

        <el-table-column label="Actions" width="100">
          <template #default="{ row }">
            <el-button type="primary" size="small" @click="viewOrder(row)" circle :icon="Eye" />
          </template>
        </el-table-column>
      </el-table>
    </el-card>

    <!-- Order Detail Dialog -->
    <el-dialog
      v-model="showDetailModal"
      title="Order Details"
      width="600px"
      :before-close="closeDetailModal"
    >
      <div v-if="selectedOrder">
        <el-descriptions :column="2" border>
          <el-descriptions-item label="Order ID">#{{ selectedOrder.id }}</el-descriptions-item>
          <el-descriptions-item label="Customer">{{ selectedOrder.customer }}</el-descriptions-item>
          <el-descriptions-item label="Date">{{ selectedOrder.date }}</el-descriptions-item>
          <el-descriptions-item label="Amount">
            <span class="font-semibold text-green-600">${{ selectedOrder.amount }}</span>
          </el-descriptions-item>
          <el-descriptions-item label="Current Status">
            <el-tag :type="getStatusTagType(selectedOrder.status)">
              {{ selectedOrder.status }}
            </el-tag>
          </el-descriptions-item>
        </el-descriptions>

        <el-divider />

        <div class="mb-4">
          <label class="block text-gray-700 mb-2 font-medium">Update Status:</label>
          <el-select v-model="selectedOrder.status" style="width: 100%">
            <el-option label="Pending" value="Pending" />
            <el-option label="Processing" value="Processing" />
            <el-option label="Shipped" value="Shipped" />
            <el-option label="Completed" value="Completed" />
          </el-select>
        </div>

        <div class="mb-4">
          <h3 class="font-semibold mb-2">Order Items:</h3>
          <el-tag v-for="item in selectedOrder.items" :key="item" class="mr-2 mb-2" type="info">
            {{ item }}
          </el-tag>
        </div>
      </div>

      <template #footer>
        <div class="flex gap-2 justify-end">
          <el-button @click="closeDetailModal">Close</el-button>
          <el-button type="primary" @click="updateOrderStatus"> Update Status </el-button>
        </div>
      </template>
    </el-dialog>
  </PageLayout>
</template>

<script setup>
import PageLayout from '@/components/PageLayout.vue'
import { ref, computed } from 'vue'
import { Eye } from 'lucide-vue-next'
import { ElMessage } from 'element-plus'

const orders = ref([
  {
    id: 1001,
    customer: 'John Doe',
    date: '2024-01-15',
    amount: 299.99,
    status: 'Completed',
    items: ['Laptop Pro 15', 'Wireless Mouse'],
  },
  {
    id: 1002,
    customer: 'Jane Smith',
    date: '2024-01-16',
    amount: 159.5,
    status: 'Processing',
    items: ['Cotton T-Shirt (x3)', 'Programming Book'],
  },
  {
    id: 1003,
    customer: 'Bob Johnson',
    date: '2024-01-17',
    amount: 499.0,
    status: 'Pending',
    items: ['Coffee Maker', 'Wireless Mouse'],
  },
  {
    id: 1004,
    customer: 'Alice Brown',
    date: '2024-01-18',
    amount: 89.99,
    status: 'Completed',
    items: ['Programming Book'],
  },
  {
    id: 1005,
    customer: 'Charlie Wilson',
    date: '2024-01-19',
    amount: 349.99,
    status: 'Shipped',
    items: ['Laptop Pro 15'],
  },
])

const filterStatus = ref('All')
const showDetailModal = ref(false)
const selectedOrder = ref(null)

const filteredOrders = computed(() => {
  if (filterStatus.value === 'All') return orders.value
  return orders.value.filter((order) => order.status === filterStatus.value)
})

const getStatusTagType = (status) => {
  const types = {
    Completed: 'success',
    Processing: 'primary',
    Pending: 'warning',
    Shipped: 'info',
  }
  return types[status] || 'default'
}

const viewOrder = (order) => {
  selectedOrder.value = { ...order }
  showDetailModal.value = true
}

const updateOrderStatus = () => {
  const index = orders.value.findIndex((o) => o.id === selectedOrder.value.id)
  orders.value[index].status = selectedOrder.value.status
  ElMessage.success('Order status updated successfully!')
  closeDetailModal()
}

const closeDetailModal = () => {
  showDetailModal.value = false
  selectedOrder.value = null
}
</script>
