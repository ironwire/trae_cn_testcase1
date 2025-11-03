<template>
  <PageLayout title="Review Management">
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">Review Management</h1>
      <p class="text-gray-600 mt-1">管理产品评价和反馈</p>
    </div>

    <!-- Filter Tabs -->
    <el-card class="mb-6" shadow="never">
      <el-radio-group v-model="filterStatus" size="default">
        <el-radio-button label="All">All</el-radio-button>
        <el-radio-button label="Pending">Pending</el-radio-button>
        <el-radio-button label="Approved">Approved</el-radio-button>
        <el-radio-button label="Rejected">Rejected</el-radio-button>
      </el-radio-group>
    </el-card>

    <!-- Reviews List -->
    <div class="space-y-4">
      <el-card
        v-for="review in filteredReviews"
        :key="review.id"
        shadow="hover"
        class="review-card"
      >
        <div class="flex justify-between items-start mb-3">
          <div>
            <h3 class="font-semibold text-lg">{{ review.productName }}</h3>
            <p class="text-gray-600 text-sm">
              by <span class="font-medium">{{ review.userName }}</span> on {{ review.date }}
            </p>
          </div>
          <div class="flex items-center gap-1">
            <el-rate
              v-model="review.rating"
              disabled
              show-score
              text-color="#ff9900"
              score-template="{value}"
            />
          </div>
        </div>

        <p class="text-gray-700 mb-4">{{ review.comment }}</p>

        <div class="flex justify-between items-center">
          <el-tag :type="getStatusTagType(review.status)">
            {{ review.status }}
          </el-tag>

          <div class="flex gap-2">
            <el-button
              v-if="review.status === 'Pending'"
              type="success"
              size="small"
              @click="approveReview(review.id)"
              :icon="Check"
            >
              Approve
            </el-button>

            <el-button
              v-if="review.status === 'Pending'"
              type="warning"
              size="small"
              @click="rejectReview(review.id)"
              :icon="X"
            >
              Reject
            </el-button>

            <el-popconfirm
              v-if="review.status !== 'Pending'"
              title="Are you sure you want to delete this review?"
              @confirm="deleteReview(review.id)"
              confirm-button-text="Yes"
              cancel-button-text="No"
            >
              <template #reference>
                <el-button type="danger" size="small" :icon="Trash2"> Delete </el-button>
              </template>
            </el-popconfirm>
          </div>
        </div>
      </el-card>
    </div>

    <!-- Empty State -->
    <el-empty
      v-if="filteredReviews.length === 0"
      description="No reviews found"
      :image-size="200"
    />
  </PageLayout>
</template>

<script setup>
import PageLayout from '@/components/PageLayout.vue'
import { ref, computed } from 'vue'
import { Check, X, Trash2 } from 'lucide-vue-next'
import { ElMessage, ElMessageBox } from 'element-plus'

const reviews = ref([
  {
    id: 1,
    productName: 'Laptop Pro 15',
    userName: 'John Doe',
    date: '2024-01-15',
    rating: 5,
    comment: 'Excellent laptop! Very fast and reliable. Perfect for programming and design work.',
    status: 'Approved',
  },
  {
    id: 2,
    productName: 'Wireless Mouse',
    userName: 'Jane Smith',
    date: '2024-01-16',
    rating: 4,
    comment: 'Good mouse, comfortable to use. Battery life could be better.',
    status: 'Pending',
  },
  {
    id: 3,
    productName: 'Cotton T-Shirt',
    userName: 'Bob Johnson',
    date: '2024-01-17',
    rating: 3,
    comment: 'Average quality. The size runs a bit small.',
    status: 'Pending',
  },
  {
    id: 4,
    productName: 'Programming Book',
    userName: 'Alice Brown',
    date: '2024-01-18',
    rating: 5,
    comment: 'Great book for learning Spring Framework! Clear explanations and good examples.',
    status: 'Approved',
  },
  {
    id: 5,
    productName: 'Coffee Maker',
    userName: 'Charlie Wilson',
    date: '2024-01-19',
    rating: 2,
    comment: 'Not satisfied. Stopped working after 2 weeks.',
    status: 'Rejected',
  },
])

const filterStatus = ref('All')

const filteredReviews = computed(() => {
  if (filterStatus.value === 'All') return reviews.value
  return reviews.value.filter((review) => review.status === filterStatus.value)
})

const getStatusTagType = (status) => {
  const types = {
    Approved: 'success',
    Pending: 'warning',
    Rejected: 'danger',
  }
  return types[status] || 'default'
}

const approveReview = (id) => {
  const review = reviews.value.find((r) => r.id === id)
  if (review) {
    review.status = 'Approved'
    ElMessage.success('Review approved successfully!')
  }
}

const rejectReview = (id) => {
  const review = reviews.value.find((r) => r.id === id)
  if (review) {
    review.status = 'Rejected'
    ElMessage.success('Review rejected successfully!')
  }
}

const deleteReview = (id) => {
  reviews.value = reviews.value.filter((r) => r.id !== id)
  ElMessage.success('Review deleted successfully!')
}
</script>

<style scoped>
.review-card {
  transition: transform 0.2s;
}

.review-card:hover {
  transform: translateY(-2px);
}
</style>
